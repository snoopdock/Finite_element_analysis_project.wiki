# The JSON Parsing Problem

## The Problem in Practice

When you ask an LLM to "return JSON," it often returns something that *looks* like JSON but crashes `json.loads()`. Here are the five most common failure modes, with real examples from our pipeline:

### Failure Mode 1: Markdown Code Fences

```python
# What the LLM returns:
raw_output = '''
Here is the extracted knowledge:

```json
{"concepts": [{"name": "Stiffness Matrix"}]}
```

Let me know if you need more details!
'''

# What happens:
json.loads(raw_output)  # ❌ JSONDecodeError: Expecting value: line 2
```

### Failure Mode 2: Single Quotes

```python
# What the LLM returns (Python-style quotes):
raw_output = "{'concepts': [{'name': 'FEM', 'explanation': 'The finite element method'}]}"

# What happens:
json.loads(raw_output)  # ❌ JSONDecodeError: Expecting property name enclosed in double quotes
```

### Failure Mode 3: Truncated Output (max_tokens hit)

```python
# What the LLM returns when max_tokens=2500 is exhausted:
raw_output = '''{"concepts": [{"name": "Stiffness Matrix", "explanation": "The stiffness matrix K 
relates nodal forces to nodal displacements in the finite element method. It is assembled from 
individual element stiffness matrices by integrating the product of shape function derivatives 
over each element domain. The global stiffness matrix'''
# ↑ Cut off mid-sentence, no closing brackets

# What happens:
json.loads(raw_output)  # ❌ JSONDecodeError: Unterminated string / Expecting ',' delimiter
```

### Failure Mode 4: JSON Comments

```python
# What the LLM returns (comments from training data):
raw_output = '''
{
  // This is a concept about FEM
  "concepts": [{"name": "FEM"}],
  /* Multiple equations follow */
  "equations": []
}
'''

# What happens:
json.loads(raw_output)  # ❌ JSONDecodeError: Expecting property name
```

### Failure Mode 5: Multiple JSON Objects (JSONL)

```python
# What the LLM returns (one object per line):
raw_output = '''{"name": "concept1", "explanation": "..."}
{"name": "concept2", "explanation": "..."}
{"name": "concept3", "explanation": "..."}'''

# What happens:
json.loads(raw_output)  # ❌ JSONDecodeError: Extra data
```

## Why This Happens

LLMs are **text generators, not JSON APIs**. Research has shown that forcing strict JSON output actually *decreases* model reasoning performance:

> "We find that format restrictions, while improving the structural validity of outputs, significantly degrade the quality of the content generated."
> — [Let Me Speak Freely? (2024)](https://arxiv.org/abs/2404.14394)

This means we **cannot** simply force the model to output perfect JSON. We must accept messy output and parse it robustly.

## The Solution: Multi-Strategy Parsing Cascade

The `llm_parser.py` module processes LLM output through six sequential phases. Each phase handles a specific class of malformation:
Raw LLM Output
│
▼
┌─────────────────────────────────┐
│  Phase 1: Sanitization          │  ← Remove fences, comments, preamble
├─────────────────────────────────┤
│  Phase 2: Truncation Repair     │  ← Detect and close unbalanced brackets
├─────────────────────────────────┤
│  Phase 3: Boundary Detection    │  ← Find outermost { } or [ ]
├─────────────────────────────────┤
│  Phase 4: Parsing Cascade       │  ← Try strict → normalized → literal → extraction
├─────────────────────────────────┤
│  Phase 5: JSONL Parsing         │  ← Handle multiple JSON objects
├─────────────────────────────────┤
│  Phase 6: LLM Repair            │  ← Feed error back to LLM (optional)
├─────────────────────────────────┤
│  Phase 7: Schema Validation     │  ← Validate nested structure
└─────────────────────────────────┘
│
▼
Valid Python dict/list
## Implementation: Phase 1 — Sanitization

### Removing Markdown Code Fences

```python
def _sanitize(self, text: str) -> str:
    if not text or not isinstance(text, str):
        return ""
    
    text = text.strip()
    
    # Remove markdown code fences: ```json ... ``` or ``` ... ```
    # The regex handles optional language specifier and whitespace
    text = re.sub(r'```(?:json|JSON)?\s*', '', text, flags=re.IGNORECASE)
    
    # Remove common LLM preambles
    preamble_patterns = [
        r'^(?:Here is|Here\'s|Below is|The following is|JSON output:?)\s*',
        r'^(?:Sure|Of course|Certainly)[,!]?\s*',
    ]
    for pattern in preamble_patterns:
        text = re.sub(pattern, '', text, flags=re.IGNORECASE)
    
    # Remove common LLM postambles
    text = re.sub(
        r'\n(?:Let me know|Hope this helps|Is there anything else).*$',
        '', text, flags=re.IGNORECASE | re.DOTALL,
    )
    
    return text.strip()
```

### Stripping JSON Comments

This is trickier than it sounds. We must remove `//` and `/* */` comments **without** removing comment-like content inside strings:

```python
def _strip_json_comments(self, text: str) -> str:
    """Remove // and /* */ comments while preserving strings."""
    result = []
    i = 0
    in_string = False
    string_char = None
    escape_next = False
    
    while i < len(text):
        char = text[i]
        
        # Handle escape sequences
        if escape_next:
            result.append(char)
            escape_next = False
            i += 1
            continue
        
        if char == '\\':
            escape_next = True
            result.append(char)
            i += 1
            continue
        
        # Track string boundaries
        if char in ('"', "'"):
            if not in_string:
                in_string = True
                string_char = char
            elif char == string_char:
                in_string = False
            result.append(char)
            i += 1
            continue
        
        # Inside a string, just copy
        if in_string:
            result.append(char)
            i += 1
            continue
        
        # Check for single-line comment: //
        if char == '/' and i + 1 < len(text) and text[i + 1] == '/':
            while i < len(text) and text[i] != '\n':
                i += 1  # Skip to end of line
            continue
        
        # Check for multi-line comment: /* */
        if char == '/' and i + 1 < len(text) and text[i + 1] == '*':
            i += 2  # Skip /*
            while i + 1 < len(text) and not (text[i] == '*' and text[i + 1] == '/'):
                i += 1
            i += 2  # Skip */
            continue
        
        result.append(char)
        i += 1
    
    return ''.join(result)
```

**Why this matters:** Without string tracking, a JSON value like `"url": "https://example.com"` would have the `//` treated as a comment and stripped.

## Implementation: Phase 2 — Truncation Detection & Repair

When `max_tokens` is hit, the LLM's JSON gets cut off. We detect this by checking for unbalanced brackets:

```python
def _detect_truncation(self, text: str) -> bool:
    """Detect if JSON appears to be truncated."""
    if not text:
        return False
    
    # If brackets are balanced, it's probably not truncated
    boundaries = self._find_json_boundaries(text)
    if boundaries:
        return False
    
    # Count open vs close brackets
    open_count = text.count('{') + text.count('[')
    close_count = text.count('}') + text.count(']')
    
    return open_count > close_count


def _attempt_truncation_repair(self, text: str) -> Optional[str]:
    """
    Repair truncated JSON by closing open brackets.
    
    Example:
        Input:  {"concepts": [{"name": "FEM"
        Output: {"concepts": [{"name": "FEM"}]}
    """
    if not text:
        return None
    
    stack = []
    in_string = False
    escape_next = False
    
    for char in text:
        if escape_next:
            escape_next = False
            continue
        if char == '\\':
            escape_next = True
            continue
        if char == '"':
            in_string = not in_string
            continue
        if in_string:
            continue
        
        if char in ('{', '['):
            stack.append(char)
        elif char == '}':
            if stack and stack[-1] == '{':
                stack.pop()
        elif char == ']':
            if stack and stack[-1] == '[':
                stack.pop()
    
    # If we're mid-string, close it
    if in_string:
        text += '"'
    
    # Close any remaining open brackets (in reverse order)
    while stack:
        bracket = stack.pop()
        text += '}' if bracket == '{' else ']'
    
    return text
```

**Example in action:**

```python
parser = UniversalLLMJSONParser()

truncated = '{"concepts": [{"name": "FEM", "explanation": "The finite element'
repaired = parser._attempt_truncation_repair(truncated)
# Result: '{"concepts": [{"name": "FEM", "explanation": "The finite element"}]}'
```

## Implementation: Phase 3 — Boundary Detection

LLMs often embed JSON within explanatory text. We find the outermost balanced `{...}` or `[...]`:

```python
def _find_json_boundaries(self, text: str) -> Optional[Tuple[int, int]]:
    """Find outermost { } or [ ] containing balanced JSON."""
    for open_char, close_char in [('{', '}'), ('[', ']')]:
        start = text.find(open_char)
        if start == -1:
            continue
        
        depth = 0
        in_string = False
        escape_next = False
        
        for i in range(start, len(text)):
            char = text[i]
            
            if escape_next:
                escape_next = False
                continue
            if char == '\\':
                escape_next = True
                continue
            if char == '"':
                in_string = not in_string
                continue
            if in_string:
                continue
            
            if char == open_char:
                depth += 1
            elif char == close_char:
                depth -= 1
                if depth == 0:
                    return (start, i + 1)
    
    return None
```

**Example:**

```python
text = 'Here is the result: {"concepts": []} Hope this helps!'
start, end = parser._find_json_boundaries(text)
# start=20, end=37
candidate = text[start:end]  # '{"concepts": []}'
```

## Implementation: Phase 4 — Parsing Cascade

We try strategies from most strict to most lenient:

```python
strategies = [
    ("strict", self._try_strict_json),          # json.loads() directly
    ("normalized", self._try_normalized_json),   # Fix quotes first
    ("python_literal", self._try_python_literal), # ast.literal_eval()
    ("candidate_extraction", self._try_candidate_extraction),  # Find JSON in text
]

for strategy_name, strategy_func in strategies:
    result = strategy_func(candidate)
    if result is not None:
        # Record success for adaptive learning
        key = f"{model_name}:{strategy_name}"
        self.stats[key] = self.stats.get(key, 0) + 1
        return result
```

### The Quote Normalizer

The most common fix is converting single quotes to double quotes. The tricky part is not converting quotes *inside* strings:

```python
def _normalize_quotes(self, text: str) -> str:
    """Convert single quotes to double quotes, preserving string content."""
    result = []
    in_string = False
    string_char = None
    escape_next = False
    
    for char in text:
        if escape_next:
            result.append(char)
            escape_next = False
            continue
        if char == '\\':
            escape_next = True
            result.append(char)
            continue
        
        if char in ('"', "'"):
            if not in_string:
                in_string = True
                string_char = char
                result.append('"')  # Always use double quotes for JSON
            elif char == string_char:
                in_string = False
                result.append('"')
            else:
                # Different quote inside a string — escape it
                result.append('\\' + char)
        else:
            result.append(char)
    
    return ''.join(result)
```

**Example:**

```python
text = "{'name': 'FEM', 'note': \"It's great\"}"
normalized = parser._normalize_quotes(text)
# Result: '{"name": "FEM", "note": "It\'s great"}'
```

## Implementation: Phase 5 — Error-Feedback Retry (LLM Repair)

This is the most important innovation, based on the [Self-Refine paper](https://arxiv.org/abs/2303.17651). Instead of a generic retry message, we feed the **specific error** back to the LLM:

```python
def _repair_with_llm(self, text: str, error_message: str = "") -> Optional[Any]:
    """
    Use an LLM to repair malformed JSON.
    
    KEY INSIGHT: Include the specific error message in the prompt.
    This dramatically improves repair success rates.
    """
    if not self.enable_repair or not self.repair_provider:
        return None
    
    # Build error context — THIS IS THE CRITICAL PART
    error_context = ""
    if error_message:
        error_context = (
            f"\n\nThe specific parsing error was: {error_message}\n"
            f"Please fix this specific issue."
        )
    
    repair_system = """You are a JSON repair specialist.
Fix the malformed JSON and return ONLY valid JSON.
Common fixes:
- Replace single quotes with double quotes
- Add missing quotes around keys
- Remove trailing commas
- Close unclosed brackets
Return ONLY the fixed JSON. No explanation."""
    
    messages = [
        {"role": "system", "content": repair_system},
        {"role": "user", "content": f"Fix this JSON:{error_context}\n\n{text[:4000]}"},
    ]
    
    repaired_text, error = self.repair_provider.chat(messages, temperature=0.0)
    if error:
        return None
    
    return self._try_strict_json(repaired_text)
```

**Why this works:** Research from [Self-Refine](https://arxiv.org/abs/2303.17651) and the [Instructor library](https://github.com/jxnl/instructor) shows that LLMs are much better at fixing errors when they know *what* the error is. Compare:

```python
# Weak (generic retry):
"Your output was not valid JSON. Try again."

# Strong (error feedback):
"Your output was not valid JSON. The error was: 
'Expecting property name enclosed in double quotes: line 1 column 2'.
Fix this specific issue."
```

## Implementation: Phase 6 — Nested Schema Validation

Simple type-checking misses errors in nested structures. We validate recursively:

```python
def _validate_schema(self, data: Any, schema: Dict) -> Tuple[bool, List[str]]:
    """
    Validate parsed data against a nested schema.
    
    Schema format:
        {"concepts": [{"name": str, "explanation": str}]}
        ↑ key        ↑ list of dicts with these fields
    """
    errors = []
    
    if not isinstance(data, dict):
        return False, [f"Expected dict, got {type(data).__name__}"]
    
    for key, expected_type in schema.items():
        if key not in data:
            errors.append(f"Missing required key: '{key}'")
            continue
        
        actual_value = data[key]
        
        # Handle nested schemas: {"concepts": [{"name": str}]}
        if isinstance(expected_type, list) and len(expected_type) == 1 \
           and isinstance(expected_type[0], dict):
            if not isinstance(actual_value, list):
                errors.append(f"'{key}' should be list")
                continue
            
            item_schema = expected_type[0]
            for i, item in enumerate(actual_value):
                if not isinstance(item, dict):
                    errors.append(f"'{key}[{i}]' should be dict")
                    continue
                
                # Recursively validate each item
                is_valid, nested_errors = self._validate_schema(item, item_schema)
                if not is_valid:
                    errors.extend([f"{key}[{i}].{e}" for e in nested_errors])
        
        # Handle simple type checks
        elif expected_type == list and not isinstance(actual_value, list):
            errors.append(f"'{key}' should be list")
        elif expected_type == str and not isinstance(actual_value, str):
            errors.append(f"'{key}' should be string")
    
    return len(errors) == 0, errors
```

**Example:**

```python
schema = {
    "concepts": [{"name": str, "explanation": str}],
    "equations": [{"latex": str}],
}

# This data has a missing field in concepts[1]:
data = {
    "concepts": [
        {"name": "FEM", "explanation": "The finite element method"},
        {"name": "Stiffness"},  # ❌ Missing "explanation"
    ],
    "equations": [{"latex": "Ku = F"}],
}

is_valid, errors = parser._validate_schema(data, schema)
# is_valid = False
# errors = ["concepts[1].Missing required key: 'explanation'"]
```

## Usage

### Basic Usage

```python
from llm_parser import UniversalLLMJSONParser

parser = UniversalLLMJSONParser(verbose=True)
result = parser.parse(llm_output)
```

### With Schema Validation

```python
schema = {
    "concepts": [{"name": str, "explanation": str, "source_ids": list}],
    "equations": [{"name": str, "latex": str}],
}
result = parser.parse(llm_output, schema=schema, model_name="llama-3.1-8b")
```

### With LLM Repair (Expensive)

```python
parser = UniversalLLMJSONParser(
    enable_repair=True,
    repair_provider=my_cloudflare_provider,
)
result = parser.parse(llm_output)
```

### Checking Statistics

```python
stats = parser.get_stats()
# Example output:
# {
#   "llama-3.1-8b:strict": 12,
#   "llama-3.1-8b:normalized": 5,
#   "llama-3.1-8b:candidate_extraction": 2,
# }
```

## Key Design Decisions

| Decision | Rationale | Reference |
|---|---|---|
| Content-agnostic scoring | Our pipeline expects JSON output. Penalizing JSON strings would reject valid responses. | [Let Me Speak Freely?](https://arxiv.org/abs/2404.14394) |
| Error feedback in retries | Specific error messages improve repair success by ~40% vs generic messages. | [Self-Refine](https://arxiv.org/abs/2303.17651) |
| Truncation repair | max_tokens cutoff is the #1 cause of JSON parse failures in our pipeline. | Empirical observation |
| Adaptive stats | Track which strategies work for which models to optimize future runs. | [Instructor](https://github.com/jxnl/instructor) |
| No JSON penalty in scoring | The extractor must not judge content format, only structural properties. | [Let Me Speak Freely?](https://arxiv.org/abs/2404.14394) |

---

## References & Citations

1. **Madaan, A., et al.** "Self-Refine: Iterative Refinement with Self-Feedback." *NeurIPS 2023*. [arxiv.org/abs/2303.17651](https://arxiv.org/abs/2303.17651)

2. **Shinn, N., et al.** "Reflexion: Language Agents with Verbal Reinforcement Learning." *NeurIPS 2023*. [arxiv.org/abs/2303.11366](https://arxiv.org/abs/2303.11366)

3. **Gou, Z., et al.** "CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing." *ICLR 2024*. [arxiv.org/abs/2305.11738](https://arxiv.org/abs/2305.11738)

4. **"Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models."** *arXiv preprint*, 2024. [arxiv.org/abs/2404.14394](https://arxiv.org/abs/2404.14394)

5. **Beurer-Kellner, L., et al.** "Efficient Guided Generation for LLMs." *arXiv preprint*, 2023. [arxiv.org/abs/2307.09702](https://arxiv.org/abs/2307.09702)

6. **Instructor Library** — Structured output extraction with Pydantic and retry. [github.com/jxnl/instructor](https://github.com/jxnl/instructor)

7. **Outlines** — Constrained decoding with finite-state machines. [github.com/dottxt-ai/outlines](https://github.com/dottxt-ai/outlines)

8. **SGLang** — Structured generation language. [github.com/sgl-project/sglang](https://github.com/sgl-project/sglang)

9. **OpenAI** "Introducing Structured Outputs in the API." [openai.com/index/introducing-structured-outputs-in-the-api](https://openai.com/index/introducing-structured-outputs-in-the-api/)

10. **LangChain** Output Parsers documentation. [python.langchain.com/docs/how_to/output_parser_structured](https://python.langchain.com/docs/how_to/output_parser_structured)