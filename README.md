# AI Prompt Engineering Library

> A curated collection of battle-tested prompts for LLMs, organized by use case and optimized for consistent, high-quality outputs.

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 🎯 Purpose

This library serves as:
- **Personal reference** — Prompts that work, documented for reuse
- **Learning resource** — Understanding *why* certain prompts work
- **Portfolio piece** — Demonstrates systematic approach to LLM interaction
- **Starting point** — Templates for new prompt engineering projects

---

## 📁 Structure

```
ai-prompt-engineering-library/
├── prompts/                    # Organized by use case
│   ├── code-generation/       # Writing, refactoring, explaining code
│   ├── data-analysis/         # SQL, pandas, visualization prompts
│   ├── content-creation/      # Writing, editing, summarizing
│   ├── debugging/             # Error diagnosis, troubleshooting
│   ├── learning/              # Explaining concepts, study aids
│   └── meta/                  # Prompts about prompts (improvement, analysis)
├── examples/                   # Real-world usage examples
├── results/                    # Before/after comparisons
├── templates/                  # Reusable prompt templates
└── tools/                      # Helper scripts
```

---

## 🚀 Quick Start

### Using a Prompt

1. Browse the `prompts/` directory for your use case
2. Copy the `.md` file content
3. Paste into your LLM interface (ChatGPT, Claude, local Ollama, etc.)
4. Fill in any `[VARIABLES]`
5. Iterate based on output

### Example

```markdown
## Role
You are an expert Python developer specializing in data processing with pandas.

## Task
Write a function that [DESCRIPTION OF WHAT YOU NEED]

## Requirements
- Handle edge cases: empty DataFrames, null values, type mismatches
- Include type hints
- Add docstring with Args, Returns, Raises
- Optimize for memory efficiency on large datasets (>1M rows)

## Input Schema
```python
# Example input data structure
```

## Output Format
Return only the function code, no explanations.
```

---

## 📊 Prompt Categories

| Category | Purpose | Example Use |
|----------|---------|-------------|
| **Code Generation** | Write, refactor, explain code | "Write a FastAPI endpoint with auth" |
| **Data Analysis** | SQL, pandas, visualization | "Analyze this CSV for trends" |
| **Content Creation** | Writing, editing, summarizing | "Summarize this article in 3 bullets" |
| **Debugging** | Error diagnosis, fixes | "Explain this traceback" |
| **Learning** | Concept explanation, study aids | "Explain transformers like I'm 5" |
| **Meta** | Prompt improvement, analysis | "Make this prompt more specific" |

---

## 🧠 Methodology

Each prompt follows a consistent structure:

1. **Role** — Who the AI should be (expert, beginner, specific persona)
2. **Task** — What to do (clear, actionable instruction)
3. **Context** — Background information needed
4. **Requirements** — Constraints and must-haves
5. **Format** — How the output should look
6. **Examples** — (Optional) Few-shot examples for complex tasks

### Principles

- **Specificity beats length** — Clear constraints > verbose instructions
- **Structure matters** — Consistent formatting improves reliability
- **Iterate in public** — Document what worked and what didn't
- **Version your prompts** — Save iterations to track improvement

---

## 📝 Contributing (to yourself)

When you discover a great prompt:

1. Save it in the appropriate category
2. Document what worked and why
3. Note which model/version it was tested on
4. Add to `results/` if you have before/after comparisons

---

## 🔧 Tools

### Prompt Tester

```bash
# Test a prompt against multiple models
python tools/test_prompt.py prompts/code-generation/python-function.md --models gpt-4,claude-3,llama3.1
```

### Prompt Optimizer

```bash
# Use meta-prompts to improve your prompts
python tools/optimize_prompt.py prompts/my-prompt.md
```

---

## 📈 Stats

- **Total Prompts:** 0 (just getting started!)
- **Categories:** 6
- **Last Updated:** April 2026

---

## 🎓 Learning Path

1. Start with `templates/base-prompt-template.md`
2. Study examples in each category
3. Copy and modify for your use case
4. Document results in `results/`
5. Refine based on what works

---

## 📚 Resources

- [Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Anthropic's Prompt Engineering](https://docs.anthropic.com/claude/docs/prompt-engineering)
- [OpenAI Best Practices](https://platform.openai.com/docs/guides/prompt-engineering)

---

## 📝 License

MIT — Use, modify, share freely.

---

**Status:** 🚧 Active development — Building the foundation

*Part of the AI learning portfolio: [ibm-ai-course-analytics](https://github.com/techsocialnetwork/ibm-ai-course-analytics)*
