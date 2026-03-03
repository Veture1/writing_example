# Claude Instructions - Blog Posts

## Context Preservation

Use explorer agents to analyze blog posts rather than reading directly.

### Structure

Two sub-projects with different tones:
- `personal_website/` - Personal voice, longer analysis
- `company_blog/` - Educational, authoritative, company perspective

### File Naming

- `MM_DD.md` - Article by month and day

### When User Asks...

| Request | Strategy |
|---------|----------|
| "What blogs have I written?" | Explorer agents for each sub-project |
| "Help me write a blog post" | Ask which blog (personal or company), then assist |
| "Edit blog X" | Read only that specific file |
