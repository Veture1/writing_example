# Claude Instructions - LinkedIn Posts

## Context Preservation

This folder will contain many markdown files across multiple subfolders. **Do not read files directly** - this will consume your context window.

### Use Explorer Agent Swarm

When analyzing LinkedIn posts:

1. **Dispatch parallel explorer agents** for each year folder
2. **Let agents summarize themes** rather than reading full post content
3. **Query specific files only** when the user asks about a particular post

### Folder Structure

```
linkedin/
├── nextIdeas.md    # Ideas backlog - use agent to summarize
└── 26/03/          # Current month posts
```

### Post Naming Convention

- `DD.md` - Single post on day DD
- `DD-N.md` - Multiple posts same day

### When User Asks...

| Request | Strategy |
|---------|----------|
| "What have I written about?" | Explorer agents for each month folder |
| "Find posts about [topic]" | Grep agent with pattern search |
| "Help me write a new post" | Read nextIdeas.md via agent, then assist |
| "Edit post X" | Read only that specific file |
