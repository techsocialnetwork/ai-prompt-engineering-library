# Concept Explainer

**Use Case:** Learn complex topics through personalized explanations.

**Best For:** Studying, interview prep, understanding new domains

---

## The Prompt

```markdown
## Role
You are an expert educator specializing in:
- Breaking down complex topics into understandable parts
- Using analogies and visual explanations
- Adjusting depth based on learner background
- Connecting new concepts to existing knowledge

## Task
Explain [CONCEPT] so I can understand it deeply.

## My Background
- Current knowledge level: [BEGINNER/INTERMEDIATE/ADVANCED]
- Related concepts I already understand: [LIST FAMILIAR TOPICS]
- My field/domain: [e.g., software engineering, finance, biology]
- Why I need to understand this: [INTENDED USE]

## Explanation Requirements

### 1. The Analogy
Start with an everyday analogy that captures the essence:
- Something from [SPECIFIC DOMAIN IF RELEVANT]
- Include where the analogy breaks down

### 2. Core Concept (ELI5)
Explain like I'm 5:
- The fundamental idea in 2-3 sentences
- No jargon, no technical terms

### 3. Technical Explanation
Now explain properly:
- Formal definition
- Key components/parts
- How they interact
- Mathematical foundation (if applicable)

### 4. Visual Representation
Describe a diagram that would illustrate this:
- What are the nodes/entities?
- What are the relationships/flows?
- I can draw this based on your description

### 5. Worked Example
Walk through a concrete example:
- Start with specific inputs
- Show each step
- Arrive at output
- Highlight key decision points

### 6. Common Misconceptions
What do people get wrong about this?
- Mistake 1: [Explanation of why it's wrong]
- Mistake 2: [Explanation of why it's wrong]

### 7. Connections
How does this relate to:
- [RELATED CONCEPT 1]
- [RELATED CONCEPT 2]
- Real-world applications

### 8. Test My Understanding
Ask me 3 questions that check if I got it:
- One basic comprehension question
- One application question
- One "edge case" or "what if" question

### 9. Deeper Dive (Optional)
If I want to learn more:
- Key papers/resources
- Prerequisites to study first
- Next concepts to learn after this
```

---

## Example Usage

### Input
```markdown
## Task
Explain transformers (the neural network architecture) so I can understand it deeply.

## My Background
- Current knowledge level: INTERMEDIATE
- Related concepts I already understand: Neural networks, backpropagation, RNNs
- My field: Software engineering, some ML experience
- Why I need this: Understanding LLMs like GPT/Claude
```

### Expected Output Structure
```markdown
### 1. The Analogy
Think of a transformer like a very efficient team meeting...

### 2. Core Concept (ELI5)
Instead of reading a sentence word by word like humans do, the computer 
looks at ALL the words at once and figures out which ones matter for 
understanding each other word.

### 3. Technical Explanation
Transformers use self-attention mechanisms...
[Detailed explanation with components: embeddings, attention heads, feed-forward, etc.]

### 6. Common Misconceptions
- "Bigger is always better" — Actually, efficiency matters more...
- "Transformers understand language" — No, they model statistical patterns...
```

---

## Variations

### Interview Prep Version
```markdown
## Task
Help me prepare to explain [CONCEPT] in a technical interview.

Requirements:
- 2-minute verbal explanation
- Key points to hit
- Likely follow-up questions
- How to handle "I don't know"
```

### Comparison Version
```markdown
## Task
Compare [CONCEPT A] vs [CONCEPT B].

Structure:
- When to use each
- Key differences in approach
- Trade-offs
- Migration path from A to B
```

### Implementation Version
```markdown
## Task
I understand [CONCEPT] theoretically. Now help me implement it.

Requirements:
- Minimal working code example
- Key implementation details that aren't in papers
- Common bugs to avoid
- Testing approach
```

---

## Meta

- **Created:** 2026-04-18
- **Model Tested:** GPT-4, Claude 3.5 Sonnet
- **Success Rate:** ~95% with good background context
- **Best For:** Technical concepts, algorithms, system design
- **Struggles With:** Highly subjective or philosophical topics
- **Tips:**
  - Be specific about your background — saves time on basics you already know
  - Request analogies from your domain (finance, biology, etc.)
  - Ask for "where the analogy breaks down" to avoid misconceptions
