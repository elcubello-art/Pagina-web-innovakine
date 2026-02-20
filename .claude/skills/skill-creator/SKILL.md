---
name: skill-creator
description: Use this skill when the user wants to create a new Claude Code skill or agent skill package. Trigger when the user asks to build a skill, create a reusable instruction set for Claude, or package capabilities for distribution.
---

# Skill Creator

Build modular packages that extend Claude's capabilities through specialized knowledge, workflows, and tool integrations.

## Core Principles

- **Conciseness matters most** — the context window is a public good
- Only include information Claude doesn't already have
- Challenge every element's necessity before including it
- Match freedom level to task requirements

## Skill Structure

Every skill requires a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: my-skill-name
description: Clear description of what this skill does and when to use it
---

# Skill Name

Instructions for Claude...
```

### Optional Resources

| Directory | Purpose |
|-----------|---------|
| `scripts/` | Executable code for reliability or repeated use |
| `references/` | Documentation loaded as needed |
| `assets/` | Templates and files for output |

## Progressive Disclosure (3 loading levels)

1. **Metadata** (name/description) — always available, determines when skill triggers
2. **SKILL.md body** — loads when triggered
3. **Bundled resources** — loaded as needed by Claude

## Creation Process

1. Understand with concrete examples
2. Plan reusable contents
3. Initialize using `init_skill.py`
4. Edit SKILL.md and resources
5. Package using `package_skill.py`
6. Iterate based on real usage

## Description Writing Tips

The description determines when skills trigger — make it precise:
- State what the skill does
- Include specific contexts that should trigger it
- Include what should NOT trigger it (if relevant)
