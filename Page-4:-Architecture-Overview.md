# Architecture Overview

## The Two-Layer Problem

Building LLM-powered applications involves two fundamentally different data transformation problems:

```mermaid
graph TD
    A[Provider API Response<br/>Raw JSON from HTTP] -->|PROBLEM 1: Where is the text?| B[llms_response_extractor.py<br/>Transport Layer]
    B -->|Extracted text string| C[llm_parser.py<br/>Content Layer]
    C -->|PROBLEM 2: Is it valid JSON?| D[Python dict/list<br/>Your Application]
```

### Why Separate Modules?

| Concern | Transport Layer | Content Layer |
|---|---|---|
| Question | Where is the text? | Is the text valid JSON? |
| Failure mode | Provider changes format | LLM generates malformed JSON |
| Solution | Path traversal + search | Multi-strategy parsing |
| Depends on | Provider, model, endpoint | LLM behavior, prompt |
| Reusability | Any provider, any format | Any LLM, any provider |

### The Integration Point

In `pipeline.py`, the two modules connect inside `call_llm_json()`:

```python
def call_llm_json(provider, parser, messages, temperature=0.2, 
                    max_tokens=2500, delay=5, max_retries=2):
    for attempt in range(max_retries):
        # Step 1: Get text from API (transport layer)
        text, error = provider.chat(messages, temperature, max_tokens)
        
        if error:
            time.sleep(delay)
            continue
        
        if not text or not isinstance(text, str) or not text.strip():
            time.sleep(delay)
            continue
        
        # Step 2: Parse text into Python object (content layer)
        try:
            obj = parser.parse(text, model_name="cloudflare")
            return obj, None
        except LLMJSONParseError as e:
            time.sleep(delay)
    
    return None, "Failed to get valid JSON after all retries"
```

## The Pipeline Architecture

```mermaid
graph LR
    P1[Phase 1<br/>RESEARCH<br/>0 LLM calls<br/>~30 sec] --> P2[Phase 2<br/>EXTRACT<br/>1 LLM call<br/>~2 min]
    P2 --> P3[Phase 3<br/>WRITE<br/>5 LLM calls<br/>~10 min]
    P3 --> P4[Phase 4<br/>ASSEMBLE<br/>0 LLM calls<br/>~1 sec]
    
    P1 -->|output| E[evidence.json]
    P2 -->|output| R[research.json]
    P3 -->|output| S[sections.json]
    P4 -->|output| T[guideline.tex]
```

### Phase Details

| Phase | Input | Output | LLM Calls | Neuron Cost |
|---|---|---|---|---|
| 1. RESEARCH | seed_queries | evidence.json | 0 | 0 |
| 2. EXTRACT | evidence.json | research.json | 1 | ~500 |
| 3. WRITE | research.json | sections.json | 5 | ~2500 |
| 4. ASSEMBLE | sections.json | guideline.tex | 0 | 0 |

## Data Flow Diagram

```mermaid
graph TD
    subgraph External Sources
        AX[arXiv API]
        WK[Wikipedia API]
    end
    
    subgraph Pipeline Processing
        RE[retrieve_evidence_parallel]
        ET[evidence_to_text]
        CF[Cloudflare API<br/>POST /ai/run/model]
        EX[llms_response_extractor]
        PA[llm_parser]
        MK[merge_knowledge]
        WR[WRITE PHASE<br/>5 LLM calls]
        BL[build_latex_document]
    end
    
    subgraph Output Files
        EV[evidence.json]
        RS[research.json]
        SC[sections.json]
        TX[guideline.tex]
    end
    
    AX --> RE
    WK --> RE
    RE --> EV
    EV --> ET
    ET --> CF
    CF --> EX
    EX --> PA
    PA --> MK
    MK --> RS
    RS --> WR
    WR --> SC
    SC --> BL
    BL --> TX
```

## Module Interactions

```mermaid
graph TD
    subgraph pipeline.py - Orchestrator
        CFG[config.yaml]
        PR[phase_research]
        PE[phase_extract]
        PW[phase_write]
        PA[phase_assemble]
    end
    
    subgraph Reusable Modules
        LRE[llms_response_extractor.py<br/>- LLMResponseExtractor<br/>- extract<br/>- KNOWN_PATTERNS<br/>- adaptive learning]
        LP[llm_parser.py<br/>- UniversalLLMJSONParser<br/>- parse<br/>- sanitize<br/>- cascade<br/>- validate]
    end
    
    subgraph Provider
        CP[CloudflareProvider<br/>- chat<br/>- get_stats<br/>- Uses extractor internally]
    end
    
    PE --> CP
    PW --> CP
    CP --> LRE
    PE --> LP
    PW --> LP
    CFG --> PR
    CFG --> PE
    CFG --> PW
```

### Dependency Graph

```python
# pipeline.py imports from both modules:
from llm_parser import UniversalLLMJSONParser, LLMJSONParseError
from llms_response_extractor import LLMResponseExtractor, LLMResponseExtractionError

# llm_parser.py is standalone (no internal imports)
import json, re, ast

# llms_response_extractor.py is standalone (no internal imports)
```

**Key principle:** Neither module imports from `pipeline.py`. They are fully reusable in any project.

## Configuration System

All pipeline behavior is controlled by `config.yaml`:

```yaml
topic: Finite Element Method Theory Implementation and Modeling Rules

objective: >
  Produce a comprehensive technical guideline explaining how the Finite
  Element Method works.

seed_queries:
  - finite element method structural mechanics stiffness matrix
  - finite element weak form variational formulation
  - finite element shape functions isoparametric elements

budget:
  daily_neuron_limit: 10000
  max_llm_calls_per_run: 6
  max_tokens_per_call: 2500

phase_delay_seconds: 5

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

### Budget Calculation

| Phase | Calls | Neurons/Call | Total |
|---|---|---|---|
| RESEARCH | 0 | 0 | 0 |
| EXTRACT | 1 | ~500 | ~500 |
| WRITE | 5 | ~500 | ~2500 |
| ASSEMBLE | 0 | 0 | 0 |
| **Total** | **6** | | **~3000** |

Daily limit: 10,000 neurons. Cycles per day: ~3.

## State Management

### Knowledge Accumulation Logic

```python
def merge_knowledge(existing_kb, new_extraction):
    """
    Deduplication strategy:
    - Match items by lowercase name/title/rule
    - Combine source_ids from both old and new
    - Keep the longer explanation
    """
    if not isinstance(new_extraction, dict):
        return existing_kb
    
    kb = dict(existing_kb) if existing_kb else {}
    
    for category in ["concepts", "procedures", "equations", "rules"]:
        existing = kb.get(category, [])
        new_items = new_extraction.get(category, [])
        if not isinstance(new_items, list):
            continue
        
        existing_index = {}
        for item in existing:
            if isinstance(item, dict):
                key = (item.get("name") or item.get("title") or 
                       item.get("rule") or "").lower().strip()
                if key:
                    existing_index[key] = item
        
        for new_item in new_items:
            if not isinstance(new_item, dict):
                continue
            key = (new_item.get("name") or new_item.get("title") or 
                   new_item.get("rule") or "").lower().strip()
            
            if not key:
                existing.append(new_item)
            elif key in existing_index:
                old_item = existing_index[key]
                old_sources = set(old_item.get("source_ids", []))
                new_sources = set(new_item.get("source_ids", []))
                old_item["source_ids"] = list(old_sources | new_sources)
                if len(new_item.get("explanation", "")) > len(old_item.get("explanation", "")):
                    old_item["explanation"] = new_item["explanation"]
            else:
                existing.append(new_item)
                existing_index[key] = new_item
        
        kb[category] = existing
    
    return kb
```

### Growth Over Cycles

| Cycle | New Sources | New Concepts | Total Concepts |
|---|---|---|---|
| 1 | 4 | 12 | 12 |
| 2 | 3 | 8 | 20 |
| 3 | 4 | 5 (+3 merged) | 25 |
| 4 | 2 | 3 | 28 |
| 5 | 0 | 0 | 28 |

## Budget Management

**Important:** Cloudflare does NOT expose a public API to check Workers AI neuron usage. The pipeline uses local budget tracking only.

```python
def check_budget(config):
    """
    Workers AI has 10,000 Neurons/day free. No API to check remaining quota.
    Track usage locally instead.
    Monitor actual usage: dash.cloudflare.com -> Workers AI -> Usage
    """
    budget_config = config.get("budget", {})
    max_calls = budget_config.get("max_llm_calls_per_run", 6)
    max_tokens = budget_config.get("max_tokens_per_call", 2500)
    estimated_cost = max_calls * 500

    print(f"  [Budget] Local limit: {max_calls} calls x {max_tokens} tokens/call")
    print(f"  [Budget] Estimated cost: ~{estimated_cost} neurons")
    print(f"  [Budget] Free tier: 10,000 neurons/day (resets 00:00 UTC)")

    return budget_config
```

### Per-Call Budget Guard

```python
def phase_write(config, state, paths, provider, parser, errors, delay, budget):
    max_calls = budget.get("max_llm_calls_per_run", 6)
    
    for i, topic in enumerate(section_topics):
        if provider.total_calls >= max_calls:
            break  # Stop, budget exhausted
        # ... make LLM call ...
```

### Rate Limit Backoff

```python
if resp.status_code == 429:
    wait = min(120, 30 * (2 ** attempt))  # 30s, 60s, 120s
    time.sleep(wait)
    continue
```

## Monitoring & Reporting

Every cycle generates `output/validation_report.md`:

```python
report_lines = [
    "# FEA Pipeline - Cycle Report", "",
    f"**Time:** {utcnow()}",
    f"**Cycle:** {state.get('cycle', 0)}",
    f"**Total LLM calls:** {stats['total_calls']}",
    f"**Errors:** {len(errors)}",
    f"**Budget:** {budget_msg}", "",
    "## Model Usage",
]
for model, count in stats.get("per_model", {}).items():
    report_lines.append(f"- {model}: {count} calls")

report_lines.extend(["", "## Parser Stats"])
for strategy, count in parser_stats.items():
    report_lines.append(f"- {strategy}: {count} successes")
```

## GitHub Actions Integration

```yaml
name: zero-oversight-FEA-guideline

on:
  schedule:
    - cron: "0 */6 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  run-pipeline:
    runs-on: ubuntu-latest
    timeout-minutes: 25

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run pipeline
        env:
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
        run: python pipeline.py --config config.yaml

      - name: Commit outputs
        run: |
          git config user.name "guideline-bot"
          git config user.email "guideline-bot@users.noreply.github.com"
          git add -A output state || true
          if git diff --cached --quiet; then
            echo "No changes to commit."
          else
            git commit -m "Cycle $(date -u +%Y-%m-%d_%H:%M)"
            git push
          fi
```

---

## References & Citations

1. **Cloudflare** "Workers AI Documentation." [developers.cloudflare.com/workers-ai](https://developers.cloudflare.com/workers-ai/)

2. **Cloudflare** "Workers AI Pricing." [developers.cloudflare.com/workers-ai/platform/pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/) — *10,000 neurons/day free, no quota API.*

3. **OpenAI** "API Reference." [platform.openai.com/docs/api-reference](https://platform.openai.com/docs/api-reference)

4. **Anthropic** "API Documentation." [docs.anthropic.com/en/api/getting-started](https://docs.anthropic.com/en/api/getting-started)

5. **GitHub Actions** "Workflow syntax." [docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)

6. **arXiv API** Documentation. [info.arxiv.org/help/api](https://info.arxiv.org/help/api/)

7. **Wikipedia REST API.** [en.wikipedia.org/api/rest_v1](https://en.wikipedia.org/api/rest_v1/)

8. **"Let Me Speak Freely?"** arXiv:2404.14394, 2024. [arxiv.org/abs/2404.14394](https://arxiv.org/abs/2404.14394)

9. **Madaan et al.** "Self-Refine." NeurIPS 2023. [arxiv.org/abs/2303.17651](https://arxiv.org/abs/2303.17651)

10. **Instructor Library.** [github.com/jxnl/instructor](https://github.com/jxnl/instructor)

11. **Outlines.** [github.com/dottxt-ai/outlines](https://github.com/dottxt-ai/outlines)

12. **LangChain Output Parsers.** [python.langchain.com/docs/how_to/output_parser_structured](https://python.langchain.com/docs/how_to/output_parser_structured)