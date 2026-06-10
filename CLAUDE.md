# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

---

## Repository Guide (for AI assistants and contributors)

> This section documents the repository itself. If you copied this file into another project, this section is irrelevant there — remove it.

### Purpose

This repository distributes Karpathy-inspired behavioral guidelines for AI coding assistants. The same four principles are maintained in sync across three delivery formats:

| Format | File | Used by |
|--------|------|---------|
| Claude Code per-project | `CLAUDE.md` | Users who `curl` the file into their project |
| Claude Code plugin/skill | `skills/karpathy-guidelines/SKILL.md` + `.claude-plugin/` | Users who install via the plugin marketplace |
| Cursor project rule | `.cursor/rules/karpathy-guidelines.mdc` | Users who open this repo in Cursor, or copy the rule to another project |

### File Structure

```
/
├── CLAUDE.md                              # Behavioral guidelines + this repo guide
├── CURSOR.md                              # Cursor-specific setup instructions
├── EXAMPLES.md                            # Code examples for each principle (bad vs. good)
├── README.md                              # Main README with install instructions (English)
├── README.zh.md                           # Simplified Chinese translation of README
├── .claude-plugin/
│   ├── plugin.json                        # Plugin metadata (name, version, author, skills ref)
│   └── marketplace.json                   # Marketplace listing (id, description, category)
├── .cursor/
│   └── rules/
│       └── karpathy-guidelines.mdc        # Cursor rule with alwaysApply: true frontmatter
└── skills/
    └── karpathy-guidelines/
        └── SKILL.md                       # Claude Code skill with YAML frontmatter
```

### The Sync Rule (critical)

**Whenever the four principles change, update all three content files in the same commit:**

1. `CLAUDE.md` — the principles section (everything above the `---` separator before this section)
2. `.cursor/rules/karpathy-guidelines.mdc` — the rule body
3. `skills/karpathy-guidelines/SKILL.md` — the skill body

These files must always contain identical principle text. The `CURSOR.md` file documents this requirement for human contributors.

### Format Conventions

**`skills/karpathy-guidelines/SKILL.md`** — requires YAML frontmatter:
```yaml
---
name: karpathy-guidelines
description: <one-line description for the skill picker>
license: MIT
---
```

**`.cursor/rules/karpathy-guidelines.mdc`** — requires MDC frontmatter:
```yaml
---
description: <one-line description>
alwaysApply: true
---
```

**`.claude-plugin/plugin.json`** — declares the plugin and points to the skills directory:
```json
{
  "name": "andrej-karpathy-skills",
  "skills": ["./skills/karpathy-guidelines"]
}
```

**`.claude-plugin/marketplace.json`** — marketplace listing metadata (category, keywords, author, version).

### No Build System

This repo has no build steps, no test suite, and no CI. All content is plain Markdown. The only "workflow" is keeping the three principle files in sync.

### Making Changes

| Change type | Files to touch |
|-------------|---------------|
| Principle text (the four rules) | `CLAUDE.md` + `.cursor/rules/karpathy-guidelines.mdc` + `skills/karpathy-guidelines/SKILL.md` |
| Code examples | `EXAMPLES.md` only |
| Install instructions | `README.md` and/or `CURSOR.md` only |
| Plugin/marketplace metadata | `.claude-plugin/plugin.json` and/or `.claude-plugin/marketplace.json` |
| Chinese translation | `README.zh.md` to mirror `README.md` |

### Scope

This is a documentation-only repository. Do not add:
- Test runners or CI pipelines (there is nothing executable to test)
- Source code files (all content is Markdown)
- Version management scripts (versions are bumped manually in the JSON metadata files)
