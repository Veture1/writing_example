# Update Writing Style

Update the existing writing style skill based on recent posts, evolving patterns, and explicit user directives.

**Arguments**: $ARGUMENTS

## Instructions

You are updating an existing writing style profile. The current profile lives at `.claude/skills/ghostwriter-skill/SKILL.md`.

### Phase 0: Parse User Directives

Check if the user provided arguments with this command. Arguments may include:

- **Tone directives**: "more conversational", "less academic", "sharper", "warmer"
- **Style targets**: "shorter sentences", "more data-driven", "use more questions"
- **Content-type focus**: "focus on LinkedIn", "make blog posts punchier"
- **Specific changes**: "stop using passive voice", "add more hooks", "less jargon"

Examples:
- `/update-writing-style more direct and punchy, especially for LinkedIn`
- `/update-writing-style shorter sentences across the board, max 12 words`
- `/update-writing-style company blog should sound less formal, more like my LinkedIn voice`

If arguments are provided, these are **intentional directives that take priority** over detected patterns. They represent where the user wants their style to go, not just where it has been.

If no arguments are provided, proceed with pattern-based detection only (Phase 2 onward).

### Phase 1: Load Current Profile

Read the existing SKILL.md file. If it doesn't exist, tell the user to run `/build-writing-style` first.

Note the current style characteristics for comparison.

### Phase 2: Find Recent Content

Use explorer agents to identify posts written since the style was last built/updated:

1. Check git log for recently added `.md` files across `linkedin/`, `blog/`, and `paper/`
2. If git history isn't available, read the README files in each month folder and compare against what's documented in the current SKILL.md

Collect the full text of all recent posts (written after the last style update).

### Phase 3: Analyze Evolution

Compare recent writing against the existing style profile, combining two sources of truth:

**A. Detected patterns** (from recent posts):
1. **What stayed the same** - Core patterns that remain consistent
2. **What changed** - New patterns, shifted preferences, evolved voice
3. **New content types** - Any new formats not covered in the current profile

Specifically look for:
- Changes in average sentence length
- New vocabulary or tone shifts
- Different structural patterns
- New formatting habits
- Additional languages

**B. User directives** (from arguments, if provided):
- Map each directive to specific SKILL.md parameters (e.g., "punchier" → shorter sentences, stronger verbs, more imperative voice)
- If a directive conflicts with a detected pattern, **the directive wins** - the user is intentionally steering their style
- If a directive applies to a specific content type, only modify that section
- If a directive is general, apply it across all relevant styles

### Phase 4: Present Changes

Show the user a diff-style summary, clearly separating detected vs. directed changes:

```
Style Update Summary
====================

Detected from recent posts:
  LinkedIn Posts:
    - Sentence length: 12 words avg → 10 words avg (getting more concise)
    - New pattern: Started using numbered lists more frequently
    - Unchanged: Strong opening hooks, short paragraphs

  Blog Posts:
    - New sub-style detected: [describe]
    - Tone shift: [describe]

  No changes detected for: Academic Papers

Applied from your directives:
  LinkedIn Posts:
    - Tone: more conversational (was: professional-neutral)
    - Added: rhetorical questions as hooks

  All styles:
    - Max sentence length: 12 words (was: 15 words)
```

If there are no user directives, skip the "Applied from your directives" section.

Ask the user to confirm the updates before applying.

### Phase 5: Update SKILL.md

Apply confirmed changes to `.claude/skills/ghostwriter-skill/SKILL.md`:
- Preserve the overall structure
- Update specific metrics and patterns
- Add new sections if new content types emerged
- Keep the decision framework current

## When to Run

Recommend running this command:
- After writing 5+ new posts since the last update
- When the user feels their style has evolved
- After starting a new content type (e.g., first paper, new blog)
- When the user wants to intentionally shift their tone or style
- Quarterly as a routine maintenance task

## Usage Examples

```
/update-writing-style
```
Pure detection mode - analyzes recent posts and updates the profile.

```
/update-writing-style more direct, less hedging
```
Applies the directive across all content types, plus detects recent patterns.

```
/update-writing-style LinkedIn should be punchier, blog posts can stay as they are
```
Targeted directive - only modifies the LinkedIn style section.

```
/update-writing-style I want to sound more like [author/publication]
```
Interprets the reference and maps it to concrete style parameters.
