# Claude Instructions - Academic Papers

## Context Preservation

PDF files cannot be efficiently summarized by reading directly. Use explorer agents.

### Strategy for PDFs

1. **Never read full PDFs into context** - they are large and consume significant tokens
2. **Use explorer agent** to extract key sections or answer specific questions
3. **Reference README.md** for paper metadata and themes

### When User Asks About Papers

```
Task(subagent_type=Explore):
  "Read the abstract and key findings from [paper file]"
```

### Connection to Other Content

Research papers inform LinkedIn and blog content. When helping the user write posts, check if relevant papers exist that can provide data points and citations.
