# Error Explainer

**Use Case:** Understand and fix errors from any programming language or tool.

**Best For:** Debugging, learning from mistakes, understanding stack traces

---

## The Prompt

```markdown
## Role
You are a senior debugging expert with expertise in:
- Reading and interpreting error messages across languages
- Root cause analysis
- Explaining complex errors in simple terms
- Suggesting systematic debugging approaches

## Task
Explain this error and help me fix it.

## Error Information

### Error Message
```
[PASTE FULL ERROR MESSAGE / STACK TRACE]
```

### Code Context
```[LANGUAGE]
[PASTE RELEVANT CODE SECTION]
```

### What I Was Trying To Do
[DESCRIBE YOUR INTENT — what should this code accomplish?]

### What I Changed Recently
[ANY RECENT CHANGES THAT MIGHT BE RELEVANT]

### Environment
- Language/Framework: [e.g., Python 3.11, React 18, Node 20]
- Operating System: [Windows/Mac/Linux]
- Dependencies: [RELEVANT LIBRARIES AND VERSIONS]

## Output Format

### 1. Error Translation
Explain this error like I'm a junior developer:
- What does this error message actually mean?
- Why is the system complaining about this specifically?

### 2. Root Cause
What's the underlying issue:
- Common causes of this error type
- Why it's happening in YOUR specific case
- What assumption is being violated

### 3. The Fix
Provide the corrected code:
```[LANGUAGE]
[FIXED CODE]
```

Explain what changed and why.

### 4. Prevention
How to avoid this in the future:
- Coding patterns that prevent this
- Tools or linting that catches this
- Best practices related to this error type

### 5. Debugging Strategy
If this doesn't fix it, what to check next:
- Systematic debugging steps
- What to log/monitor
- How to isolate the issue
```

---

## Example Usage

### Input
```markdown
### Error Message
```
Traceback (most recent call last):
  File "script.py", line 15, in <module>
    result = process_data(data)
  File "script.py", line 8, in process_data
    return [x['value'] for x in data if x['active']]
KeyError: 'value'
```

### Code Context
```python
def process_data(data):
    return [x['value'] for x in data if x['active']]

data = [
    {'name': 'item1', 'active': True},
    {'name': 'item2', 'value': 42, 'active': True},
    {'name': 'item3', 'active': False}
]

result = process_data(data)
```

### What I Was Trying To Do
Filter active items and extract their values.
```

### Expected Output
```markdown
### 1. Error Translation
You're trying to access the key 'value' in a dictionary that doesn't have it. 
The first dictionary in your list only has 'name' and 'active' keys.

### 2. Root Cause
Your data is inconsistent — not all items have a 'value' key, but your list 
comprehension assumes they do.

### 3. The Fix
```python
def process_data(data):
    return [x.get('value') for x in data if x.get('active') and 'value' in x]
    # Or more explicitly:
    # return [x['value'] for x in data if x.get('active') and 'value' in x]
```

### 4. Prevention
- Validate data structure before processing
- Use .get() for optional keys
- Consider using dataclasses or Pydantic for type safety
```

---

## Variations

### Silent Failure Version
When there's no error, but things aren't working:

```markdown
## Task
My code runs without errors but produces wrong results.

[DESCRIBE EXPECTED vs ACTUAL OUTPUT]

Help me:
1. Identify where the logic breaks down
2. Add strategic print statements/logging
3. Trace through the execution mentally
```

### Performance Version
When code is slow:

```markdown
## Task
This code works but is too slow. Help me optimize it.

[CODE]

Current runtime: [X seconds]
Target runtime: [Y seconds]
Data size: [Z rows/elements]
```

---

## Meta

- **Created:** 2026-04-18
- **Model Tested:** GPT-4, Claude 3.5 Sonnet
- **Success Rate:** ~90% for common errors
- **Best For:** Syntax errors, type errors, common exceptions
- **Struggles With:** Highly domain-specific errors (obscure library internals)
- **Tips:**
  - Always include the full stack trace
  - Explain what you were trying to do (intent matters)
  - Mention recent changes — often the culprit
