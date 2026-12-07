---
name: ai-component-metadata
description: |
  Generate AI-ready metadata for design-system components so agents know when and how to use them.
triggers:
  - "AI component metadata"
  - "AI-ready components"
  - "design system metadata for AI"
das:
  type: skill
  category: design-systems
  upstream: "https://github.com/thedesignproject/agent-skills"
  version: latest
---

# ai-component-metadata

> Catalogue stub — full skill: [thedesignproject/agent-skills](https://github.com/thedesignproject/agent-skills)

<!-- das:install:start — generated from stub.yaml by `npm run generate`; edit stub.yaml, not this block -->
## Decision tree

1. **Is the full skill already installed?**
   - Global: `f=~/.agents/skills/ai-component-metadata/SKILL.md; [ -f "$f" ] && ! grep -q "^das:" "$f" && echo "installed" || echo "pointer"`
   - Project: `f=.agents/skills/ai-component-metadata/SKILL.md; [ -f "$f" ] && ! grep -q "^das:" "$f" && echo "installed" || echo "pointer"`
   - `installed` → the skill is installed as `ai-component-metadata`, invoke it and proceed
   - `pointer` → go to step 2

2. **Detect scope, then install:**

   ```bash
   [ -e ~/.agents/skills/ai-component-metadata ] && echo "global" || echo "project"
   ```

   **Global:**
   ```bash
   npx skills add thedesignproject/agent-skills --skill ai-component-metadata -g -y
   ```

   **Project:**
   ```bash
   npx skills add thedesignproject/agent-skills --skill ai-component-metadata -y
   ```
   > **Claude Code:** send a command as a chat message starting with `!` to run it without leaving the conversation.

**Heads-up**

- **Requires:** Python 3 for scripts/generate_metadata.py (optional; the manual schema workflow needs none); Component source files to analyse (React/TypeScript or similar)
- **License:** MIT
<!-- das:install:end -->

## Invoke after install

- Skill name: `ai-component-metadata`
- Trigger phrases: "AI component metadata"

## What it does

Writes structured, AI-consumable metadata for each component of a design system: category and type, props and required props, variants and states, when-to-use cases, composition patterns, and anti-patterns with alternatives. Ships a schema template and a Python script that drafts metadata from a component file for review.

Use it when an agent must pick the right component instead of guessing: the metadata is what tells it what exists and when each piece applies.

## When NOT to use

- Whole-library scaffolding and audits (tokens, relationships, governance) → `agentic-design-systems`, a separate skill from the same upstream
- Token formats, themes, and build pipelines → `design-tokens-skill`
