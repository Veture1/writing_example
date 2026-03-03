# Claude Instructions

## Context Preservation Strategy

When exploring this repository, use a **swarm of small explorer agents** rather than reading files directly. This preserves your main conversation context for reasoning and user interaction.

### Recommended Approach

1. **Use Task tool with `subagent_type=Explore`** to dispatch lightweight agents for file discovery and content analysis
2. **Parallelize exploration** - launch multiple explorer agents simultaneously for different folders
3. **Keep main context clean** - let agents summarize findings rather than loading full file contents into your context
4. **Delegate reading** - have explorer agents read and summarize individual posts rather than reading them yourself

### Example Workflow

```
User: "What topics have I covered in my LinkedIn posts?"

Instead of:
- Reading each file directly (destroys context)

Do:
- Launch explorer agent for linkedin/25/
- Launch explorer agent for linkedin/26/
- Agents return summaries
- You synthesize without loading raw content
```

### Repository Structure

- `linkedin/` - LinkedIn posts organized by year/month
- `blog/` - Blog posts for personal website and company blog
- `paper/` - Academic research documents
- `presentation/` - Presentation materials
- `reference/` - External reference materials
- See README.md for full structure

### Content Themes

<!-- Update these as your content develops -->
Replace with your actual themes as you build content.

## Writing Style

This repository includes slash commands to build and maintain your personal writing style:

- **`/build-writing-style`** - Analyze your existing posts and generate a personalized writing style skill
- **`/update-writing-style`** - Update your style guide based on recent posts

Run `/build-writing-style` after you have written 5-10 posts to generate an effective style profile.

## Pre-Commit Documentation Check

**Before pushing any commits**, ensure all documentation is up to date:

### Checklist

1. **README.md files** - Verify each folder's README reflects current contents:
   - New files are listed in the appropriate README
   - Removed files are no longer referenced
   - Theme summaries match actual content

2. **Folder structure** - If new folders were created:
   - Create `README.md` for the new folder
   - Create `CLAUDE.md` with exploration instructions
   - Update parent folder's README to reference the new folder

3. **Main README.md** - Update the repository structure tree if folders changed

### Automation Strategy

Use explorer agents to verify documentation:

```
Task(subagent_type=Explore):
  "Compare files in linkedin/26/01/ with its README.md - list any discrepancies"
```

### When to Update

- Adding new posts: Update month folder README with new entry
- New month folder: Create README.md and CLAUDE.md, update year README
- New year folder: Create full folder structure with documentation
- New paper: Update paper/README.md with paper metadata
