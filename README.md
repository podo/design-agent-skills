# design-agent-skills

A curated catalogue of design skills for Claude Code, Cursor, Codex, OpenCode, and 30+ other AI coding agents.
168 skills covering UI craft, motion, Figma workflows, accessibility, data viz, presentations, PM tools, content design, and user research.
Skills install on demand — the catalogue is a lightweight index, not a bulk download.

## Install

```bash
npx skills add podo/design-agent-skills -g     # user scope — all projects
npx skills add podo/design-agent-skills        # project scope — this project only
```

Or use the interactive CLI — arrow-key navigation, no flags needed:

```bash
npx design-agent-skills
```

```
◇  Where should skills install?
│  ● User scope    ~/.agents/skills/   all projects
│  ○ Project scope .agents/skills/     this project
└

◆  User scope
│
◇  Which profile?
│  ● Picks        20 skills  ★ best in class
│  ○ Essentials   69 skills    full coverage
│  ○ All         109 skills    everything
│  ○ Category →  pick a domain
└

◆  Picks — 21 skills
│
◆  Installing 21 skills…
│  ✓ taste-skill
│  ✓ ui-craft
│  ✓ gsap-skills
│  …
│
◆  Done — 21 skills in 4.2s
```

Auto-detects all installed agents (Claude Code, Cursor, Codex, OpenCode, Droid, and [30+ more](https://github.com/vercel-labs/skills#supported-agents)). Installs skill pointers with symlinks from every agent directory to a single canonical store — one file, all agents.

### Pick your install

| Profile | Flag | Skills | Best for |
|---------|------|--------|----------|
| **Picks** ★ | `--picks` | 20 | One best-in-class per category. Start here. |
| **Essentials** | `--essentials` | ~69 | Full coverage, no redundancy. |
| **All** | `--all` | 109 | Everything except experimental. Add `--include-experimental` for those too. |

```bash
npx design-agent-skills --picks -g          # 20 best-in-class skills, global
npx design-agent-skills --essentials -g     # ~69 skills covering all categories
npx design-agent-skills --all -g            # all 109 (default when no flag)
npx design-agent-skills --all --include-experimental -g   # plus the experimental tier
```

Filter by category (composable with any profile):

```bash
npx design-agent-skills --category motion
npx design-agent-skills --picks --category accessibility
npx design-agent-skills --essentials --category figma-code
```

Valid categories: `design-systems` · `creative-3d` · `interaction-polish` · `visual-components` · `accessibility-quality` · `design-review` · `figma-code` · `official-suites` · `diagrams` · `data-visualization` · `presentations` · `product-pm` · `content-design` · `email-design` · `tui-terminal` · `motion-animation` · `design-engineering` · `design-research`

## Commands

```bash
# Installation
npx skills add podo/design-agent-skills -g    # install globally
npx skills add podo/design-agent-skills       # install for this project

# Keeping skills current
npx skills update                             # update all skills
npx skills update <name>                      # update one skill

# Inspection
npx skills list                               # list installed skills
npx skills list -g                            # global skills only

# Removal
npx skills remove <skill>                     # remove a specific skill
npx skills remove --all                       # remove everything

# Catalogue-specific commands
npx design-agent-skills search <query>        # find skills by name or category
npx design-agent-skills add <skill> -g        # install one skill by name, globally
npx design-agent-skills --list                # show categories and skill counts
npx design-agent-skills doctor                # trigger collisions + symlink health
npx design-agent-skills --version             # print catalogue version
```

### How skills install on demand

The catalogue has two tiers:

**Tier 1 — Routing layer** (6 domain catalogues): permanently owned by this repo. `skills update` always pulls the latest routing logic from here, regardless of what else is installed.

**Tier 2 — Implementation pointers** (168 skills): lightweight entries that tell an agent what a skill does and how to fetch the full version. When an agent reads a pointer and needs the real skill, it runs:

```bash
# Global install:
npx skills add owner/repo --skill <upstream-name> -g -y

# Project install:
npx skills add owner/repo --skill <upstream-name> -y
```

The full skill lands at `~/.agents/skills/<upstream-name>/` (global) or `.agents/skills/<upstream-name>/` (project). When the upstream name equals the pointer's directory name the pointer is replaced in place; otherwise the skill installs next to it, and the pointer's "already installed?" check looks for the real skill. All 30+ agent symlinks pick up the change automatically. One install, all agents updated.

## How it works

Each skill is a `SKILL.md` file in `skills/<name>/`. The catalogue is structured in two permanent tiers:

| Tier | Type | Count | Owned by | Updates |
|------|------|-------|----------|---------|
| **Routing** | `router` | 6 | This repo — always | `skills update` always reaches these |
| **Implementation** | `skill` / `package` / `platform` | 154 | Upstream on first use | `skills update` reaches un-upgraded pointers |

### Pointer anatomy

```yaml
---
name: <skill-name>
description: |
  One-paragraph description for agent discovery.
triggers:
  - "phrase that activates this skill"
das:
  type: <type>                # router | skill | package | platform
  category: <category>        # design-systems, motion, accessibility, …
  upstream: <github-url>      # skill/package/platform only
  upstream_path: <path>       # skill type only
  version: latest
---
```

### Pointer types

| Type | Role | Upgrade path | Example |
|------|------|-------------|---------|
| `router` | Domain navigator — routes to the right skill | Never upgraded; always from this repo | design-catalogue |
| `skill` | Single `SKILL.md` from upstream | `skills add owner/repo --skill <upstream-name>` | taste-skill |
| `package` | Several skills from one upstream, or a custom install | `skills add owner/repo --skill a b c` (or a documented manual route) | ui-craft |
| `platform` | A platform or app the skills CLI cannot install | Manual steps (`install_mode: manual`) | nimbalyst-skills |

`--skill` takes the upstream `SKILL.md` frontmatter `name`, not the pointer's directory name. Every non-router `stub.yaml` therefore declares `installed_as` (exactly which upstream skills it installs) and an install route; the install section of each `SKILL.md` is **generated** from those fields (`npm run generate`), so the commands, the "already installed?" check and the heads-up (requirements, license, download size, name collisions) can never drift apart. `npm run verify:installs` really installs every stub in a scratch directory and fails if what lands differs from `installed_as`; it runs weekly and on every PR for the stubs it changes.

### Body sections

**Install** (generated) · **Invoke after install** · **What it does** · **When NOT to use**

## Adding a skill

1. `node scripts/add-skill.mjs` — writes `stub.yaml` (with `installed_as` and `install_default`) and a `SKILL.md` whose install section is generated
2. Check the real names: `npx skills add owner/repo --list`, fix `installed_as` / `install_default`, then `npm run generate`
3. Prove it installs: `node scripts/check-installs.mjs --real --only <name>`
4. Fill in "What it does" / "When NOT to use", add router rows, regenerate the README table (`node scripts/generate-readme-table.mjs --write`)
5. Open a PR — `npm test` enforces the schema, collisions, and that the pointer matches `stub.yaml`

## Trigger routing and known overlaps

Skills activate when an agent reads a trigger phrase from a user message.
The catalogue uses a two-level routing structure:

```
User asks → design-catalogue (top-level router)
                → domain catalogue (motion-catalogue, figma-catalogue, …)
                    → implementation skill (gsap-skills, figma-official-skills, …)
```

**Intentional broad triggers** — catalogue skills carry generic triggers by design so
they fire before a more specific skill does. For example, `design-catalogue` owns
`"excalidraw"`, `"wireframe"`, `"Three.js"`, and `"GSAP"` to route the user to the
right domain. The specific implementation skills (e.g. `gsap-skills`) own longer
triggers like `"GSAP skill"` and `"GSAP timeline"` for direct invocation.

**Known overlaps by domain:**

| Short trigger | On catalogue | Longer triggers also matched | On impl skill |
|---|---|---|---|
| `excalidraw` | design-catalogue | excalidraw diagram, excalidraw for agents, excalidraw sketch | excalidraw-diagram, excalidraw-agents365 |
| `wireframe` | design-catalogue | wireframe skills, wireframe-skill, JSON wireframe, interactive wireframe HTML | wireframer, wireframe-skill, claude-wireframe-skill |
| `Three.js` | design-catalogue | Three.js skill, Three.js ECS, IFC Three.js, TSL Three.js | cloudai-threejs, threejs-ecs-ts |
| `GSAP` | design-catalogue | GSAP skill, GSAP timeline, useGSAP | gsap-skills |
| `shader` | design-catalogue | shader skill, WebGL shader, GPU compute shaders | shader-dev |
| `Framer Motion` | design-catalogue | Framer Motion skill | framer-motion-skills |
| `Marp` | design-catalogue | Marp presentation | marp-slides |
| `Slidev` | design-catalogue | Slidev presentation | slidev-skill |
| `shadcn` | design-catalogue | shadcn/ui, shadcn component, stitch shadcn | shadcn-ui |
| `Expo` | design-catalogue | Expo SDK, Expo Router | expo-skills |
| `EAS` | expo-skills | EAS Build, EAS Submit | — |
| `Apple HIG` | design-catalogue | Apple HIG audit, Apple HIG rules, fix Apple HIG | apple-hig-skills |
| `generative art` | design-catalogue | generative art p5, generative art skill | algorithmic-art |
| `animate` | animate-skill | animate-css, animated GIF, animated prototype, animated slides | animate-css-skill |

These overlaps are harmless: when both a catalogue and an impl skill activate,
the impl skill handles the request directly while the catalogue is redundant noise.
Run `npx design-agent-skills doctor --substr` to see the full list at any time.

**Fixed impl→impl conflicts** (triggers that previously caused two unrelated skills to compete):

| Trigger | Was on | Conflicted with | Fix |
|---|---|---|---|
| `frontend design` | anthropics-skills | microsoft-skills `frontend design review` | renamed to `Anthropic frontend design` |
| `flow field` | algorithmic-art | p5js-hermes `flow field p5` | renamed to `flow field art` |

## Supply chain

Skills install from GitHub via `npx skills add`. Upstream repos don't publish versioned releases or stable SHAs, so pre-install pinning isn't possible.

**What we do instead:**

- **Tier classification** — `official` (35), `community` (80), `experimental` (59) — experimental excluded by default
- **Routing layer** — domain catalogues (Tier 1) are permanently owned here; your update path to them is always intact
- **`skills update`** — re-fetches each skill from its current source; run regularly to stay current

If you need stronger guarantees, clone an upstream repo at a specific commit and point `upstream` in `stub.yaml` to your fork.

## Skills

### Catalogue Routers

Domain routers — activate when the user asks for a skill by domain. Route to the right implementation skill.

| Skill | Routes to |
|-------|-----------|
| [design-catalogue](skills/design-catalogue/SKILL.md) | Top-level router across all domains |
| [motion-catalogue](skills/motion-catalogue/SKILL.md) | Motion, 3D, shaders, generative art |
| [figma-catalogue](skills/figma-catalogue/SKILL.md) | Figma, design-to-code, tokens, platform suites |
| [accessibility-catalogue](skills/accessibility-catalogue/SKILL.md) | Accessibility, WCAG, web performance |
| [design-engineering-catalogue](skills/design-engineering-catalogue/SKILL.md) | UI craft, visual design, brand, mobile |
| [content-catalogue](skills/content-catalogue/SKILL.md) | Slides, diagrams, data viz, PM, design review, copywriting, UX writing |

### Design Engineering

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [taste-skill](skills/taste-skill/SKILL.md) ★ | skill | design-systems | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| [brand-design-md](skills/brand-design-md/SKILL.md) | skill | design-systems | [SpaceZephyr/brand-design-md](https://github.com/SpaceZephyr/brand-design-md) |
| [design-system-governance](skills/design-system-governance/SKILL.md) | skill | design-systems | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) |
| [frontend-design](skills/frontend-design/SKILL.md) | skill | design-systems | [Ilm-Alan/frontend-design](https://github.com/Ilm-Alan/frontend-design) |
| [hallmark](skills/hallmark/SKILL.md) | skill | design-systems | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) |
| [impeccable](skills/impeccable/SKILL.md) | skill | design-systems | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| [localization-design](skills/localization-design/SKILL.md) | skill | design-systems | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) |
| [open-design](skills/open-design/SKILL.md) | platform | design-systems | [nexu-io/open-design](https://github.com/nexu-io/open-design) |
| [ui-craft](skills/ui-craft/SKILL.md) | package | design-systems | [educlopez/ui-craft](https://github.com/educlopez/ui-craft) |
| [agentic-design-systems](skills/agentic-design-systems/SKILL.md) | skill | design-systems | [thedesignproject/agent-skills](https://github.com/thedesignproject/agent-skills) |
| [ai-component-metadata](skills/ai-component-metadata/SKILL.md) | skill | design-systems | [thedesignproject/agent-skills](https://github.com/thedesignproject/agent-skills) |
| [ai-graphic-design-skill](skills/ai-graphic-design-skill/SKILL.md) | skill | design-systems | [designrique/ai-graphic-design-skill](https://github.com/designrique/ai-graphic-design-skill) |
| [design-for-ai](skills/design-for-ai/SKILL.md) | package | design-systems | [ryanthedev/design-for-ai](https://github.com/ryanthedev/design-for-ai) |
| [distinctive-frontend](skills/distinctive-frontend/SKILL.md) | skill | design-systems | [Zambudio/buenchollo-app](https://github.com/Zambudio/buenchollo-app) |
| [huashu-design](skills/huashu-design/SKILL.md) | skill | design-systems | [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) |
| [logo-designer-skill](skills/logo-designer-skill/SKILL.md) | skill | design-systems | [neonwatty/logo-designer-skill](https://github.com/neonwatty/logo-designer-skill) |
| [logo-to-stickers](skills/logo-to-stickers/SKILL.md) | skill | design-systems | [huyanxius/logo-to-stickers](https://github.com/huyanxius/logo-to-stickers) |
| [styleseed](skills/styleseed/SKILL.md) | package | design-systems | [bitjaru/styleseed](https://github.com/bitjaru/styleseed) |
| [superdesign-skill](skills/superdesign-skill/SKILL.md) | skill | design-systems | [superdesigndev/superdesign-skill](https://github.com/superdesigndev/superdesign-skill) |
| [wpds](skills/wpds/SKILL.md) | skill | design-systems | [WordPress/agent-skills](https://github.com/WordPress/agent-skills) |

### Motion & Animation

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [remotion](skills/remotion/SKILL.md) ★ | package | creative-3d | [remotion-dev/skills](https://github.com/remotion-dev/skills) |
| [generative-media-skills](skills/generative-media-skills/SKILL.md) | package | creative-3d | [SamurAIGPT/Generative-Media-Skills](https://github.com/SamurAIGPT/Generative-Media-Skills) |
| [p5js-hermes](skills/p5js-hermes/SKILL.md) | skill | creative-3d | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) |
| [algorithmic-art](skills/algorithmic-art/SKILL.md) | skill | creative-3d | [anthropics/skills](https://github.com/anthropics/skills) |
| [cloudai-threejs](skills/cloudai-threejs/SKILL.md) | package | creative-3d | [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) |
| [fal-ai-skills](skills/fal-ai-skills/SKILL.md) | package | creative-3d | [fal-ai-community/skills](https://github.com/fal-ai-community/skills) |
| [scroll-world](skills/scroll-world/SKILL.md) | skill | creative-3d | [oso95/scroll-world](https://github.com/oso95/scroll-world) |
| [shader-dev](skills/shader-dev/SKILL.md) | skill | creative-3d | [MiniMax-AI/skills](https://github.com/MiniMax-AI/skills) |
| [threejs-claude-skill-package](skills/threejs-claude-skill-package/SKILL.md) | package | creative-3d | [Impertio-Studio/Three.js-Claude-Skill-Package](https://github.com/Impertio-Studio/Three.js-Claude-Skill-Package) |
| [threejs-ecs-ts](skills/threejs-ecs-ts/SKILL.md) | package | creative-3d | [Nice-Wolf-Studio/claude-skills-threejs-ecs-ts](https://github.com/Nice-Wolf-Studio/claude-skills-threejs-ecs-ts) |
| [webgpu-claude-skill](skills/webgpu-claude-skill/SKILL.md) | skill | creative-3d | [dgreenheck/webgpu-claude-skill](https://github.com/dgreenheck/webgpu-claude-skill) |

### Interaction & Polish

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [interaction-design](skills/interaction-design/SKILL.md) ★ | skill | interaction-polish | [rastian/interaction-design-skills](https://github.com/rastian/interaction-design-skills) |
| [design-auditor](skills/design-auditor/SKILL.md) | skill | interaction-polish | [Ashutos1997/claude-design-auditor-skill](https://github.com/Ashutos1997/claude-design-auditor-skill) |
| [information-architecture-and-navigation](skills/information-architecture-and-navigation/SKILL.md) | skill | interaction-polish | [jpoindexter/design-and-ai-skills](https://github.com/jpoindexter/design-and-ai-skills) |
| [interfaces-that-feel](skills/interfaces-that-feel/SKILL.md) | skill | interaction-polish | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) |
| [make-interfaces-better](skills/make-interfaces-better/SKILL.md) | skill | interaction-polish | [jakubkrehel/make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better) |
| [neo-user-journey](skills/neo-user-journey/SKILL.md) | skill | interaction-polish | [Cornjebus/neo-user-journey](https://github.com/Cornjebus/neo-user-journey) |
| [search-ux](skills/search-ux/SKILL.md) | skill | interaction-polish | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) |
| [bencium-ux-designer](skills/bencium-ux-designer/SKILL.md) | skill | interaction-polish | [bencium/bencium-marketplace](https://github.com/bencium/bencium-marketplace) |
| [design-lab](skills/design-lab/SKILL.md) | skill | interaction-polish | [0xdesign/design-plugin](https://github.com/0xdesign/design-plugin) |
| [interface-design-dammyjay](skills/interface-design-dammyjay/SKILL.md) | package | interaction-polish | [Dammyjay93/interface-design](https://github.com/Dammyjay93/interface-design) |
| [simota-agent-skills](skills/simota-agent-skills/SKILL.md) | package | interaction-polish | [simota/agent-skills](https://github.com/simota/agent-skills) |

### Visual Components

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [apple-hig-skills](skills/apple-hig-skills/SKILL.md) ★ | package | visual-components | [raintree-technology/hig-doctor](https://github.com/raintree-technology/hig-doctor) |
| [color-expert](skills/color-expert/SKILL.md) ★ | skill | visual-components | [meodai/skill.color-expert](https://github.com/meodai/skill.color-expert) |
| [material-3-skill](skills/material-3-skill/SKILL.md) ★ | skill | visual-components | [hamen/material-3-skill](https://github.com/hamen/material-3-skill) |
| [shadcn-ui](skills/shadcn-ui/SKILL.md) ★ | package | visual-components | [shadcn-ui/ui](https://github.com/shadcn-ui/ui) |
| [building-components](skills/building-components/SKILL.md) | skill | visual-components | [vercel/components.build](https://github.com/vercel/components.build) |
| [google-fonts-skill](skills/google-fonts-skill/SKILL.md) | skill | visual-components | [sliday/google-fonts-skill](https://github.com/sliday/google-fonts-skill) |
| [liquid-glass-skill](skills/liquid-glass-skill/SKILL.md) | skill | visual-components | [haider-nawaz/liquid-glass-skill](https://github.com/haider-nawaz/liquid-glass-skill) |
| [magic-ui](skills/magic-ui/SKILL.md) | skill | visual-components | [magicuidesign/magicui](https://github.com/magicuidesign/magicui) |
| [mobile-app-design](skills/mobile-app-design/SKILL.md) | skill | visual-components | [awesome-skills/mobile-app-design](https://github.com/awesome-skills/mobile-app-design) |
| [platform-design-skills](skills/platform-design-skills/SKILL.md) | package | visual-components | [ehmo/platform-design-skills](https://github.com/ehmo/platform-design-skills) |
| [swiftui-claude-skills](skills/swiftui-claude-skills/SKILL.md) | package | visual-components | [199-biotechnologies/swiftui-claude-skills](https://github.com/199-biotechnologies/swiftui-claude-skills) |
| [swiftui-design-skill](skills/swiftui-design-skill/SKILL.md) | skill | visual-components | [wholiver/swiftui-design-skill](https://github.com/wholiver/swiftui-design-skill) |
| [ui-ux-pro-max](skills/ui-ux-pro-max/SKILL.md) | skill | visual-components | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| [awesome-design-skills](skills/awesome-design-skills/SKILL.md) | package | visual-components | [bergside/awesome-design-skills](https://github.com/bergside/awesome-design-skills) |
| [dimensional-drawing](skills/dimensional-drawing/SKILL.md) | package | visual-components | [enesozturk/dimensional-drawing](https://github.com/enesozturk/dimensional-drawing) |
| [mobile-app-ui-design](skills/mobile-app-ui-design/SKILL.md) | skill | visual-components | [ceorkm/mobile-app-ui-design](https://github.com/ceorkm/mobile-app-ui-design) |
| [poster-hero](skills/poster-hero/SKILL.md) | skill | visual-components | [nexu-io/open-design](https://github.com/nexu-io/open-design) |
| [sleek-design-mobile-apps](skills/sleek-design-mobile-apps/SKILL.md) | skill | visual-components | [sleekdotdesign/agent-skills](https://github.com/sleekdotdesign/agent-skills) |
| [social-x-post-card](skills/social-x-post-card/SKILL.md) | skill | visual-components | [nexu-io/open-design](https://github.com/nexu-io/open-design) |
| [swiftui-patterns](skills/swiftui-patterns/SKILL.md) | skill | visual-components | [Dimillian/Skills](https://github.com/Dimillian/Skills) |

### Accessibility & Quality

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [fixing-accessibility](skills/fixing-accessibility/SKILL.md) ★ | package | accessibility-quality | [ibelick/skills](https://github.com/ibelick/skills) |
| [accessibility-agents](skills/accessibility-agents/SKILL.md) | package | accessibility-quality | [Community-Access/accessibility-agents](https://github.com/Community-Access/accessibility-agents) |
| [addyosmani-quality](skills/addyosmani-quality/SKILL.md) | package | accessibility-quality | [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) |
| [baseline-ui](skills/baseline-ui/SKILL.md) | skill | accessibility-quality | [ibelick/skills](https://github.com/ibelick/skills) |
| [cloudflare-web-perf](skills/cloudflare-web-perf/SKILL.md) | skill | accessibility-quality | [cloudflare/skills](https://github.com/cloudflare/skills) |
| [dark-pattern-audit](skills/dark-pattern-audit/SKILL.md) | skill | accessibility-quality | [SidKH/skills](https://github.com/SidKH/skills) |
| [react-doctor](skills/react-doctor/SKILL.md) | skill | accessibility-quality | [millionco/react-doctor](https://github.com/millionco/react-doctor) |
| [mastepanoski-skills](skills/mastepanoski-skills/SKILL.md) | package | accessibility-quality | [mastepanoski/claude-skills](https://github.com/mastepanoski/claude-skills) |
| [wcag-ai-skill](skills/wcag-ai-skill/SKILL.md) | skill | accessibility-quality | [Raze-Systems/wcag-ai-skill](https://github.com/Raze-Systems/wcag-ai-skill) |
| [wcag-audit-patterns](skills/wcag-audit-patterns/SKILL.md) | skill | accessibility-quality | [wshobson/agents](https://github.com/wshobson/agents) |

### Design Review

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [plan-design-review](skills/plan-design-review/SKILL.md) ★ | package | design-review | [garrytan/gstack](https://github.com/garrytan/gstack) |
| [creative-director](skills/creative-director/SKILL.md) | skill | design-review | [smixs/creative-director-skill](https://github.com/smixs/creative-director-skill) |
| [design-debt-audit](skills/design-debt-audit/SKILL.md) | skill | design-review | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) |
| [design-impact-reporting](skills/design-impact-reporting/SKILL.md) | skill | design-review | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) |
| [design-negotiation](skills/design-negotiation/SKILL.md) | skill | design-review | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) |
| [design-review-garrytan](skills/design-review-garrytan/SKILL.md) | package | design-review | [garrytan/gstack](https://github.com/garrytan/gstack) |
| [designer-skills](skills/designer-skills/SKILL.md) | package | design-review | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) |
| [service-blueprint](skills/service-blueprint/SKILL.md) | package | design-review | [j-clegg/service-blueprint-skill](https://github.com/j-clegg/service-blueprint-skill) |
| [ux-designer-skill](skills/ux-designer-skill/SKILL.md) | skill | design-review | [szilu/ux-designer-skill](https://github.com/szilu/ux-designer-skill) |
| [design-brief](skills/design-brief/SKILL.md) | skill | design-review | [nexu-io/open-design](https://github.com/nexu-io/open-design) |
| [design-consultation](skills/design-consultation/SKILL.md) | package | design-review | [garrytan/gstack](https://github.com/garrytan/gstack) |
| [design-with-claude](skills/design-with-claude/SKILL.md) | package | design-review | [imsaif/design-with-claude](https://github.com/imsaif/design-with-claude) |
| [ux-ui-mastery](skills/ux-ui-mastery/SKILL.md) | package | design-review | [phazurlabs/sumi](https://github.com/phazurlabs/sumi) |
| [wondelai-skills](skills/wondelai-skills/SKILL.md) | package | design-review | [wondelai/skills](https://github.com/wondelai/skills) |

### Figma & Code

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [figma-official-skills](skills/figma-official-skills/SKILL.md) ★ | package | figma-code | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) |
| [claude2figma](skills/claude2figma/SKILL.md) | package | figma-code | [senlindesign/claude2figma](https://github.com/senlindesign/claude2figma) |
| [design-tokens-skill](skills/design-tokens-skill/SKILL.md) | skill | figma-code | [ilikescience/design-tokens-skill](https://github.com/ilikescience/design-tokens-skill) |
| [extract-design-system](skills/extract-design-system/SKILL.md) | skill | figma-code | [arvindrk/extract-design-system](https://github.com/arvindrk/extract-design-system) |
| [google-stitch-skills](skills/google-stitch-skills/SKILL.md) | package | figma-code | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) |
| [work-with-design-systems](skills/work-with-design-systems/SKILL.md) | skill | figma-code | [natdexterra/work-with-design-systems](https://github.com/natdexterra/work-with-design-systems) |
| [design-html](skills/design-html/SKILL.md) | package | figma-code | [garrytan/gstack](https://github.com/garrytan/gstack) |
| [extract-design-md](skills/extract-design-md/SKILL.md) | skill | figma-code | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) |
| [figma-skill](skills/figma-skill/SKILL.md) | skill | figma-code | [nafiurrahmanniloy/figma-skill](https://github.com/nafiurrahmanniloy/figma-skill) |
| [figma-variables-tokens-generator](skills/figma-variables-tokens-generator/SKILL.md) | package | figma-code | [Shanmus4/figma-variables-tokens-generator](https://github.com/Shanmus4/figma-variables-tokens-generator) |
| [taste-design-stitch](skills/taste-design-stitch/SKILL.md) | skill | figma-code | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) |

### Official Suites

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [anthropics-skills](skills/anthropics-skills/SKILL.md) ★ | package | official-suites | [anthropics/skills](https://github.com/anthropics/skills) |
| [expo-skills](skills/expo-skills/SKILL.md) | package | official-suites | [expo/skills](https://github.com/expo/skills) |
| [software-mansion-skills](skills/software-mansion-skills/SKILL.md) | package | official-suites | [software-mansion-labs/skills](https://github.com/software-mansion-labs/skills) |
| [vercel-skills](skills/vercel-skills/SKILL.md) | package | official-suites | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| [callstack-agent-skills](skills/callstack-agent-skills/SKILL.md) | package | official-suites | [callstackincubator/agent-skills](https://github.com/callstackincubator/agent-skills) |
| [composio-artifacts](skills/composio-artifacts/SKILL.md) | skill | official-suites | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) |
| [microsoft-skills](skills/microsoft-skills/SKILL.md) | package | official-suites | [microsoft/skills](https://github.com/microsoft/skills) |
| [openai-skills](skills/openai-skills/SKILL.md) | package | official-suites | [openai/skills](https://github.com/openai/skills) |

### Diagrams

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [excalidraw-diagram](skills/excalidraw-diagram/SKILL.md) ★ | skill | diagrams | [coleam00/excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill) |
| [anatomy](skills/anatomy/SKILL.md) | skill | diagrams | [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) |
| [softaworks-agent-toolkit](skills/softaworks-agent-toolkit/SKILL.md) | package | diagrams | [softaworks/agent-toolkit](https://github.com/softaworks/agent-toolkit) |
| [wireframe-skill](skills/wireframe-skill/SKILL.md) | skill | diagrams | [yhassy/wireframe-skill](https://github.com/yhassy/wireframe-skill) |
| [wireframer](skills/wireframer/SKILL.md) | skill | diagrams | [agilek/wireframer-skill](https://github.com/agilek/wireframer-skill) |
| [claude-wireframe-skill](skills/claude-wireframe-skill/SKILL.md) | skill | diagrams | [Magdoub/claude-wireframe-skill](https://github.com/Magdoub/claude-wireframe-skill) |
| [excalidraw-agents365](skills/excalidraw-agents365/SKILL.md) | skill | diagrams | [Agents365-ai/365-skills](https://github.com/Agents365-ai/365-skills) |
| [hand-drawn-diagrams](skills/hand-drawn-diagrams/SKILL.md) | skill | diagrams | [muthuishere/hand-drawn-diagrams](https://github.com/muthuishere/hand-drawn-diagrams) |
| [nimbalyst-skills](skills/nimbalyst-skills/SKILL.md) | platform | diagrams | [https://nimbalyst.com/skills](https://nimbalyst.com/skills) |

### Data Visualization

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [antvis-chart-skills](skills/antvis-chart-skills/SKILL.md) ★ | package | data-visualization | [antvis/chart-visualization-skills](https://github.com/antvis/chart-visualization-skills) |
| [claud3](skills/claud3/SKILL.md) | skill | data-visualization | [dtran320/claud3](https://github.com/dtran320/claud3) |
| [d3js-skill](skills/d3js-skill/SKILL.md) | skill | data-visualization | [chrisvoncsefalvay/claude-d3js-skill](https://github.com/chrisvoncsefalvay/claude-d3js-skill) |
| [markdown-viewer-skills](skills/markdown-viewer-skills/SKILL.md) | package | data-visualization | [markdown-viewer/skills](https://github.com/markdown-viewer/skills) |
| [data-analysis-skill](skills/data-analysis-skill/SKILL.md) | skill | data-visualization | [dongzhang84/data-analysis-skill](https://github.com/dongzhang84/data-analysis-skill) |
| [data-viz-agent](skills/data-viz-agent/SKILL.md) | skill | data-visualization | [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) |

### Presentations

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [slidev-skill](skills/slidev-skill/SKILL.md) ★ | skill | presentations | [slidevjs/slidev](https://github.com/slidevjs/slidev) |
| [kami](skills/kami/SKILL.md) | skill | presentations | [tw93/Kami](https://github.com/tw93/Kami) |
| [marp-slides](skills/marp-slides/SKILL.md) | skill | presentations | [robonuggets/marp-slides](https://github.com/robonuggets/marp-slides) |
| [revealjs-skill](skills/revealjs-skill/SKILL.md) | skill | presentations | [ryanbbrown/revealjs-skill](https://github.com/ryanbbrown/revealjs-skill) |
| [cc-slidev](skills/cc-slidev/SKILL.md) | package | presentations | [rhuss/cc-slidev](https://github.com/rhuss/cc-slidev) |
| [frontend-slides](skills/frontend-slides/SKILL.md) | skill | presentations | [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) |
| [guizang-ppt](skills/guizang-ppt/SKILL.md) | skill | presentations | [op7418/guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) |
| [html-ppt](skills/html-ppt/SKILL.md) | skill | presentations | [lewislulu/html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) |
| [humanize-ppt](skills/humanize-ppt/SKILL.md) | skill | presentations | [LearnPrompt/humanize-ppt](https://github.com/LearnPrompt/humanize-ppt) |
| [marp-slide-quality](skills/marp-slide-quality/SKILL.md) | skill | presentations | [nibzard/marp-slide-quality](https://github.com/nibzard/marp-slide-quality) |
| [nanobanan-ppt](skills/nanobanan-ppt/SKILL.md) | package | presentations | [op7418/NanoBanana-PPT-Skills](https://github.com/op7418/NanoBanana-PPT-Skills) |

### Product & PM

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [deanpeters-pm-skills](skills/deanpeters-pm-skills/SKILL.md) ★ | package | product-pm | [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) |
| [assimovt-productskills](skills/assimovt-productskills/SKILL.md) | package | product-pm | [assimovt/productskills](https://github.com/assimovt/productskills) |
| [design-sprint](skills/design-sprint/SKILL.md) | package | product-pm | [aoshimash/skills](https://github.com/aoshimash/skills) |
| [digidai-pm](skills/digidai-pm/SKILL.md) | skill | product-pm | [Digidai/product-manager-skills](https://github.com/Digidai/product-manager-skills) |
| [lenny-skills](skills/lenny-skills/SKILL.md) | package | product-pm | [RefoundAI/lenny-skills](https://github.com/RefoundAI/lenny-skills) |
| [phuryn-pm-skills](skills/phuryn-pm-skills/SKILL.md) | package | product-pm | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) |
| [pm-skills](skills/pm-skills/SKILL.md) | package | product-pm | [product-on-purpose/pm-skills](https://github.com/product-on-purpose/pm-skills) |
| [chadboyda-gtm](skills/chadboyda-gtm/SKILL.md) | package | product-pm | [chadboyda/agent-gtm-skills](https://github.com/chadboyda/agent-gtm-skills) |
| [claude-pm-skills](skills/claude-pm-skills/SKILL.md) | package | product-pm | [pratikshadake/claude-product-management-skills](https://github.com/pratikshadake/claude-product-management-skills) |
| [coreyhaines-marketing](skills/coreyhaines-marketing/SKILL.md) | package | product-pm | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) |

### Content Design

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [ux-writing-skill](skills/ux-writing-skill/SKILL.md) ★ | skill | content-design | [content-designer/ux-writing-skill](https://github.com/content-designer/ux-writing-skill) |
| [content-strategy](skills/content-strategy/SKILL.md) | skill | content-design | [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) |
| [copywriting-skill](skills/copywriting-skill/SKILL.md) | skill | content-design | [judicael-s/Copywriting-skill](https://github.com/judicael-s/Copywriting-skill) |
| [humanize-text](skills/humanize-text/SKILL.md) | skill | content-design | [gregorymm/humanize-text](https://github.com/gregorymm/humanize-text) |
| [product-position](skills/product-position/SKILL.md) | skill | content-design | [firatcand/founder-skills](https://github.com/firatcand/founder-skills) |

### Email Design

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [email-html-mjml](skills/email-html-mjml/SKILL.md) ★ | skill | email-design | [framix-team/skill-email-html-mjml](https://github.com/framix-team/skill-email-html-mjml) |

### TUI & Terminal

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [textual-tui-skill](skills/textual-tui-skill/SKILL.md) ★ | skill | tui-terminal | [aperepel/textual-tui-skill](https://github.com/aperepel/textual-tui-skill) |
| [tui-design-skill](skills/tui-design-skill/SKILL.md) | skill | tui-terminal | [gfargo/tui-design-skill](https://github.com/gfargo/tui-design-skill) |
| [ink-google](skills/ink-google/SKILL.md) | skill | tui-terminal | [vercel-labs/json-render](https://github.com/vercel-labs/json-render) |

### Motion (Extended)

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [gsap-skills](skills/gsap-skills/SKILL.md) ★ | package | motion-animation | [greensock/gsap-skills](https://github.com/greensock/gsap-skills) |
| [claudedesignskills](skills/claudedesignskills/SKILL.md) | package | motion-animation | [freshtechbro/claudedesignskills](https://github.com/freshtechbro/claudedesignskills) |
| [design-motion-principles](skills/design-motion-principles/SKILL.md) | skill | motion-animation | [kylezantos/design-motion-principles](https://github.com/kylezantos/design-motion-principles) |
| [hyperframes](skills/hyperframes/SKILL.md) | package | motion-animation | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) |
| [motion](skills/motion/SKILL.md) | skill | motion-animation | [motiondivision/ai-kit](https://github.com/motiondivision/ai-kit) |
| [motion-design-skill](skills/motion-design-skill/SKILL.md) | package | motion-animation | [lottiefiles/motion-design-skill](https://github.com/lottiefiles/motion-design-skill) |
| [animate-css-skill](skills/animate-css-skill/SKILL.md) | skill | motion-animation | [msrbuilds/animate-css-skill](https://github.com/msrbuilds/animate-css-skill) |
| [animate-skill](skills/animate-skill/SKILL.md) | skill | motion-animation | [delphi-ai/animate-skill](https://github.com/delphi-ai/animate-skill) |
| [css-animation-skill](skills/css-animation-skill/SKILL.md) | skill | motion-animation | [neonwatty/css-animation-skill](https://github.com/neonwatty/css-animation-skill) |
| [fixing-motion-performance](skills/fixing-motion-performance/SKILL.md) | skill | motion-animation | [ibelick/skills](https://github.com/ibelick/skills) |
| [framer-motion-skills](skills/framer-motion-skills/SKILL.md) | package | motion-animation | [C-Jeril/framer-motion-skills](https://github.com/C-Jeril/framer-motion-skills) |
| [huashu-art-motion](skills/huashu-art-motion/SKILL.md) | skill | motion-animation | [alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) |
| [oil-motion](skills/oil-motion/SKILL.md) | skill | motion-animation | [oil-oil/oil-motion](https://github.com/oil-oil/oil-motion) |
| [wiggle-claude-skill](skills/wiggle-claude-skill/SKILL.md) | skill | motion-animation | [talknerdytome-labs/wiggle-claude-skill](https://github.com/talknerdytome-labs/wiggle-claude-skill) |

### Design Engineering (Extended)

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [emilkowalski-skill](skills/emilkowalski-skill/SKILL.md) ★ | package | design-engineering | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| [format-storybook](skills/format-storybook/SKILL.md) | skill | design-engineering | [mikemai2awesome/agent-skills](https://github.com/mikemai2awesome/agent-skills) |

### Design Research

| Skill | Type | Category | Upstream |
|-------|------|----------|----------|
| [user-research-cookiy](skills/user-research-cookiy/SKILL.md) ★ | skill | design-research | [cookiy-ai/user-research-skill](https://github.com/cookiy-ai/user-research-skill) |
| [software-ux-research](skills/software-ux-research/SKILL.md) | package | design-research | [gabrielmoreira/agent-skills-mirror](https://github.com/gabrielmoreira/agent-skills-mirror) |
