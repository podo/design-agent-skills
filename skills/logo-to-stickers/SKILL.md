---
name: logo-to-stickers
description: |
  Turn a logo or brand mark into a consistent set of die-cut paper stickers with transparent backgrounds.
triggers:
  - "logo to stickers"
  - "brand sticker set"
  - "die-cut sticker"
das:
  type: skill
  category: design-systems
  upstream: "https://github.com/huyanxius/logo-to-stickers"
  version: latest
---

# logo-to-stickers

> Catalogue stub — full skill: [huyanxius/logo-to-stickers](https://github.com/huyanxius/logo-to-stickers)

<!-- das:install:start — generated from stub.yaml by `npm run generate`; edit stub.yaml, not this block -->
## Decision tree

1. **Is the full skill already installed?**
   - Global: `f=~/.agents/skills/logo-to-stickers/SKILL.md; [ -f "$f" ] && ! grep -q "^das:" "$f" && echo "installed" || echo "pointer"`
   - Project: `f=.agents/skills/logo-to-stickers/SKILL.md; [ -f "$f" ] && ! grep -q "^das:" "$f" && echo "installed" || echo "pointer"`
   - `installed` → the skill is installed as `logo-to-stickers`, invoke it and proceed
   - `pointer` → go to step 2

2. **Detect scope, then install:**

   ```bash
   [ -e ~/.agents/skills/logo-to-stickers ] && echo "global" || echo "project"
   ```

   **Global:**
   ```bash
   npx skills add huyanxius/logo-to-stickers --skill logo-to-stickers -g -y
   ```

   **Project:**
   ```bash
   npx skills add huyanxius/logo-to-stickers --skill logo-to-stickers -y
   ```
   > **Claude Code:** send a command as a chat message starting with `!` to run it without leaving the conversation.

**Heads-up**

- **Requires:** An image-generation host that accepts reference images and returns real transparency (Codex built-in image generation, or another agent's configured generator)
- **License:** MIT
<!-- das:install:end -->

## Invoke after install

- Skill name: `logo-to-stickers`
- Trigger phrases: "logo to stickers"

## What it does

Turns a logo or brand mark into a consistent set of die-cut paper stickers: a small character cast built from the logo's real shapes and palette, one readable scene per sticker, matte paper grain, and a thin white cut border with true transparency. Covers inspecting the brand assets, writing the prompt per scene, generating one identity anchor, and keeping the character stable across the set.

Needs an image-generation host that accepts reference images and returns real alpha; the skill supplies the method and prompts, not a model or API key.

## When NOT to use

- Designing or redesigning the logo itself → `logo-designer-skill`
- Brand boards, identity decks, or illustration that is not a sticker set → `brandkit`
