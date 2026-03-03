# Build Writing Style

Analyze the user's existing writing across this repository and generate a personalized writing style skill.

## Instructions

You are building a comprehensive writing style profile. Follow these steps:

### Phase 1: Collect Writing Samples

Use explorer agents to gather content from all writing folders in parallel:

1. **LinkedIn posts** - Dispatch agents to each year/month folder under `linkedin/`
2. **Blog posts** - Dispatch agents to `blog/personal_website/` and `blog/company_blog/`
3. **Papers** - Dispatch agent to `paper/` for academic writing samples

For each content type, have the agent extract:
- 3-5 representative posts/articles (full text)
- Note the range of topics covered

**Minimum requirement**: You need at least 5 posts total to build a meaningful style profile. If fewer exist, inform the user and suggest they write more first.

### Phase 2: Analyze Patterns

For each content type (LinkedIn, blog, academic), analyze:

1. **Sentence structure**
   - Average sentence length (word count)
   - Ratio of simple vs. complex sentences
   - Use of dependent clauses

2. **Vocabulary and tone**
   - Formality level (casual, professional, academic)
   - Jargon usage patterns
   - Active vs. passive voice ratio
   - First/second/third person preference

3. **Structural patterns**
   - How posts open (hook style)
   - Paragraph length and rhythm
   - Use of lists, questions, data points
   - How posts close (CTA, reflection, question)

4. **Formatting habits**
   - Line breaks between paragraphs
   - Use of bold, italics, emojis
   - Hashtag patterns (LinkedIn)
   - Section headers

5. **Language**
   - Primary language(s) used
   - Bilingual patterns if applicable

### Phase 3: Generate the Skill File

Write the style guide to `.claude/skills/ghostwriter-skill/SKILL.md` using this structure:

```markdown
---
name: ghostwriter
description: Writing style guide for [USER NAME] across [list content types]
---

# Ghostwriter Skill

## Activation
TRIGGER: When user asks to write, edit, or review content for LinkedIn, blog, academic papers, or website.

## Style 1: LinkedIn Posts
[Analyzed patterns specific to LinkedIn]

## Style 2: Blog Posts - Personal Website
[Analyzed patterns for personal blog]

## Style 3: Blog Posts - Company Blog
[Analyzed patterns for company blog]

## Style 4: Academic Papers
[Analyzed patterns for academic writing]

## Universal Principles
[Cross-cutting patterns that apply to all formats]

## Decision Framework
[When to use which style based on context]
```

### Phase 4: Confirm with User

Present a summary of the detected style to the user:
- Key characteristics per content type
- Any patterns you're uncertain about
- Ask if adjustments are needed

Then write the final SKILL.md file.

## Output

After completion, inform the user:
- Their writing style skill has been saved
- It will automatically activate when they ask for writing help
- They can update it anytime with `/update-writing-style`
- They can manually edit `.claude/skills/ghostwriter-skill/SKILL.md` for fine-tuning
