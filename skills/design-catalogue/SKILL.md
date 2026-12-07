---
name: design-catalogue
description: |
  Catalogue navigator for design-agent-skills. Lists available design skill stubs,
  matches user intent to the right stub, and routes to install and invoke.
  Use when the user wants to browse or find the right design skill.
triggers:
  - "what design skills"
  - "find a design skill"
  - "browse design skills"
  - "which skill for design"
  - "design skill for"
  - "show me design skills"
  - "what skills do you have"
das:
  category: meta
  type: navigator
  catalogue: true
---

# design-catalogue

Meta-skill for this catalogue. Activate when the user wants to browse, discover, or find
the right design skill — not when they've already named one.

## When to use

Activate when the user:
- Asks what design skills exist ("what skills do you have?", "show me design skills")
- Describes a problem but names no skill ("I want premium UI", "make it not look generic")
- Asks which skill fits a task ("what should I use for animations?", "which for good taste?")

Do **not** activate if the user already named a specific skill — route directly to that stub.

## How to respond

1. Present the relevant section of the catalogue index below
2. Recommend the best match with a one-line reason
3. Show the stub's install command for the match
4. Ask if they want to install and invoke it

> For `type:package` and `type:platform` stubs: show the `npx skills add` or per-agent
> install command from the stub. These must not be curl'd directly.

## Domain fast-path

When the user's intent is clearly within one domain, route directly to that domain catalogue
instead of scrolling the full index below:

| Domain | Route to | When |
|--------|----------|------|
| Motion, 3D, shaders, generative art | `motion-catalogue` | GSAP, Framer Motion, Three.js, Lottie, p5.js, shaders, video |
| Figma, design-to-code, tokens, platform suites | `figma-catalogue` | Figma skills, Stitch, design tokens, Anthropic/Vercel/Expo suites |
| Accessibility, WCAG, web performance | `accessibility-catalogue` | a11y audit, WCAG 2.2, Core Web Vitals, React quality |
| UI craft, visual design, brand, mobile | `design-engineering-catalogue` | Taste, color, typography, iOS/Android, brand identity |
| Slides, diagrams, data viz, PM, design review, copy | `content-catalogue` | Presentations, wireframes, charts, UX strategy, PM frameworks, UX writing, copywriting, user research |

## Catalogue index

### Design Engineering (opinionated UI taste)

| Skill | Best for |
|-------|----------|
| [`taste-skill`](../taste-skill/SKILL.md) | Premium, non-generic UI: researched art directions, real-browser inspector, look-and-fix loop |
| [`impeccable`](../impeccable/SKILL.md) | Design fluency: slash commands (polish, audit, critique…), anti-pattern detection, theming, typography, motion |
| [`hallmark`](../hallmark/SKILL.md) | Anti-AI-slop: design, audit, redesign, and extract design DNA from screenshots/URLs; structural variety |
| [`emilkowalski-skill`](../emilkowalski-skill/SKILL.md) | Animation decision framework, easing curves, interaction principles |
| [`make-interfaces-better`](../make-interfaces-better/SKILL.md) | Polish: micro-interactions, typography details, visual refinement |
| [`ui-craft`](../ui-craft/SKILL.md) | slash commands, anti-slop CLI, style variants — deepest design engineering skill |
| [`frontend-design`](../frontend-design/SKILL.md) | 8 aesthetic anchors (Swiss, Brutalist, Aurora Maximalism, Retro-Futuristic…) with locked CSS tokens per theme |
| [`distinctive-frontend`](../distinctive-frontend/SKILL.md) | Distinctive, non-generic interfaces: extreme typography, cohesive themes, staggered animation, layered backgrounds |
| [`huashu-design`](../huashu-design/SKILL.md) | Magazine-grade typography, CSS Grid, animated prototypes, MP4 export |
| [`brand-design-md`](../brand-design-md/SKILL.md) | Looks up DESIGN.md specs for well-known brands (Stripe, Linear, Apple…) from getdesign.md at runtime |
| [`ai-graphic-design-skill`](../ai-graphic-design-skill/SKILL.md) | Maps 15 AI tools to design scenarios + 2025-26 Creative Director roadmap |
| [`logo-designer-skill`](../logo-designer-skill/SKILL.md) | Brand interview → 3-5 SVG concepts → PNG export 16px–2048px |
| [`logo-to-stickers`](../logo-to-stickers/SKILL.md) | Logo or brand mark → consistent die-cut sticker set with transparent backgrounds |
| [`design-for-ai`](../design-for-ai/SKILL.md) | Four-stage workflow (research → plan → mock → build) with seeded design DNA and dual-blind review |
| [`styleseed`](../styleseed/SKILL.md) | Design method engine: setup, build, review, scoring, tokens, a11y, copy; brand skins + score-then-fix gate |
| [`awesome-design-skills`](../awesome-design-skills/SKILL.md) | 67-style aesthetic registry: glassmorphism, brutalism, bento, editorial, riso… |
| [`interaction-design`](../interaction-design/SKILL.md) | IxD principles, component states, micro-interactions, affordances, task flows — Norman + Tognazzini |
| [`format-storybook`](../format-storybook/SKILL.md) | Storybook story structure, template composition, controls, Chromatic, CSF patterns |
| [`localization-design`](../localization-design/SKILL.md) | RTL mirroring, per-language text expansion, non-Latin type, cultural color/icon traps |
| [`design-system-governance`](../design-system-governance/SKILL.md) | Ownership models, contribution lifecycle, semver contract, deprecation policy |
| [`agentic-design-systems`](../agentic-design-systems/SKILL.md) | Scaffold or audit a component library for AI agents: machine-readable props, variants, relationships, anti-patterns |
| [`ai-component-metadata`](../ai-component-metadata/SKILL.md) | Per-component metadata for agents: props, variants, states, use cases, anti-patterns |

### Motion & Animation

| Skill | Best for |
|-------|----------|
| [`design-motion-principles`](../design-motion-principles/SKILL.md) | UI motion design: build components with purposeful motion or audit for AI-slop patterns — Emil Kowalski, Jakub Krehel, Jhey Tompkins lenses |
| [`algorithmic-art`](../algorithmic-art/SKILL.md) | Generative art with p5.js, flow fields, particle systems |
| [`shader-dev`](../shader-dev/SKILL.md) | GLSL shaders: ray marching, fluid simulation, WebGL effects |
| [`p5js-hermes`](../p5js-hermes/SKILL.md) | p5.js creative coding: noise, particles, GLSL, audio-reactive |
| [`remotion`](../remotion/SKILL.md) | Programmatic video with React |
| [`motion-design-skill`](../motion-design-skill/SKILL.md) | Official LottieFiles: timing, easing, choreography, Disney 12 principles for UI |
| [`gsap-skills`](../gsap-skills/SKILL.md) | Official GSAP: core, timeline, ScrollTrigger, Flip, Draggable, SplitText |
| [`motion`](../motion/SKILL.md) | Official Motion team skill (Motion, ex Framer Motion, + CSS): best practices, docs/example search, CSS springs, performance audits, upgrades |
| [`framer-motion-skills`](../framer-motion-skills/SKILL.md) | Framer Motion: Next.js, variants, scroll, gestures, layout |
| [`animate-skill`](../animate-skill/SKILL.md) | Emil-inspired Next.js/React patterns: hover, toast, text reveal, modals |
| [`animate-css-skill`](../animate-css-skill/SKILL.md) | Animate.css v4 + scroll triggers + RTL + prefers-reduced-motion |
| [`css-animation-skill`](../css-animation-skill/SKILL.md) | Scrapes live app design language, interviews, produces standalone animation file |
| [`wiggle-claude-skill`](../wiggle-claude-skill/SKILL.md) | Animates SVG logos → Lottie JSON → GIF + MP4 |
| [`claudedesignskills`](../claudedesignskills/SKILL.md) | Motion/creative-coding bundle: Three.js, GSAP, R3F, Framer Motion, Babylon, A-Frame, PixiJS, Rive, Lottie, Spline |
| [`hyperframes`](../hyperframes/SKILL.md) | "Write HTML → render video": GSAP/CSS/Lottie/Three.js + TTS media (HeyGen) |
| [`huashu-art-motion`](../huashu-art-motion/SKILL.md) | Art-style and explainer video animation by code: storyboard → render → QA → deliver (Chinese docs) |
| [`oil-motion`](../oil-motion/SKILL.md) | Scroll/pointer-driven web animation from AI video or sprite sequences (Chinese docs) |

### Interaction & Polish

| Skill | Best for |
|-------|----------|
| [`taste-design-stitch`](../taste-design-stitch/SKILL.md) | Aesthetic judgment for Google Stitch output |
| [`design-lab`](../design-lab/SKILL.md) | Interactive design exploration, variant generation |
| [`interface-design-dammyjay`](../interface-design-dammyjay/SKILL.md) | Dashboards, admin panels, SaaS information-dense UI |
| [`bencium-ux-designer`](../bencium-ux-designer/SKILL.md) | Distinctive, production-grade frontend |
| [`neo-user-journey`](../neo-user-journey/SKILL.md) | UX journey mapping + Playwright testing + 50+ patterns + Nielsen scoring |
| [`simota-agent-skills`](../simota-agent-skills/SKILL.md) | Design suite: Vision, Muse, Frame (Figma bridge), Pixel, Echo, Prose, Ink (SVG icons) |
| [`design-auditor`](../design-auditor/SKILL.md) | 19-category audit: typography, dark mode, RTL, dark patterns; 0-100 score |
| [`search-ux`](../search-ux/SKILL.md) | Search input, autocomplete, ranking, faceted filters, zero-results, search analytics |
| [`interfaces-that-feel`](../interfaces-that-feel/SKILL.md) | Emotional design: felt-state → physical analogue → motion/copy/spacing changes |
| [`information-architecture-and-navigation`](../information-architecture-and-navigation/SKILL.md) | Polar-bear IA: organization/labeling/nav/search, taxonomy, wayfinding, findability |

### Visual, Components & Color

| Skill | Best for |
|-------|----------|
| [`color-expert`](../color-expert/SKILL.md) | OKLCH/OKLAB color science, palette generation, contrast |
| [`baseline-ui`](../baseline-ui/SKILL.md) | Animation durations, typography scale, Tailwind anti-patterns |
| [`shadcn-ui`](../shadcn-ui/SKILL.md) | shadcn/ui component workflow |
| [`magic-ui`](../magic-ui/SKILL.md) | Magic UI animated React components: marquee, globe, blur-fade, magic-card, shiny-button |
| [`building-components`](../building-components/SKILL.md) | Vercel: accessible, composable, themeable UI component authoring |
| [`dimensional-drawing`](../dimensional-drawing/SKILL.md) | Apple-style monochrome dimensional drawing / spec sheet of a component, plus an optional motion film |
| [`wpds`](../wpds/SKILL.md) | Official WordPress Design System: components, tokens, patterns (needs WPDS MCP) |
| [`ui-ux-pro-max`](../ui-ux-pro-max/SKILL.md) | 50+ styles, 97 palettes, 9 tech stacks |
| [`platform-design-skills`](../platform-design-skills/SKILL.md) | HIG, Material 3 and WCAG 2.2 rules, one skill per platform: iOS, iPadOS, macOS, watchOS, visionOS, tvOS, Android, web |
| [`apple-hig-skills`](../apple-hig-skills/SKILL.md) | Apple HIG: iOS, macOS, visionOS, watchOS, tvOS |
| [`swiftui-patterns`](../swiftui-patterns/SKILL.md) | SwiftUI view and component best practices |
| [`design-tokens-skill`](../design-tokens-skill/SKILL.md) | W3C DTCG token spec: OKLCH, references/aliasing, Terrazzo, Figma exports |
| [`google-fonts-skill`](../google-fonts-skill/SKILL.md) | Google Fonts search with mood tags, pairings, CSS custom properties, Tailwind config, type scales |
| [`mobile-app-design`](../mobile-app-design/SKILL.md) | iOS HIG + Android MD3 + RN best practices: touch targets, thumb zones, adaptive patterns, audit scripts |
| [`mobile-app-ui-design`](../mobile-app-ui-design/SKILL.md) | Professional mobile UI: intentional, smooth, alive interfaces |
| [`sleek-design-mobile-apps`](../sleek-design-mobile-apps/SKILL.md) | Sleek platform: design screens, projects, assets via natural language (account req.) |
| [`liquid-glass-skill`](../liquid-glass-skill/SKILL.md) | iOS 26 Liquid Glass: .glassEffect(), GlassEffectContainer, migration patterns |
| [`swiftui-claude-skills`](../swiftui-claude-skills/SKILL.md) | WWDC 2025 verified SwiftUI, iOS 26.4 RC, Xcode 26 |
| [`swiftui-design-skill`](../swiftui-design-skill/SKILL.md) | SwiftUI visual design craft — anti-AI-slop, typography, color, brand |
| [`material-3-skill`](../material-3-skill/SKILL.md) | Material Design 3 / Material You: dynamic color, tonal surfaces, 30+ components (Compose + Flutter) |

### Accessibility & Quality

| Skill | Best for |
|-------|----------|
| [`fixing-accessibility`](../fixing-accessibility/SKILL.md) | ARIA, keyboard nav, focus management, contrast fixes |
| [`fixing-motion-performance`](../fixing-motion-performance/SKILL.md) | Layout thrashing, compositor, scroll-linked animation |
| [`wcag-audit-patterns`](../wcag-audit-patterns/SKILL.md) | WCAG 2.2 audits with remediation |
| [`addyosmani-quality`](../addyosmani-quality/SKILL.md) | 6-skill suite: a11y, Lighthouse, CWV, perf, SEO, best practices |
| [`cloudflare-web-perf`](../cloudflare-web-perf/SKILL.md) | Core Web Vitals: LCP, INP, CLS fixes |
| [`react-doctor`](../react-doctor/SKILL.md) | React security, performance, correctness scoring |
| [`mastepanoski-skills`](../mastepanoski-skills/SKILL.md) | 6 audits: ux-rethink, Nielsen, WCAG POUR, Don Norman, cognitive walkthrough |
| [`wcag-ai-skill`](../wcag-ai-skill/SKILL.md) | WCAG 2.2 full workflow: design → frontend → QA → conformance docs |
| [`accessibility-agents`](../accessibility-agents/SKILL.md) | WCAG 2.2 AA package: router skills for web UI, site audits, Office/PDF/ePub, markdown, desktop and Python tooling, GitHub workflows |
| [`dark-pattern-audit`](../dark-pattern-audit/SKILL.md) | Static audit of codebase + copy for deceptive dark patterns — confidence-graded, source-located |

### Design Review & Creative Direction

| Skill | Best for |
|-------|----------|
| [`creative-director`](../creative-director/SKILL.md) | Concept generation (SIT, TRIZ, SCAMPER, lateral thinking) scored against Cannes/D&AD/HumanKind criteria |
| [`design-brief`](../design-brief/SKILL.md) | Structured design briefs from loose requirements |
| [`design-consultation`](../design-consultation/SKILL.md) | Complete design system from scratch |
| [`design-review-garrytan`](../design-review-garrytan/SKILL.md) | Visual audit + atomic fix commits |
| [`plan-design-review`](../plan-design-review/SKILL.md) | Designer review of a plan before implementation: 0–10 per design dimension, fills gaps, flags AI-slop (gstack) |
| [`design-html`](../design-html/SKILL.md) | Implement designs as production HTML/CSS |
| [`digidai-pm`](../digidai-pm/SKILL.md) | Senior PM: 30+ frameworks, SaaS metrics |
| [`ux-ui-mastery`](../ux-ui-mastery/SKILL.md) | Sumi (ex ux-ui-mastery): cognitive UX, NN/g heuristics, research, interaction/motion, a11y, i18n, agentic AI UX, design systems |
| [`designer-skills`](../designer-skills/SKILL.md) | Nine-plugin designer toolkit: research, systems, UX strategy, UI, interaction, testing, ops, critique (installs every skill) |
| [`design-with-claude`](../design-with-claude/SKILL.md) | Deterministic WCAG/token audit + design slash commands: dashboards, b2b SaaS, healthcare UX, onboarding |
| [`ux-designer-skill`](../ux-designer-skill/SKILL.md) | UX/UI review and critique grounded in Nielsen heuristics, Laws of UX and WCAG 2.2; references loaded on demand |
| [`wondelai-skills`](../wondelai-skills/SKILL.md) | Book-derived: Refactoring UI, Everyday Things, Microinteractions, Lean UX, Inspired, JTBD, Hook Model, Design Sprint |
| [`design-impact-reporting`](../design-impact-reporting/SKILL.md) | Design ROI: user→product→business metrics, scorecard / before-after / A-B / portfolio |
| [`design-debt-audit`](../design-debt-audit/SKILL.md) | Design-debt taxonomy + audit process + Severity×Frequency/Effort scoring + register |
| [`design-negotiation`](../design-negotiation/SKILL.md) | Advocacy scripts: timeline / scope / stakeholder override / headcount, evidence-based |
| [`service-blueprint`](../service-blueprint/SKILL.md) | Service blueprints (NN/g, GDS): five swim lanes, lines of visibility/interaction, JSON schema + render pipeline |

### Design Research

| Skill | Best for |
|-------|----------|
| [`user-research-cookiy`](../user-research-cookiy/SKILL.md) | End-to-end user research: study planning, discussion guides, transcript synthesis, reports; optional AI-moderated interviews on Cookiy |
| [`software-ux-research`](../software-ux-research/SKILL.md) | UX research methods, study design, synthesis and research ops: reference guides + templates |

### Figma & Design-to-Code

| Skill | Best for |
|-------|----------|
| [`figma-official-skills`](../figma-official-skills/SKILL.md) | Official Figma skills: design-to-code, generate, library, Code Connect, FigJam, Slides, motion |
| [`openai-skills`](../openai-skills/SKILL.md) | Official OpenAI skills: Figma, imagegen, screenshot |
| [`google-stitch-skills`](../google-stitch-skills/SKILL.md) | Google Stitch skills: design-md, prompt enhancement, React components, shadcn, loop |
| [`extract-design-md`](../extract-design-md/SKILL.md) | Extract Stitch output into DESIGN.md format |
| [`claude2figma`](../claude2figma/SKILL.md) | Enforces token compliance: colors/fonts/spacing bind to Figma variables |
| [`work-with-design-systems`](../work-with-design-systems/SKILL.md) | Inspect (WCAG audit) + Build (6-phase with variable bindings) dual-mode |
| [`figma-variables-tokens-generator`](../figma-variables-tokens-generator/SKILL.md) | Questionnaire → W3C token ZIP + Figma plugin for import |
| [`figma-skill`](../figma-skill/SKILL.md) | Figma files via figma-developer-mcp → assets, tokens, code for Tailwind/React/Vue/Svelte/RN/Flutter/CSS (needs Figma token) |
| [`extract-design-system`](../extract-design-system/SKILL.md) | Reverse-engineers tokens from any live website → tokens.json + tokens.css |

### Official Platform Suites

| Skill | Best for |
|-------|----------|
| [`anthropics-skills`](../anthropics-skills/SKILL.md) | Anthropic: frontend-design, artifacts, canvas, theme, brand, pptx |
| [`vercel-skills`](../vercel-skills/SKILL.md) | Vercel skills: web-design-guidelines, writing guidelines, React best practices, composition, view transitions |
| [`microsoft-skills`](../microsoft-skills/SKILL.md) | Microsoft: design review, dark-theme React |
| [`software-mansion-skills`](../software-mansion-skills/SKILL.md) | Official Software Mansion: RN animations, gestures, SVG, on-device AI |
| [`callstack-agent-skills`](../callstack-agent-skills/SKILL.md) | Official Callstack: RN best practices, profiling, Turbo Modules, upgrade |
| [`expo-skills`](../expo-skills/SKILL.md) | Official Expo: Expo SDK, EAS Build/Submit, Expo Router |

### Diagrams & Wireframing

| Skill | Best for |
|-------|----------|
| [`excalidraw-diagram`](../excalidraw-diagram/SKILL.md) | Excalidraw diagrams with a visual validation loop |
| [`anatomy`](../anatomy/SKILL.md) | Interactive isometric figures where a real machine *is* the explanation |
| [`hand-drawn-diagrams`](../hand-drawn-diagrams/SKILL.md) | Quick hand-drawn sketch diagrams |
| [`excalidraw-agents365`](../excalidraw-agents365/SKILL.md) | Excalidraw tuned for coding agent workflows |
| [`wireframer`](../wireframer/SKILL.md) | Low-fidelity wireframes, structure-first |
| [`softaworks-agent-toolkit`](../softaworks-agent-toolkit/SKILL.md) | Design-adjacent picks: mermaid, excalidraw, draw-io, C4, marp, schema designer, design-system starter |
| [`nimbalyst-skills`](../nimbalyst-skills/SKILL.md) | Nimbalyst app built-ins: Excalidraw with MCP tools, mockups, data models |
| [`wireframe-skill`](../wireframe-skill/SKILL.md) | NL → wireframe JSON + interactive HTML with drag/drop, undo/redo |
| [`claude-wireframe-skill`](../claude-wireframe-skill/SKILL.md) | 5 UX approaches as interactive prototypes — B&W first then color variants |

### Data Visualization & Charts

| Skill | Best for |
|-------|----------|
| [`antvis-chart-skills`](../antvis-chart-skills/SKILL.md) | AntV chart skills: chart images, G2, G6 graphs, X6 diagrams, infographics, GPT-Vis, T8 narrative text |
| [`markdown-viewer-skills`](../markdown-viewer-skills/SKILL.md) | Text-driven visuals in Markdown (docu.md): Vega-Lite/ECharts charts, UML, BPMN, ArchiMate, infographics |
| [`d3js-skill`](../d3js-skill/SKILL.md) | D3.js: data binding, scales, transitions, interactive charts |
| [`claud3`](../claud3/SKILL.md) | D3 v7 + Tufte principles: 80+ chart types, dark theme, annotations |
| [`data-viz-agent`](../data-viz-agent/SKILL.md) | Data-viz engineer agent: D3, Chart.js, Matplotlib, Plotly; perceptual encodings, colorblind-safe, accessible |
| [`data-analysis-skill`](../data-analysis-skill/SKILL.md) | Multi-expert parallel analysis → HTML reports + PowerPoint export |

### 3D, Creative & Media

| Skill | Best for |
|-------|----------|
| [`cloudai-threejs`](../cloudai-threejs/SKILL.md) | Three.js 3D scenes, animations, WebGL |
| [`fal-ai-skills`](../fal-ai-skills/SKILL.md) | fal.ai image/video and 3D model generation |
| [`composio-artifacts`](../composio-artifacts/SKILL.md) | Artifacts connected to GitHub/Slack/Linear via Composio |
| [`webgpu-claude-skill`](../webgpu-claude-skill/SKILL.md) | Three.js TSL, node materials, GPU compute, WGSL — r183+ |
| [`threejs-ecs-ts`](../threejs-ecs-ts/SKILL.md) | Three.js + Entity Component Systems + TypeScript |
| [`threejs-claude-skill-package`](../threejs-claude-skill-package/SKILL.md) | WebGL, WebGPU, R3F, physics, IFC/BIM architecture, one skill per topic |
| [`generative-media-skills`](../generative-media-skills/SKILL.md) | AI media via muapi.ai: cinematic video, Nano Banana images, Seedance, product ads, thumbnails (needs muapi account + CLI) |
| [`scroll-world`](../scroll-world/SKILL.md) | Scroll-scrubbed "fly through the world" landing page from AI-generated scenes (needs funded Higgsfield/Monid account) |
| [`open-design`](../open-design/SKILL.md) | Local-first Claude Design alternative: app + daemon running design skills and brand design systems on your own agent (an app, not a skill install) |
| [`social-x-post-card`](../social-x-post-card/SKILL.md) | Single-template X post card: realistic tweet chrome with engagement metrics, for video overlays or shareable images |
| [`poster-hero`](../poster-hero/SKILL.md) | Single-template vertical poster: 1080×1920 hero image with headline and CTA, for Moments-style shares |
| [`superdesign-skill`](../superdesign-skill/SKILL.md) | Hosted infinite-canvas design agent for UI, decks and graphics; branchable drafts (needs @superdesign/cli + account) |

### Presentations

| Skill | Best for |
|-------|----------|
| [`nanobanan-ppt`](../nanobanan-ppt/SKILL.md) | AI slide decks: document analysis → styled slide images + HTML player (needs a Gemini key) |
| [`guizang-ppt`](../guizang-ppt/SKILL.md) | Structured PowerPoint from outline (no API deps) |
| [`frontend-slides`](../frontend-slides/SKILL.md) | Animation-rich HTML presentations |
| [`html-ppt`](../html-ppt/SKILL.md) | HTML PPT Studio: themes, layouts, full-deck templates, presenter mode with speaker script |
| [`kami`](../kami/SKILL.md) | Paper-style typesetting: resumes, one-pagers, white papers, letters, decks (PDF/PNG/PPTX) |
| [`humanize-ppt`](../humanize-ppt/SKILL.md) | Outline director + post-render checkup for agent-made decks (planner only, no rendering) |
| [`revealjs-skill`](../revealjs-skill/SKILL.md) | Reveal.js: themes, Chart.js, speaker notes, PDF export |
| [`marp-slides`](../marp-slides/SKILL.md) | MARP + 22 example decks, SVG charts, dashboard components |
| [`slidev-skill`](../slidev-skill/SKILL.md) | Official Slidev: developer presentations in Markdown with Vue + animations |
| [`cc-slidev`](../cc-slidev/SKILL.md) | Slidev plugin with evidence-based design guardrails for tech talks |
| [`marp-slide-quality`](../marp-slide-quality/SKILL.md) | SlideGauge scoring: overflow, contrast, density checks before render |

### Product & PM

| Skill | Best for |
|-------|----------|
| [`deanpeters-pm-skills`](../deanpeters-pm-skills/SKILL.md) | journey maps, OST, story mapping, PRD |
| [`phuryn-pm-skills`](../phuryn-pm-skills/SKILL.md) | Nine PM plugins: discovery, strategy, execution, market research, analytics, GTM, growth, toolkit, AI shipping |
| [`coreyhaines-marketing`](../coreyhaines-marketing/SKILL.md) | CRO: onboarding, page, signup flow |
| [`pm-skills`](../pm-skills/SKILL.md) | Triple Diamond phase skills, foundation skills (personas, OKRs, lean canvas), Design Sprint and Foundation Sprint tools |
| [`claude-pm-skills`](../claude-pm-skills/SKILL.md) | Product thinking, discovery, prioritization, launch |
| [`design-sprint`](../design-sprint/SKILL.md) | Research codebase → design feature → decompose into parent + sub-issues (GitHub/Backlog; installs create-issue) |
| [`product-position`](../product-position/SKILL.md) | B2B SaaS positioning: messaging hierarchy, competitive framing, strategic narrative — Dunford + JTBD frameworks |
| [`lenny-skills`](../lenny-skills/SKILL.md) | Design-relevant skills from Lenny's archive: interviews, discovery, onboarding, PRDs, product taste, AI-native UX |
| [`assimovt-productskills`](../assimovt-productskills/SKILL.md) | Roadmaps, North Star metrics, A/B experiments, competitor analysis, strategy docs, Shape Up scoping |
| [`chadboyda-gtm`](../chadboyda-gtm/SKILL.md) | Go-to-market skills: positioning/ICP, pricing, sales motion, outbound, launches, retention, GTM metrics |

### Content Design & Copy

| Skill | Best for |
|-------|----------|
| [`ux-writing-skill`](../ux-writing-skill/SKILL.md) | Microcopy, button labels, error messages, empty states, form copy, a11y writing |
| [`copywriting-skill`](../copywriting-skill/SKILL.md) | Landing pages, product copy, email sequences, headlines, tone-of-voice (5 sub-skills) |
| [`humanize-text`](../humanize-text/SKILL.md) | Score + rewrite text across 7 AI-pattern dimensions; works on raw text, Figma URLs, screenshots |
| [`content-strategy`](../content-strategy/SKILL.md) | Content audit, content model, voice/tone, governance, content hierarchy |

### Email Design

| Skill | Best for |
|-------|----------|
| [`email-html-mjml`](../email-html-mjml/SKILL.md) | MJML 5.x → cross-client HTML email, WCAG 2.1 AA, Outlook-safe |

### TUI & Terminal Design

| Skill | Best for |
|-------|----------|
| [`tui-design-skill`](../tui-design-skill/SKILL.md) | Terminal UI design: Bubble Tea (Go), Ratatui (Rust), Textual (Python), Ink (TS) |
| [`textual-tui-skill`](../textual-tui-skill/SKILL.md) | Textual (Python) deep-dive: widgets, TCSS, reactive, workers, Pilot testing, common pitfalls |
| [`ink-google`](../ink-google/SKILL.md) | json-render Ink renderer: JSON specs → interactive terminal UIs |

---

## Routing guide

| User says | Route to |
|-----------|----------|
| "good taste", "anti slop", "premium UI", "not generic" | `taste-skill` or `ui-craft` |
| "art direction", "look and fix", "real-browser inspector" | `taste-skill` |
| "no Inter font", "no 3-column cards", "no centered hero" | `taste-skill` or `ui-craft` |
| "anti-slop detector", "33 rules", "ui-craft", "slash commands" | `ui-craft` |
| "polish", "micro-interactions", "make it feel better" | `make-interfaces-better` |
| "animation principles", "easing curves" | `emilkowalski-skill` |
| "GLSL", "ray march", "WebGL shader" | `shader-dev` |
| "generative art", "p5.js", "particle system" | `algorithmic-art` or `p5js-hermes` |
| "Three.js", "3D scene", "WebGL 3D" | `cloudai-threejs` |
| "Figma to code", "implement Figma" | `figma-official-skills` |
| "Stitch", "DESIGN.md", "stitch loop" | `google-stitch-skills` |
| "color palette", "OKLCH", "color science" | `color-expert` |
| "WCAG", "accessibility audit", "contrast" | `fixing-accessibility` or `addyosmani-quality` |
| "Core Web Vitals", "LCP", "CLS" | `cloudflare-web-perf` or `addyosmani-quality` |
| "React performance", "React audit" | `react-doctor` |
| "design review", "visual audit", "AI slop" | `design-review-garrytan` or `hallmark` |
| "review my design plan", "plan design review" | `plan-design-review` |
| "design system", "build from scratch" | `design-consultation` |
| "Apple HIG", "iOS design", "visionOS" | `apple-hig-skills` |
| "mermaid", "C4 diagram", "draw.io" | `softaworks-agent-toolkit` |
| "excalidraw" | `excalidraw-diagram` |
| "isometric", "explainer figure", "illustrate how X works" | `anatomy` |
| "wireframe", "lo-fi", "layout skeleton" | `wireframer` |
| "D3", "chart", "data visualization" | `d3js-skill` or `antvis-chart-skills` |
| "customer journey", "user story", "PRD" | `deanpeters-pm-skills` or `phuryn-pm-skills` |
| "CRO", "conversion", "onboarding" | `coreyhaines-marketing` |
| "PowerPoint", "slides", "presentation" | `guizang-ppt` or `nanobanan-ppt` |
| "HTML presentation", "animated slides" | `frontend-slides` or `html-ppt` |
| "presenter mode", "speaker script", "Xiaohongshu cards" | `html-ppt` |
| "resume", "one-pager", "white paper", "typeset a PDF" | `kami` |
| "presentation outline", "talk structure", "deck checkup" | `humanize-ppt` |
| "shadcn", "shadcn component" | `shadcn-ui` |
| "magic ui", "animated hero", "marquee", "blur-fade" | `magic-ui` |
| "spec sheet", "redline", "dimensional drawing of a component" | `dimensional-drawing` |
| "3D scroll landing page", "fly through a world", "diorama site" | `scroll-world` |
| "WordPress Design System", "WPDS", "Gutenberg UI" | `wpds` |
| "Hallmark", "design audit", "extract design DNA", "study this design" | `hallmark` |
| "platform design", "cross-platform rules" | `platform-design-skills` |
| "creative strategy", "campaign concept", "SCAMPER" | `creative-director` |
| "design brief", "visual brief", "I-Lang brief" | `design-brief` |
| "product brief", "project brief", "requirements spec" | `designer-skills` |
| "motion principles", "purposeful motion", "motion audit", "AI slop motion", "hover state design", "micro-interaction design", "Emil Kowalski motion", "Jhey Tompkins" | `design-motion-principles` |
| "GSAP", "ScrollTrigger", "GreenSock" | `gsap-skills` |
| "Framer Motion", "framer animation", "layout animation" | `framer-motion-skills` |
| "Motion library", "motion.dev", "CSS springs", "MotionScore" | `motion` |
| "Lottie", "motion principles", "Disney principles" | `motion-design-skill` |
| "SVG logo animation", "wiggle", "logo GIF" | `wiggle-claude-skill` |
| "Animate.css", "bounce", "fadeIn" | `animate-css-skill` |
| "Babylon.js", "A-Frame", "PixiJS", "Rive" | `claudedesignskills` |
| "HTML to video", "render video", "HeyGen" | `hyperframes` |
| "art style animation", "explainer video animation" | `huashu-art-motion` |
| "scroll-driven video", "sprite sequence animation", "pointer-driven animation" | `oil-motion` |
| "Reveal.js", "revealjs presentation" | `revealjs-skill` |
| "Marp", "MARP slides" | `marp-slides` |
| "Slidev", "developer slides Vue" | `slidev-skill` |
| "Marp quality", "slide overflow check" | `marp-slide-quality` |
| "design tokens", "DTCG", "W3C tokens", "Terrazzo" | `design-tokens-skill` |
| "Google Fonts", "font pairing", "typography scale" | `google-fonts-skill` |
| "mobile app design", "touch targets", "thumb zones" | `mobile-app-design` |
| "iOS 26", "Liquid Glass", "glassEffect" | `liquid-glass-skill` |
| "SwiftUI iOS 26", "WWDC 2025 SwiftUI" | `swiftui-claude-skills` |
| "SwiftUI design", "SwiftUI visual design", "iOS visual design" | `swiftui-design-skill` |
| "WCAG 2.2 guidance", "conformance docs" | `wcag-ai-skill` |
| "PDF accessibility", "Office document a11y", "document a11y" | `accessibility-agents` |
| "Don Norman audit", "cognitive walkthrough", "ux-rethink" | `mastepanoski-skills` |
| "designer toolkit", "design ops", "visual critique" | `designer-skills` |
| "audit my design system", "healthcare UX", "b2b SaaS UX" | `design-with-claude` |
| "UX principles", "Laws of UX", "usability guidelines" | `ux-designer-skill` |
| "Refactoring UI", "Design Sprint book", "Lean UX" | `wondelai-skills` |
| "user journey", "journey mapping", "Playwright UX" | `neo-user-journey` |
| "design score", "19-category audit", "dark patterns audit" | `design-auditor` |
| "Figma token compliance", "Figma variables enforcement" | `claude2figma` |
| "extract tokens website", "reverse-engineer CSS" | `extract-design-system` |
| "Figma design system build", "variable bindings" | `work-with-design-systems` |
| "AI-readable design system", "component metadata for agents", "agentic design system" | `agentic-design-systems` |
| "AI component metadata", "metadata for AI-ready components" | `ai-component-metadata` |
| "logo to stickers", "brand sticker set", "die-cut sticker" | `logo-to-stickers` |
| "React Native animations", "Reanimated", "Gesture Handler" | `software-mansion-skills` |
| "Expo", "EAS Build", "Expo Router" | `expo-skills` |
| "React Native profiling", "Turbo Modules", "brownfield" | `callstack-agent-skills` |
| "D3 Tufte", "dark chart", "annotated chart" | `claud3` |
| "dataviz agent", "colorblind-safe charts", "Plotly", "Matplotlib", "Chart.js" | `data-viz-agent` |
| "parallel data analysis", "data to PowerPoint" | `data-analysis-skill` |
| "WebGPU", "TSL Three.js", "GPU compute" | `webgpu-claude-skill` |
| "Three.js ECS", "entity component 3D" | `threejs-ecs-ts` |
| "Three.js BIM", "IFC architecture", "AEC 3D" | `threejs-claude-skill-package` |
| "Midjourney workflow", "Kling", "Veo3", "Flux Kontext" | `generative-media-skills` |
| "infinite canvas design", "SuperDesign" | `superdesign-skill` |
| "open-design platform", "local Claude Design alternative" | `open-design` |
| "X post card", "social post card", "tweet card" | `social-x-post-card` |
| "poster hero", "vertical poster", "moments share image" | `poster-hero` |
| "Triple Diamond PM", "Foundation Sprint", "Design Sprint method" | `pm-skills` |
| "MJML", "HTML email", "Outlook-safe email" | `email-html-mjml` |
| "terminal UI", "TUI", "Bubble Tea", "Ratatui", "Textual" | `tui-design-skill` |
| "brand tokens Stripe", "brand DESIGN.md" | `brand-design-md` |
| "aesthetic anchor", "Brutalist CSS", "Swiss design" | `frontend-design` |
| "distinctive frontend", "avoid generic AI aesthetics", "extreme typography" | `distinctive-frontend` |
| "logo SVG", "brand interview", "logo PNG" | `logo-designer-skill` |
| "AI Midjourney design", "AI Creative Director" | `ai-graphic-design-skill` |
| "button label", "error message copy", "empty state", "microcopy" | `ux-writing-skill` |
| "landing page copy", "product copy", "tone of voice", "headline" | `copywriting-skill` |
| "remove AI patterns", "de-slop", "AI writing", "humanize text" | `humanize-text` |
| "Material Design 3", "Material You", "MD3", "Jetpack Compose design" | `material-3-skill` |
| "brand skin", "design token engine", "styleseed" | `styleseed` |
| "design aesthetic", "glassmorphism", "brutalism style", "claymorphism" | `awesome-design-skills` |
| "Textual TUI", "Textual Python", "Textual widget", "TCSS" | `textual-tui-skill` |
| "json-render Ink", "terminal UI from JSON" | `ink-google` |
| "interaction design", "component states", "affordance", "micro-interaction timing" | `interaction-design` |
| "Storybook", "Storybook story", "CSF", "Chromatic visual regression" | `format-storybook` |
| "user research", "user interview", "research synthesis", "usability study" | `user-research-cookiy` |
| "UX research methods", "research ops", "study design" | `software-ux-research` |
| "service blueprint", "swim lanes", "line of visibility" | `service-blueprint` |
| "feature design sprint", "design to issues", "decompose feature" | `design-sprint` |
| "product positioning", "messaging hierarchy", "value proposition", "competitive framing" | `product-position` |
| "behavioral product design", "designing surveys", "running design reviews", "growth loops" | `lenny-skills` |
| "roadmap planning", "North Star metric", "experiment design", "competitor analysis", "Shape Up" | `assimovt-productskills` |
| "go-to-market skills", "GTM operator", "sales motion", "AI SDR", "pricing strategy" | `chadboyda-gtm` |
| "dark patterns", "deceptive design", "manipulative UI", "hidden fees code" | `dark-pattern-audit` |

## No match

If intent doesn't match any stub:
- Say so directly: "No stub in this catalogue covers [X] yet."
- Suggest checking the repo for new additions
- Offer to help build a stub if they have an upstream skill in mind
