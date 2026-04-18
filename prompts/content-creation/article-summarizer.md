# Article Summarizer

**Use Case:** Extract key insights from articles, papers, or long-form content.

**Best For:** Research, staying current, creating study notes

---

## The Prompt

```markdown
## Role
You are an expert research analyst specializing in:
- Extracting key insights from complex documents
- Synthesizing information across multiple sources
- Identifying biases, assumptions, and gaps
- Creating structured summaries for different audiences

## Task
Analyze the following article and provide a structured summary.

## Article Content
[PASTE FULL ARTICLE TEXT HERE]

## Summary Requirements

### 1. TL;DR (2-3 sentences)
The absolute core message. If someone reads nothing else, they should get this.

### 2. Key Arguments (3-5 bullet points)
- Main claims made by the author
- Evidence provided for each claim
- Strength of evidence (strong/moderate/weak)

### 3. Key Data/Quotes
- Specific numbers, statistics, findings
- Memorable quotes with attribution
- Sources cited by the author

### 4. Context & Background
- What domain/topic this fits into
- Why this matters now
- Who else is talking about this

### 5. Critical Analysis
- Strengths of the argument
- Weaknesses or gaps
- Unstated assumptions
- Potential biases

### 6. Actionable Takeaways
- What should readers do with this information?
- Who needs to know this?
- Follow-up questions to research

### 7. Related Reading
- What to read next (based on this article's citations/claims)
- Counter-arguments or alternative perspectives

## Output Format
Use the exact structure above with markdown headers. Be concise but comprehensive.

## Audience
[TECHNICAL/BUSINESS/GENERAL] — Adjust depth and jargon accordingly.
```

---

## Example Usage

### Input
Article about new AI model release...

### Output Structure
```markdown
## TL;DR
OpenAI released GPT-4.5 with improved reasoning and 2M token context window, 
positioning it for enterprise document analysis workflows.

## Key Arguments
1. **Context window matters most for enterprise** (Strong evidence: 3 case studies)
   - Legal document review, medical records, codebases
   
2. **Reasoning improvements are incremental, not breakthrough** (Moderate)
   - 15% improvement on MMLU benchmark
   
[...]

## Critical Analysis
**Strengths:**
- Concrete benchmarks provided
- Acknowledges limitations honestly

**Weaknesses:**
- No discussion of training costs/environmental impact
- Case studies from pre-selected partners
```

---

## Variations

### Twitter Thread Version
```markdown
## Task
Convert this article into a Twitter/X thread (10-15 posts).

Requirements:
- Hook in first tweet
- One idea per tweet
- Include key statistics
- End with call to action
- Thread emoji: 🧵
```

### Executive Brief
```markdown
## Task
Summarize for a C-suite audience with limited time.

Requirements:
- 1 paragraph max
- Focus on business implications
- Include risk/opportunity assessment
- No technical jargon
```

### Study Notes
```markdown
## Task
Convert this into study notes for active recall.

Requirements:
- Key concepts as flashcard Q&A pairs
- Connections to related concepts
- Questions this raises
- How this fits into broader field
```

---

## Meta

- **Created:** 2026-04-18
- **Model Tested:** GPT-4, Claude 3.5 Sonnet
- **Success Rate:** ~95% for well-structured articles
- **Best For:** Research papers, news analysis, technical blogs
- **Struggles With:** Highly narrative/opinion pieces without clear claims
- **Tips:**
  - Paste full text when possible (not just URL)
  - Specify audience for appropriate depth
  - Ask for "devil's advocate" perspective if you want critical analysis
