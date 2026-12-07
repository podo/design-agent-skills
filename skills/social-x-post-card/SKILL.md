---
name: social-x-post-card
description: |
  Render a realistic X (Twitter) post card — avatar, name, handle, post copy and
  engagement metrics — as a shareable image or a video overlay. A single template
  from the open-design catalogue, installable without the OpenDesign daemon.
triggers:
  - "X post card"
  - "social post card"
  - "tweet card"
das:
  category: visual-components
  upstream: "https://github.com/nexu-io/open-design"
  upstream_path: "skills/social-x-post-card/SKILL.md"
  version: latest
  install: true
---

# social-x-post-card

> Catalogue stub — full skill: [nexu-io/open-design](https://github.com/nexu-io/open-design/blob/main/skills/social-x-post-card/SKILL.md)

<!-- das:install:start — generated from stub.yaml by `npm run generate`; edit stub.yaml, not this block -->
## Decision tree

1. **Is the full skill already installed?**
   - Global: `f=~/.agents/skills/social-x-post-card/SKILL.md; [ -f "$f" ] && ! grep -q "^das:" "$f" && echo "installed" || echo "pointer"`
   - Project: `f=.agents/skills/social-x-post-card/SKILL.md; [ -f "$f" ] && ! grep -q "^das:" "$f" && echo "installed" || echo "pointer"`
   - `installed` → the skill is installed as `social-x-post-card`, invoke it and proceed
   - `pointer` → go to step 2

2. **Detect scope, then install:**

   ```bash
   [ -e ~/.agents/skills/social-x-post-card ] && echo "global" || echo "project"
   ```

   **Global:**
   ```bash
   npx skills add https://raw.githubusercontent.com/nexu-io/open-design/de4359c6ee6b4f36f9585b7d6c146e26ccb7f2bf/skills/social-x-post-card/SKILL.md -g -y
   ```

   **Project:**
   ```bash
   npx skills add https://raw.githubusercontent.com/nexu-io/open-design/de4359c6ee6b4f36f9585b7d6c146e26ccb7f2bf/skills/social-x-post-card/SKILL.md -y
   ```
   > **Claude Code:** send a command as a chat message starting with `!` to run it without leaving the conversation.

**Heads-up**

- **Requires:** the template's example assets and preview harness from nexu-io/open-design; the single SKILL.md ships neither the sample card nor a renderer
- **License:** Apache-2.0
<!-- das:install:end -->

## Invoke after install

- Skill name: `social-x-post-card`
- Trigger phrases: "X post card", "social post card", "tweet card"

## What it does

Renders an X post card with the usual chrome — avatar, display name, verified badge, handle, timestamp, post copy and reply/repost/like/view counts — at 1280×720 or 1080×1080. Use it for a marketing still or as an overlay inside a video edit.

The template fixes the card anatomy and leaves the copy and metrics to you, so the output matches a real post instead of a paraphrased brief. It is the single-template route from the open-design catalogue: no daemon, no desktop app, just the skill file.

## When NOT to use

- You want the whole OpenDesign template library, previews and exports — start with `open-design`
- You need a platform-agnostic social graphic without X chrome — write the brief with `design-brief`
- The card has to be editable vector artwork in your own design tool
