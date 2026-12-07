---
name: poster-hero
description: |
  Compose a vertical poster or Moments-style share image with strong visual impact,
  sized 1080×1920. A single template from the open-design catalogue, installable
  without the OpenDesign daemon.
triggers:
  - "poster hero"
  - "vertical poster"
  - "moments share image"
das:
  category: visual-components
  upstream: "https://github.com/nexu-io/open-design"
  upstream_path: "skills/poster-hero/SKILL.md"
  version: latest
  install: true
---

# poster-hero

> Catalogue stub — full skill: [nexu-io/open-design](https://github.com/nexu-io/open-design/blob/main/skills/poster-hero/SKILL.md)

<!-- das:install:start — generated from stub.yaml by `npm run generate`; edit stub.yaml, not this block -->
## Decision tree

1. **Is the full skill already installed?**
   - Global: `f=~/.agents/skills/poster-hero/SKILL.md; [ -f "$f" ] && ! grep -q "^das:" "$f" && echo "installed" || echo "pointer"`
   - Project: `f=.agents/skills/poster-hero/SKILL.md; [ -f "$f" ] && ! grep -q "^das:" "$f" && echo "installed" || echo "pointer"`
   - `installed` → the skill is installed as `poster-hero`, invoke it and proceed
   - `pointer` → go to step 2

2. **Detect scope, then install:**

   ```bash
   [ -e ~/.agents/skills/poster-hero ] && echo "global" || echo "project"
   ```

   **Global:**
   ```bash
   npx skills add https://raw.githubusercontent.com/nexu-io/open-design/de4359c6ee6b4f36f9585b7d6c146e26ccb7f2bf/skills/poster-hero/SKILL.md -g -y
   ```

   **Project:**
   ```bash
   npx skills add https://raw.githubusercontent.com/nexu-io/open-design/de4359c6ee6b4f36f9585b7d6c146e26ccb7f2bf/skills/poster-hero/SKILL.md -y
   ```
   > **Claude Code:** send a command as a chat message starting with `!` to run it without leaving the conversation.

**Heads-up**

- **Requires:** the template's example assets and preview harness from nexu-io/open-design; the single SKILL.md ships neither the sample poster nor a renderer
- **License:** Apache-2.0
<!-- das:install:end -->

## Invoke after install

- Skill name: `poster-hero`
- Trigger phrases: "poster hero", "vertical poster", "moments share image"

## What it does

Builds a vertical 1080×1920 poster or Moments-style share image: one dominant subject, a short headline and a call to action, laid out for a phone screen rather than a desktop hero. Use it for launch announcements, event promos or social shares.

The template supplies the composition and aspect ratio; you supply the subject, headline and brand cues. It is the single-template route from the open-design catalogue, so it runs without the daemon or desktop app.

## When NOT to use

- You want the whole OpenDesign template library, previews and exports — start with `open-design`
- You need a horizontal deck, email or web hero instead — use `design-brief` to specify the layout first
- The poster must be print-ready CMYK artwork with bleed
