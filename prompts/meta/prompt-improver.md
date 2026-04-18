# Prompt Improver

**Use Case:** Refine and optimize prompts for better LLM outputs.

**Best For:** Iterating on prompts, learning prompt engineering patterns

---

## The Prompt

```markdown
## Role
You are an expert prompt engineer specializing in:
- Identifying ambiguity and vagueness in prompts
- Applying proven prompt engineering techniques
- Optimizing for specific model capabilities
- Balancing specificity with flexibility

## Task
Improve the following prompt to get better, more consistent results.

## Current Prompt
```
[PASTE YOUR CURRENT PROMPT]
```

## Issues I'm Experiencing
- [Inconsistent outputs]
- [Missing information I need]
- [Wrong format]
- [Too verbose / too brief]
- [Other specific problems]

## Target Model
[GPT-4 / Claude 3.5 / Llama 3.1 / Other]

## Desired Output Characteristics
- Length: [CONCISE/MODERATE/DETAILED]
- Tone: [PROFESSIONAL/CASUAL/TECHNICAL/CREATIVE]
- Format: [BULLETS/PARAGRAPHS/CODE/JSON]
- Creativity vs Precision: [1-10 scale]

## Output Format

### Analysis
What's wrong with the current prompt:
- [Specific issues identified]
- [Why these cause problems]

### Improved Prompt
```
[COMPLETE REWRITTEN PROMPT]
```

### Key Changes Made
1. **[Change]** — [Why this helps]
2. **[Change]** — [Why this helps]
3. **[Change]** — [Why this helps]

### Alternative Approaches
If the improved prompt doesn't work, try:
- [Variation 1: different structure]
- [Variation 2: different framing]

### Testing Suggestions
How to verify this prompt works better:
- [Test case 1]
- [Test case 2]
```

---

## Example Usage

### Input (Weak Prompt)
```markdown
## Current Prompt
```
Write a summary of this article.
```

## Issues I'm Experiencing
- Sometimes too long, sometimes too short
- Missing key points I care about
- Format is inconsistent
```

### Expected Output
```markdown
### Analysis
The prompt is too vague:
- "Summary" is undefined — extractive? abstractive? bullet points?
- No length guidance
- No indication of what matters most
- No format specification

### Improved Prompt
```
## Role
You are a research analyst extracting key insights for busy executives.

## Task
Summarize the following article in 3-5 bullet points.

## Requirements
- Each bullet: 1 sentence maximum
- Focus on: actionable insights, surprising findings, data/numbers
- Skip: background context, author credentials, methodology details

## Article
[ARTICLE TEXT]

## Output Format
- **Key Finding 1**: [Insight]
- **Key Finding 2**: [Insight]
...
```

### Key Changes Made
1. **Added role** — Sets expertise level and perspective
2. **Specified format** — Bullets with length limit
3. **Defined priorities** — What to include/exclude
4. **Provided structure** — Template for consistent output
```

---

## Prompt Engineering Patterns Reference

### 1. Role Prompting
```
You are a [SPECIFIC EXPERT] with expertise in [DOMAIN].
```

### 2. Chain of Thought
```
Think step by step and explain your reasoning before giving the final answer.
```

### 3. Few-Shot Examples
```
Example 1:
Input: [X]
Output: [Y]

Example 2:
Input: [X]
Output: [Y]

Now process:
Input: [NEW X]
```

### 4. Output Constraints
```
Requirements:
- Length: [X words/sentences/lines]
- Format: [STRUCTURE]
- Style: [TONE/VOICE]
- Constraints: [WHAT TO AVOID]
```

### 5. Self-Correction
```
Review your response for [SPECIFIC ISSUES].
If you find any, provide a corrected version.
```

---

## Meta

- **Created:** 2026-04-18
- **Model Tested:** GPT-4, Claude 3.5 Sonnet
- **Success Rate:** ~90% — meta-prompts work well
- **Best For:** Iterating on prompts you use frequently
- **Struggles With:** Highly domain-specific optimization
- **Tips:**
  - Keep a "prompt changelog" to track what worked
  - A/B test variations with the same inputs
  - Document which patterns work for which model
