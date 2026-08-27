# Troubleshooting Guide

This guide covers every error we encountered while building this pipeline, with root causes, fixes, and the code that resolves them.

## Diagnostic Decision Tree

Start here. Identify which layer failed, then jump to the matching section.

```mermaid
graph TD
    START[Error occurred] --> Q1{Where did it fail?}
    
    Q1 -->|HTTP request / API call| T[Transport Layer<br/>Section A]
    Q1 -->|Parsing LLM text| C[Content Layer<br/>Section B]
    Q1 -->|Startup / import| D[Deployment<br/>Section C]
    Q1 -->|Budget / rate limit| R[Rate Limits<br/>Section D]
    
    T --> T1[A1: dict has no attribute strip]
    T --> T2[A2: Could not extract LLM text]
    T --> T3[A3: HTTP 400 on billing]
    
    C --> C1[B1: JSONDecodeError]
    C --> C2[B2: All parsing strategies failed]
    
    D --> D1[C1: ModuleNotFoundError]
    D --> D2[C2: requirements.txt parse error]
    D --> D3[C3: YAML ScannerError]
    
    R --> R1[D1: HTTP 429 rate limited]
    R --> R2[D2: HTTP 402 budget exhausted]
```

---

## Section A: Transport Layer Errors (llms_response_extractor)

### A1: `AttributeError: 'dict' object has no attribute 'strip'`

**Where:** `pipeline.py`, inside `call_llm_json()` after `provider.chat()`.

**Root cause:** Cloudflare returned the LLM text nested inside a dict instead of as a plain string. The code did `text.strip()` on a dict.

```python
# Cloudflare returned:
{"result": {"response": {"content": "The LLM text"}}}

# Code expected:
{"result": {"response": "The LLM text"}}
```

**Fix:** This is handled by `llms_response_extractor.py`. The extractor checks whether the located value is a string or a dict:

```python
def _traverse(self, response: Any, path: List) -> Optional[str]:
    current = response
    for step in path:
        # ... navigate ...
        pass
    
    # Only return if it's a string
    if isinstance(current, str):
        return current
    return None
```

If you still see this error, the response uses a path not in `KNOWN_PATTERNS`. Add it:

```python
KNOWN_PATTERNS["cloudflare"].append(
    (["result", "response", "content"], "Cloudflare nested dict")
)
```

**Diagnose:** Check `validation_report.md` → `## Extraction Stats` to see which paths worked.

---

### A2: `LLMResponseExtractionError: Could not extract LLM text from response`

**Where:** `llms_response_extractor.py`, raised by `extract()`.

**Root cause:** The API response doesn't match any known pattern, generic field, or recursive search. The text may be in an unexpected location.

**Fix:** The error message includes `candidates_found` — strings that were discovered. Inspect them:

```python
try:
    text = extractor.extract(response, provider="cloudflare")
except LLMResponseExtractionError as e:
    print(e.response_preview)   # First 500 chars of the response
    print(e.candidates)          # Strings that were found
```

If the LLM text appears in `candidates` but wasn't selected, lower the scoring threshold in `_try_recursive_search()`:

```python
# Lower from 0.2 to 0.1 to accept shorter/weaker candidates
if best_score > 0.1:
    return best_string
```

If the text is at a new path, add it to `KNOWN_PATTERNS`.

---

### A3: `HTTP 400` when checking billing

**Where:** Any code calling `f"{CF_BASE}/accounts/{id}/ai/billing"`.

**Root cause:** Cloudflare does **not** expose a public API to check Workers AI neuron usage. The endpoint doesn't exist.

**Fix:** Remove the billing call entirely. Use local budget tracking:

```python
def check_budget(config):
    """No API to check quota. Track usage locally."""
    budget_config = config.get("budget", {})
    max_calls = budget_config.get("max_llm_calls_per_run", 6)
    max_tokens = budget_config.get("max_tokens_per_call", 2500)
    print(f"  [Budget] Local limit: {max_calls} calls x {max_tokens} tokens")
    print(f"  [Budget] Free tier: 10,000 neurons/day (resets 00:00 UTC)")
    print(f"  [Budget] Monitor: dash.cloudflare.com -> Workers AI -> Usage")
    return budget_config
```

**Reference:** [Cloudflare Workers AI Pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/)

---

## Section B: Content Layer Errors (llm_parser)

### B1: `json.decoder.JSONDecodeError`

**Where:** Any `json.loads()` call on LLM output.

**Root cause:** The LLM returned malformed JSON. Common sub-causes:

| Sub-cause | Example | Handled by |
|---|---|---|
| Markdown fences | ` ```json {...} ``` ` | `_sanitize()` |
| Single quotes | `{'a': 1}` | `_normalize_quotes()` |
| Trailing commas | `{"a": 1,}` | `_try_python_literal()` |
| Comments | `// note` | `_strip_json_comments()` |
| Truncated | `{"a": "te` | `_attempt_truncation_repair()` |
| Buried in text | `Here is: {...}` | `_try_candidate_extraction()` |

**Fix:** Use the parser instead of raw `json.loads()`:

```python
from llm_parser import UniversalLLMJSONParser
parser = UniversalLLMJSONParser()
result = parser.parse(llm_output)   # Handles all sub-causes above
```

**Diagnose:** Check `validation_report.md` → `## Parser Stats` to see which strategy succeeded most.

---

### B2: `LLMJSONParseError: All parsing strategies failed`

**Where:** `llm_parser.py`, raised by `parse()` after all strategies fail.

**Root cause:** The LLM output is completely unparseable. Usually one of:
- The LLM returned plain prose instead of JSON (prompt issue)
- The LLM returned an error message as the content
- The response was empty

**Fix 1 — Strengthen the prompt:**

```python
EXTRACT_SYSTEM = """...
CRITICAL: Respond with ONLY valid JSON. No markdown code fences,
no explanation, no text before or after the JSON.
Use double quotes for all keys and string values.
No single quotes. No trailing commas.
..."""
```

**Fix 2 — Enable LLM repair (with error feedback):**

```python
parser = UniversalLLMJSONParser(
    enable_repair=True,
    repair_provider=my_provider,
)
```

**Fix 3 — Inspect the raw output:** The error includes a preview:

```python
except LLMJSONParseError as e:
    print(e.text)      # First 500 chars of the failed output
    print(e.errors)    # Per-strategy error messages
```
^ (from line 3 of requirements.txt)
```

**Root cause:** Markdown fence markers (`~~~` or ` ``` `) were accidentally copied into `requirements.txt` when pasting code from a chat interface or documentation.

**Fix:** The file must contain **only** package names — no fences, no comments, no version pins needed:

```
requests
pyyaml
```

That's it. Two lines. Nothing else.

**Prevention:** When copying from chat interfaces, use the dedicated "Copy" button on code blocks rather than manually selecting text. Manual selection often includes fence markers.

---

### C3: `yaml.scanner.ScannerError` — config.yaml syntax error

**Where:** `load_yaml(args.config)` at the start of `main()`.

**Real error from our logs:**

```
yaml.scanner.ScannerError: while scanning a simple key
  in "config.yaml", line 2, column 1
could not find expected ':'
  in "config.yaml", line 8, column 6
```

**Root cause:** YAML is extremely strict about formatting. Common triggers:
- Tab characters instead of spaces
- Missing space after a colon
- Multi-line strings (`>`) with broken indentation
- Unclosed quotes

**Fix — use a clean, simple config with no special YAML features:**

```yaml
topic: Finite Element Method Theory Implementation and Modeling Rules

objective: Produce a comprehensive technical guideline explaining how the Finite Element Method works.

seed_queries:
  - finite element method structural mechanics stiffness matrix
  - finite element weak form variational formulation
  - finite element shape functions isoparametric elements

budget:
  daily_neuron_limit: 10000
  max_llm_calls_per_run: 6
  max_tokens_per_call: 2500

phase_delay_seconds: 5

daily_limits:
  max_queries: 3
  max_evidence_items: 4

limits:
  max_stored_evidence: 200
  max_evidence_context: 4
  chars_per_source: 1000

cloudflare_models:
  - "@cf/meta/llama-3.1-8b-instruct"
  - "@cf/meta/llama-3.2-3b-instruct"
  - "@cf/mistral/mistral-7b-instruct-v0.1"

state:
  path: state/current_state.json
```

**YAML rules to remember:**
- **Never use tabs.** Only spaces (2 per indent level).
- **Always put a space after the colon.** `key: value`, not `key:value`.
- **Avoid the `>` multi-line syntax** if you're editing in GitHub's web editor — it corrupts indentation easily.
- **Validate locally before pushing:**

```python
import yaml
with open("config.yaml") as f:
    config = yaml.safe_load(f)
print("Config is valid:", config is not None)
```

---

### C4: Secrets not found — `CLOUDFLARE_ACCOUNT_ID is not set`

**Where:** Top of `main()`.

**Root cause:** The GitHub Actions secret isn't configured, or the workflow references the wrong secret name.

**Fix:** 

1. Go to your repository → **Settings** → **Secrets and variables** → **Actions**
2. Click **New repository secret**
3. Add two secrets with these **exact** names:
   - `CLOUDFLARE_ACCOUNT_ID`
   - `CLOUDFLARE_API_TOKEN`
4. Verify the workflow references them correctly:

```yaml
env:
  CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
  CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

**Common mistake:** A typo in the secret name. `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_API_KEY` are different. The name must match exactly between the secret and the workflow.

---

## Section D: Rate Limit & Budget Errors

### D1: `HTTP 429` — Rate limited

**Where:** Any `requests.post()` to the Cloudflare API.

**Root cause:** You've exceeded the requests-per-minute limit for the model. Cloudflare's free tier has per-model rate limits.

**Fix:** The pipeline already handles this with exponential backoff:

```python
for attempt in range(3):
    resp = requests.post(url, headers=headers, json=payload, timeout=180)
    
    if resp.status_code == 429:
        wait = min(120, 30 * (2 ** attempt))  # 30s, 60s, 120s
        print(f"  [Cloudflare] Rate limited, waiting {wait}s...", file=sys.stderr)
        time.sleep(wait)
        continue
    
    # ... handle success ...
```

**If you hit 429 frequently:**
- Increase `phase_delay_seconds` in `config.yaml` (e.g., from 5 to 15)
- Reduce `max_llm_calls_per_run`
- Use fewer, larger calls instead of many small ones

**Reference:** [Cloudflare Workers AI Limits](https://developers.cloudflare.com/workers-ai/platform/limits/)

---

### D2: `HTTP 402` — Budget exhausted

**Where:** Any `requests.post()` to the Cloudflare API.

**Root cause:** You've used all 10,000 free neurons for the day. The budget resets at **00:00 UTC**.

**Fix:** The pipeline detects this and skips LLM phases:

```python
if resp.status_code == 402:
    return None, f"HTTP 402: Budget exhausted for {model}"
```

**Recovery options:**
- **Wait for reset.** The free tier resets daily at 00:00 UTC.
- **Reduce consumption.** Lower `max_tokens_per_call` and `max_llm_calls_per_run`.
- **Spread calls across the day.** Use the cron schedule to run every 6 hours instead of hourly.

**Monitor actual usage:** Go to [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers AI** → **Usage**.

---

## Diagnostic Checklist

When something goes wrong, check these in order:

| Step | What to check | Where |
|---|---|---|
| 1 | Python traceback | `output/error.txt` |
| 2 | Pipeline stats & errors | `output/validation_report.md` |
| 3 | What sources were retrieved | `output/evidence.json` |
| 4 | What knowledge was extracted | `output/research.json` |
| 5 | What sections were written | `output/sections.json` |
| 6 | Full execution output | GitHub Actions tab → run → logs |
| 7 | Actual neuron usage | Cloudflare dashboard → Workers AI → Usage |

### Quick Diagnostic Commands

```python
# Check if all modules are present
import os
required = ["pipeline.py", "llm_parser.py", "llms_response_extractor.py", "config.yaml", "requirements.txt"]
for f in required:
    print(f"{f}: {'OK' if os.path.exists(f) else 'MISSING'}")

# Validate config.yaml
import yaml
with open("config.yaml") as f:
    config = yaml.safe_load(f)
print("Config valid:", config is not None)

# Check secrets are set (in GitHub Actions)
import os
print("CLOUDFLARE_ACCOUNT_ID set:", bool(os.environ.get("CLOUDFLARE_ACCOUNT_ID")))
print("CLOUDFLARE_API_TOKEN set:", bool(os.environ.get("CLOUDFLARE_API_TOKEN")))
```

---

## Error Reference Table

| Error | Layer | Section | Quick Fix |
|---|---|---|---|
| `'dict' object has no attribute 'strip'` | Transport | A1 | Add path to KNOWN_PATTERNS |
| `Could not extract LLM text` | Transport | A2 | Check candidates, lower threshold |
| `HTTP 400` on billing | Transport | A3 | Remove billing call, use local check |
| `JSONDecodeError` | Content | B1 | Use parser, not json.loads |
| `All parsing strategies failed` | Content | B2 | Fix prompt, enable repair |
| `ModuleNotFoundError` | Deployment | C1 | Verify file names in root |
| `Invalid requirement: '~~~'` | Deployment | C2 | Clean requirements.txt |
| `YAML ScannerError` | Deployment | C3 | Fix indentation, remove tabs |
| `Secret is not set` | Deployment | C4 | Add secrets in repo settings |
| `HTTP 429` | Rate Limit | D1 | Increase delay, back off |
| `HTTP 402` | Budget | D2 | Wait for reset or reduce usage |

---

## References & Citations

1. **Cloudflare** "Workers AI Limits." [developers.cloudflare.com/workers-ai/platform/limits](https://developers.cloudflare.com/workers-ai/platform/limits/)

2. **Cloudflare** "Workers AI Pricing." [developers.cloudflare.com/workers-ai/platform/pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/)

3. **Cloudflare** "Workers AI Documentation." [developers.cloudflare.com/workers-ai](https://developers.cloudflare.com/workers-ai/)

4. **GitHub** "Encrypted secrets." [docs.github.com/en/actions/security-guides/encrypted-secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)

5. **GitHub** "Workflow syntax for GitHub Actions." [docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)

6. **PyYAML** Documentation. [pyyaml.org/wiki/PyYAMLDocumentation](https://pyyaml.org/wiki/PyYAMLDocumentation)

7. **Python** "json — JSON encoder and decoder." [docs.python.org/3/library/json.html](https://docs.python.org/3/library/json.html)

8. **Madaan, A., et al.** "Self-Refine: Iterative Refinement with Self-Feedback." *NeurIPS 2023*. [arxiv.org/abs/2303.17651](https://arxiv.org/abs/2303.17651)

9. **Instructor Library.** [github.com/jxnl/instructor](https://github.com/jxnl/instructor)

10. **"Let Me Speak Freely?"** arXiv:2404.14394, 2024. [arxiv.org/abs/2404.14394](https://arxiv.org/abs/2404.14394)
```

That completes **Page 5: Troubleshooting Guide** in two parts.

Let me know when you're ready for the final page, **Page 6: Design Decisions & Audits**.