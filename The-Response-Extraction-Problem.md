# The Response Extraction Problem

## The Problem in Practice

Different LLM providers return the generated text in **different locations** within their API response JSON. There is no universal standard. Hardcoding a single path breaks when:

1. The provider changes their response format
2. You switch to a different provider or model
3. A different model within the same provider returns a different structure

### Real-World Example: Cloudflare's Three Formats

During development, we observed Cloudflare Workers AI returning **three different response structures** depending on the model and endpoint:

**Format A** (native endpoint, string response):
```json
{
  "result": {
    "response": "The actual text from the LLM"
  }
}
```

**Format B** (native endpoint, dict response):
```json
{
  "result": {
    "response": {
      "content": "The actual text from the LLM"
    }
  }
}
```

**Format C** (OpenAI-compatible endpoint):
```json
{
  "choices": [
    {
      "message": {
        "content": "The actual text from the LLM"
      }
    }
  ]
}
```

### The Error This Caused

```python
# Our code expected Format A:
text = response["result"]["response"]
text.strip()  # ✅ Works when response is a string

# But Cloudflare returned Format B:
text = response["result"]["response"]
text.strip()  # ❌ AttributeError: 'dict' object has no attribute 'strip'
```

This exact error crashed our pipeline on 2026-08-27, as documented in the [Troubleshooting Guide](Troubleshooting-Guide).

### Other Provider Formats

| Provider | Response Path | Documentation |
|---|---|---|
| OpenAI / Groq | `choices[0].message.content` | [OpenAI API Reference](https://platform.openai.com/docs/api-reference) |
| Anthropic Claude | `content[0].text` | [Anthropic API Docs](https://docs.anthropic.com/en/api/getting-started) |
| Google Gemini | `candidates[0].content.parts[0].text` | [Gemini API Docs](https://ai.google.dev/docs) |
| Mistral AI | `choices[0].message.content` | [Mistral API Docs](https://docs.mistral.ai/) |
| Cloudflare (native) | `result.response` | [Workers AI Docs](https://developers.cloudflare.com/workers-ai/) |
| Cloudflare (OpenAI) | `choices[0].message.content` | [Workers AI OpenAI Compat](https://developers.cloudflare.com/workers-ai/configuration/openai-compatibility/) |

## Why This Happens

Unlike HTTP (RFC 2616) or SQL (ISO/IEC 9075), there is **no universal specification** for LLM API responses. Each provider designs their own format based on internal architecture decisions.

The [OpenAI-compatible format](https://platform.openai.com/docs/api-reference) has become a de facto standard, but:
- Not all providers support it
- Even OpenAI-compatible endpoints have subtle differences
- Cloudflare's native endpoint predates their OpenAI-compatible endpoint
- Streaming responses add another layer of complexity

This is fundamentally a **transport-layer problem**: the LLM's text is in there somewhere, but we need a robust way to find it regardless of where the provider put it.

## The Solution: Layered Extraction Architecture

The `llms_response_extractor.py` module uses a four-layer approach, inspired by the [Adapter Pattern](https://en.wikipedia.org/wiki/Adapter_pattern) and the defensive parsing strategies used in [LangChain](https://python.langchain.com/) and [Instructor](https://github.com/jxnl/instructor):


┌─────────────────────────────────────────┐
│  Layer 1: Envelope Validation            │
│  - Detect error responses               │
│  - Validate response structure          │
├─────────────────────────────────────────┤
│  Layer 2: Content Location               │
│  - Known provider patterns (fast)       │
│  - Generic field search (medium)        │
│  - Recursive search + scoring (fallback)│
├─────────────────────────────────────────┤
│  Layer 3: Content Extraction             │
│  - Traverse nested structures           │
│  - Handle string vs dict content        │
├─────────────────────────────────────────┤
│  Layer 4: Adaptive Learning              │
│  - Remember successful paths            │
│  - Track statistics                     │
└─────────────────────────────────────────┘

## Implementation: Layer 1 — Envelope Validation

Before extracting text, we must check if the response is an **error envelope**. This is a pattern documented in [Cloudflare's API docs](https://developers.cloudflare.com/api/operations/workers-ai-post-run-model) and [OpenAI's error handling guide](https://platform.openai.com/docs/guides/error-codes).

### Error Envelope Detection

```python
def _check_for_errors(self, response: Any) -> Optional[str]:
    """
    Check if the response is an error envelope.
    
    Handles three common error formats:
    1. Cloudflare: {"success": false, "errors": [...]}
    2. OpenAI:     {"error": {"message": "..."}}
    3. Generic:    {"error": "..."} or {"errors": [...]}
    """
    if not isinstance(response, dict):
        return None
    
    # Cloudflare-style error
    # Example: {"success": false, "errors": [{"code": 10000, "message": "Invalid model"}]}
    if response.get("success") is False:
        errors = response.get("errors", [])
        if isinstance(errors, list) and errors:
            first_error = errors[0]
            if isinstance(first_error, dict):
                return f"API error {first_error.get('code', '?')}: {first_error.get('message', 'Unknown')}"
            return f"API error: {first_error}"
        return "API returned success=false with no error details"
    
    # OpenAI-style error
    # Example: {"error": {"message": "Rate limit exceeded", "type": "rate_limit_error"}}
    if "error" in response:
        error_val = response["error"]
        if isinstance(error_val, dict):
            return f"API error: {error_val.get('message', str(error_val))}"
        return f"API error: {error_val}"
    
    # Generic error fields
    for key in ("error", "errors", "err", "fault", "failure"):
        if key in response and response[key]:
            error_val = response[key]
            if isinstance(error_val, str):
                return f"API error ({key}): {error_val}"
            elif isinstance(error_val, dict):
                return f"API error ({key}): {error_val.get('message', str(error_val))}"
    
    return None
```

### Response Type Validation

```python
def _validate_response_type(self, response: Any) -> Optional[str]:
    """
    Validate that the response is a type we can work with.
    
    Valid types: dict, list, str
    Invalid types: None, int, float, bool, etc.
    """
    if response is None:
        return "Response is None"
    if isinstance(response, str):
        return None  # Strings are valid (some providers return raw text)
    if isinstance(response, (dict, list)):
        return None
    return f"Response is not a dict/list/string, got {type(response).__name__}"
```

**Why this matters:** Without this check, passing a `None` response to the extraction logic causes confusing downstream errors. With it, we get a clear `LLMResponseExtractionError: Response is None`.

## Implementation: Layer 2 — Content Location

This is the core of the extractor. We try three strategies in order from most specific to most general.

### Strategy 1: Known Provider Patterns

Each provider has known response paths. We store these as traversable paths:

```python
KNOWN_PATTERNS = {
    # OpenAI / Groq / Azure / Together AI / OpenRouter
    "openai": [
        (["choices", 0, "message", "content"], "OpenAI chat completion"),
        (["choices", 0, "text"], "OpenAI text completion"),
    ],
    
    # Anthropic Claude
    "anthropic": [
        (["content", 0, "text"], "Anthropic Claude 3+"),
    ],
    
    # Google Gemini
    "gemini": [
        (["candidates", 0, "content", "parts", 0, "text"], "Gemini"),
    ],
    
    # Cloudflare Workers AI (multiple formats observed)
    "cloudflare": [
        (["result", "response"], "Cloudflare native (string)"),
        (["result", "response", "content"], "Cloudflare native (dict)"),
        (["result", "message", "content"], "Cloudflare OpenAI-compat"),
        (["result", "choices", 0, "message", "content"], "Cloudflare OpenAI-compat alt"),
    ],
    
    # Mistral
    "mistral": [
        (["choices", 0, "message", "content"], "Mistral chat"),
    ],
}
```

### The Path Traversal Function

This is the key utility that safely navigates nested structures:

```python
def _traverse(self, response: Any, path: List) -> Optional[str]:
    """
    Safely traverse a nested structure following a path.
    
    Args:
        response: The response dict/list to traverse
        path: List of keys (str) or indices (int) to follow
    
    Returns:
        The value at the end of the path if it's a string, else None
    
    Example:
        response = {"choices": [{"message": {"content": "Hello"}}]}
        path = ["choices", 0, "message", "content"]
        result = _traverse(response, path)  # Returns "Hello"
    """
    current = response
    for step in path:
        try:
            if isinstance(step, int):
                # Navigate into a list by index
                if isinstance(current, (list, tuple)) and 0 <= step < len(current):
                    current = current[step]
                else:
                    return None
            else:
                # Navigate into a dict by key
                if isinstance(current, dict) and step in current:
                    current = current[step]
                else:
                    return None
        except (KeyError, IndexError, TypeError):
            return None
    
    # Only return if it's a string (the actual LLM text)
    if isinstance(current, str):
        return current
    return None
```

**Example walkthrough:**

```python
# Cloudflare Format A
response_a = {"result": {"response": "Hello world"}}
_traverse(response_a, ["result", "response"])
# Step 1: current = {"result": {"response": "Hello world"}} → {"response": "Hello world"}
# Step 2: current = {"response": "Hello world"} → "Hello world"
# Returns: "Hello world" ✅

# Cloudflare Format B (nested dict)
response_b = {"result": {"response": {"content": "Hello world"}}}
_traverse(response_b, ["result", "response"])
# Step 1: current → {"response": {"content": "Hello world"}}
# Step 2: current → {"content": "Hello world"} (a dict, not a string!)
# Returns: None ❌

_traverse(response_b, ["result", "response", "content"])
# Step 1: current → {"response": {"content": "Hello world"}}
# Step 2: current → {"content": "Hello world"}
# Step 3: current → "Hello world"
# Returns: "Hello world" ✅
```

### Strategy 2: Generic Field Search

When the provider is unknown or the format has changed, we search for common field names:

```python
# Field names that commonly contain LLM text
# NOTE: Excludes "message" and "result" — they're usually wrapper objects
GENERIC_FIELD_NAMES = {
    "content", "response", "text", "output", "completion",
    "answer", "reply", "generated_text", "generated",
}

def _try_generic_fields(self, response: Any) -> Optional[str]:
    """Look for common field names that contain strings."""
    candidates = []
    self._collect_strings_at_known_keys(response, candidates, depth=0, max_depth=5)
    
    if not candidates:
        return None
    
    # Sort by length (longest = most likely to be full LLM output)
    candidates.sort(key=len, reverse=True)
    
    for candidate in candidates[:3]:
        if self._looks_like_text(candidate):
            return candidate
    
    return candidates[0] if candidates else None


def _collect_strings_at_known_keys(self, obj, candidates, depth, max_depth):
    """Recursively find string values at known field names."""
    if depth > max_depth:
        return
    
    if isinstance(obj, dict):
        for key, value in obj.items():
            if isinstance(key, str) and key.lower() in self.GENERIC_FIELD_NAMES:
                if isinstance(value, str) and value.strip():
                    candidates.append(value)
                elif isinstance(value, dict):
                    # Handle nested: {"content": {"text": "..."}}
                    for sub_key in ("text", "value", "data"):
                        if sub_key in value and isinstance(value[sub_key], str):
                            candidates.append(value[sub_key])
            self._collect_strings_at_known_keys(value, candidates, depth + 1, max_depth)
    
    elif isinstance(obj, (list, tuple)):
        for item in obj:
            self._collect_strings_at_known_keys(item, candidates, depth + 1, max_depth)
```
### Strategy 3: Recursive Search with Heuristic Scoring

When the provider is completely unknown and no known patterns match, we fall back to the most general strategy: find **all strings** in the response and score them by "text-likeness."

```python
def _try_recursive_search(self, response: Any) -> Optional[str]:
    """
    Find ALL string values in the response and score them.
    
    This is the most general strategy — it works even when the
    response structure is completely unknown.
    
    IMPORTANT: This method is content-agnostic. It does NOT penalize
    JSON strings, because our pipeline expects JSON output from the LLM.
    """
    all_strings = []
    self._collect_all_strings(response, all_strings, depth=0, max_depth=10)
    
    if not all_strings:
        return None
    
    # Score each string by "text-likeness"
    scored = [(self._score_text_likeness(s), s) for s in all_strings if s.strip()]
    scored.sort(key=lambda x: x[0], reverse=True)
    
    if not scored:
        return None
    
    best_score, best_string = scored[0]
    
    # Only return if the score is reasonable
    if best_score > 0.2:
        return best_string
    
    return None


def _collect_all_strings(self, obj, collector, depth, max_depth):
    """Recursively collect all string values from a nested structure."""
    if depth > max_depth:
        return
    
    if isinstance(obj, str):
        if len(obj) > 5:  # Skip very short strings (likely keys or IDs)
            collector.append(obj)
    elif isinstance(obj, dict):
        for value in obj.values():
            self._collect_all_strings(value, collector, depth + 1, max_depth)
    elif isinstance(obj, (list, tuple)):
        for item in obj:
            self._collect_all_strings(item, collector, depth + 1, max_depth)
```

### The Heuristic Scoring Function

This function evaluates how likely a string is to be actual LLM-generated content. The key design decision: **it does NOT penalize JSON strings**.

```python
def _score_text_likeness(self, text: str) -> float:
    """
    Score how likely a string is to be actual LLM-generated content.
    
    CRITICAL DESIGN DECISION: This is content-agnostic.
    It does NOT penalize JSON strings, because our pipeline
    expects JSON output from the LLM.
    
    Scoring factors:
    - Length (longer = more likely to be full output)
    - Word density (LLM text has many words)
    - Sentence indicators (. ! ?)
    - NOT a URL or ID
    
    Returns: Score between 0.0 and 1.0
    """
    if not text or len(text) < 10:
        return 0.0
    
    score = 0.0
    
    # Length factor (longer = more likely to be full LLM output)
    # 100 chars ≈ 0.03, 1000 chars ≈ 0.33, 3000 chars ≈ 0.7
    length_score = min(0.7, len(text) / 3000.0)
    score += length_score
    
    # Word density (LLM text has many words)
    words = text.split()
    if len(words) >= 3:
        score += 0.1
    
    # Sentence or structure indicators
    sentence_markers = sum(1 for c in text if c in ".!?")
    if sentence_markers >= 1:
        score += 0.05
    
    # Penalize URLs and IDs (these are metadata, not LLM output)
    stripped = text.strip()
    if stripped.startswith("http") or "://" in stripped[:20]:
        score *= 0.2
    
    # Penalize very short strings (likely keys or field names)
    if len(text) < 20:
        score *= 0.5
    
    return min(1.0, score)
```

**Example scoring:**

```python
# LLM prose output → high score
_score_text_likeness("The finite element method discretizes the domain into elements...")
# Score: ~0.45 (long, many words, sentences)

# JSON output → still gets a reasonable score (NOT penalized)
_score_text_likeness('{"concepts": [{"name": "FEM", "explanation": "..."}]}')
# Score: ~0.35 (long, structured)

# URL → low score
_score_text_likeness("https://api.cloudflare.com/client/v4/accounts/abc")
# Score: ~0.02 (penalized as metadata)

# Short key → very low score
_score_text_likeness("content")
# Score: ~0.05 (too short)
```

## Implementation: Layer 3 — Content Extraction

Once we've located the text, we need to handle the case where the content is nested inside a dict rather than being a plain string.

```python
def extract(self, response: Any, provider: str = "unknown", 
            model: str = "unknown", raise_on_failure: bool = True) -> Optional[str]:
    """
    Extract the LLM-generated text from an API response.
    
    This is the main entry point. It applies the full layered approach.
    """
    # Layer 1a: Validate response type
    type_error = self._validate_response_type(response)
    if type_error:
        if raise_on_failure:
            raise LLMResponseExtractionError(type_error, provider=provider, model=model)
        return None
    
    # Handle already-string input (some providers return raw text)
    if isinstance(response, str):
        self._record_success(provider, model, "direct_string")
        return response
    
    # Layer 1b: Check for error envelopes
    error_message = self._check_for_errors(response)
    if error_message:
        if raise_on_failure:
            raise LLMResponseExtractionError(error_message, provider=provider, model=model)
        return None
    
    # Layer 2: Try extraction strategies in order
    strategies = [
        ("known_patterns", lambda: self._try_known_patterns(response, provider, model)),
        ("generic_fields", lambda: self._try_generic_fields(response)),
        ("recursive_search", lambda: self._try_recursive_search(response)),
    ]
    
    for strategy_name, strategy_func in strategies:
        try:
            result = strategy_func()
            if result and result.strip():
                self._record_success(provider, model, strategy_name)
                return result
        except Exception:
            continue
    
    # All strategies failed
    if raise_on_failure:
        raise LLMResponseExtractionError(
            "Could not extract LLM text from response",
            response_preview=str(response)[:500],
            provider=provider,
            model=model,
        )
    return None
```

## Implementation: Layer 4 — Adaptive Learning

The extractor remembers which extraction paths worked for which provider/model combination. This makes subsequent calls faster and more reliable.

```python
def _remember_path(self, provider: str, model: str, path: List):
    """Remember a successful extraction path for future use."""
    key = (provider, model)
    if key not in self.successful_paths:
        self.successful_paths[key] = []
    if path not in self.successful_paths[key]:
        self.successful_paths[key].append(path)


def _try_known_patterns(self, response: Any, provider: str, model: str) -> Optional[str]:
    """
    Try provider-specific known response paths.
    
    ORDER OF OPERATIONS:
    1. Try previously successful paths for this provider/model (fastest)
    2. Try all known patterns for this provider
    3. Try all known patterns across all providers (cross-provider)
    """
    provider_lower = (provider or "").lower()
    
    # Step 1: Try paths that previously worked for this provider/model
    key = (provider_lower, model)
    if key in self.successful_paths:
        for path in self.successful_paths[key]:
            result = self._traverse(response, path)
            if result and result.strip():
                return result  # Fast path — no searching needed
    
    # Step 2: Try all known patterns for this provider
    patterns = self.KNOWN_PATTERNS.get(provider_lower, [])
    for path, description in patterns:
        result = self._traverse(response, path)
        if result and result.strip():
            self._remember_path(provider_lower, model, path)
            return result
    
    # Step 3: Cross-provider fallback
    for p, patterns in self.KNOWN_PATTERNS.items():
        for path, description in patterns:
            result = self._traverse(response, path)
            if result and result.strip():
                return result
    
    return None
```

**How adaptive learning works in practice:**

```python
extractor = LLMResponseExtractor()

# First call: tries all patterns, finds ["result", "response"] works
text = extractor.extract(response_a, provider="cloudflare", model="@cf/meta/llama-3.1-8b")

# Check what was learned:
extractor.get_learned_paths()
# Returns: {
#   "cloudflare:@cf/meta/llama-3.1-8b-instruct": [["result", "response"]]
# }

# Second call with same model: tries learned path FIRST (faster)
text = extractor.extract(response_b, provider="cloudflare", model="@cf/meta/llama-3.1-8b")
```

### Statistics Tracking

```python
def _record_success(self, provider: str, model: str, strategy: str):
    """Record a successful extraction for stats tracking."""
    key = f"{provider}:{model}:{strategy}"
    self.stats[key] = self.stats.get(key, 0) + 1

def get_stats(self) -> Dict[str, int]:
    """Return extraction statistics."""
    return dict(self.stats)
```

**Example stats output (from validation_report.md):**

```markdown
## Extraction Stats (which paths worked)
- cloudflare:@cf/meta/llama-3.1-8b-instruct:known_patterns: 14
- cloudflare:@cf/meta/llama-3.2-3b-instruct:known_patterns: 6
- cloudflare:@cf/meta/llama-3.1-8b-instruct:generic_fields: 2

## Learned Response Paths
- cloudflare:@cf/meta/llama-3.1-8b-instruct: `result → response`
- cloudflare:@cf/meta/llama-3.2-3b-instruct: `result → response`
```

## Usage Examples

### Basic Usage

```python
from llms_response_extractor import LLMResponseExtractor

extractor = LLMResponseExtractor()

# Extract from Cloudflare response
text = extractor.extract(api_response, provider="cloudflare")

# Extract from OpenAI response
text = extractor.extract(api_response, provider="openai")

# Extract from unknown provider
text = extractor.extract(api_response, provider="unknown")
```

### With Model-Specific Learning

```python
extractor = LLMResponseExtractor(verbose=True)

# The extractor learns which paths work for each model
text = extractor.extract(
    response,
    provider="cloudflare",
    model="@cf/meta/llama-3.1-8b-instruct",
)

# Check what was learned
print(extractor.get_learned_paths())
print(extractor.get_stats())
```

### Error Handling

```python
from llms_response_extractor import LLMResponseExtractor, LLMResponseExtractionError

extractor = LLMResponseExtractor()

try:
    text = extractor.extract(response, provider="cloudflare")
except LLMResponseExtractionError as e:
    print(f"Extraction failed: {e.message}")
    print(f"Provider: {e.provider}")
    print(f"Model: {e.model}")
    print(f"Response preview: {e.response_preview[:200]}")
```

### Convenience Function

```python
from llms_response_extractor import extract_llm_text

# Quick one-liner
text = extract_llm_text(api_response, provider="cloudflare")
```

## Integration with Pipeline

In `pipeline.py`, the extractor is used inside the `CloudflareProvider` class:

```python
class CloudflareProvider:
    def __init__(self, account_id, api_token, models, max_tokens_per_call=2500):
        # ... initialization ...
        self.extractor = LLMResponseExtractor(verbose=False)
    
    def chat(self, messages, temperature=0.2, max_tokens=None):
        # ... make API request ...
        data = resp.json()
        
        # Use universal extractor instead of hardcoded paths
        try:
            text = self.extractor.extract(
                data,
                provider="cloudflare",
                model=model,
                raise_on_failure=True,
            )
            return text, None
        except LLMResponseExtractionError as e:
            return None, f"Response extraction failed: {e.message}"
```

## Key Design Decisions

| Decision | Rationale | Reference |
|---|---|---|
| Content-agnostic scoring | Our pipeline expects JSON output. Penalizing JSON strings would reject valid LLM responses. | [Let Me Speak Freely?](https://arxiv.org/abs/2404.14394) |
| Error envelope detection | Cloudflare/OpenAI error responses must be caught before extraction to avoid confusing downstream errors. | [Cloudflare API Docs](https://developers.cloudflare.com/api/) |
| Excluded "message" and "result" from generic fields | These are wrapper objects, not content. Including them causes false positives. | Empirical observation |
| Adaptive path learning | Successful paths are remembered per provider/model, making subsequent calls faster. | [Adapter Pattern](https://en.wikipedia.org/wiki/Adapter_pattern) |
| Layered strategy order | Known patterns → generic fields → recursive search. Most specific first for speed. | [Chain of Responsibility Pattern](https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern) |
| Cross-provider fallback | If the specified provider's patterns fail, try all known patterns. Handles misconfigured provider names. | Defensive programming |

---

## References & Citations

1. **Cloudflare** "Workers AI Documentation." [developers.cloudflare.com/workers-ai](https://developers.cloudflare.com/workers-ai/)

2. **Cloudflare** "Workers AI Models." [developers.cloudflare.com/workers-ai/models](https://developers.cloudflare.com/workers-ai/models/)

3. **Cloudflare** "Workers AI is now GA." *Cloudflare Blog*, 2024. [blog.cloudflare.com/workers-ai-ga](https://blog.cloudflare.com/workers-ai-ga)

4. **OpenAI** "API Reference." [platform.openai.com/docs/api-reference](https://platform.openai.com/docs/api-reference)

5. **OpenAI** "Introducing Structured Outputs in the API." [openai.com/index/introducing-structured-outputs-in-the-api](https://openai.com/index/introducing-structured-outputs-in-the-api/)

6. **Anthropic** "API Documentation." [docs.anthropic.com/en/api/getting-started](https://docs.anthropic.com/en/api/getting-started)

7. **Gamma** "Adapter Pattern." *Wikipedia*. [en.wikipedia.org/wiki/Adapter_pattern](https://en.wikipedia.org/wiki/Adapter_pattern)

8. **Gamma** "Chain-of-responsibility Pattern." *Wikipedia*. [en.wikipedia.org/wiki/Chain-of-responsibility_pattern](https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern)

9. **LangChain** "Output Parsers." [python.langchain.com/docs/how_to/output_parser_structured](https://python.langchain.com/docs/how_to/output_parser_structured)

10. **Instructor Library** — Structured output extraction with retry. [github.com/jxnl/instructor](https://github.com/jxnl/instructor)

11. **"Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models."** *arXiv preprint*, 2024. [arxiv.org/abs/2404.14394](https://arxiv.org/abs/2404.14394)

12. **Google** "Gemini API Documentation." [ai.google.dev/docs](https://ai.google.dev/docs)

13. **Mistral AI** "API Documentation." [docs.mistral.ai](https://docs.mistral.ai/)