# Changelog

All notable changes to this project will be documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [2.16.1] — 2026-12-07

### Fixed

- **Release tag** — v2.16.0 was tagged one commit early, so the publish workflow built the 2.15.0 package and npm rejected it with E409. This patch ships the same 168-skill catalogue from the correct commit.

## [2.16.0] — 2026-12-07

### Added

- **`social-x-post-card`** — single-template X post card: realistic avatar, handle, post copy
  and engagement metrics at 1280×720 or 1080×1080, for video overlays and shareable images.
  Experimental, Apache-2.0, installed from the raw file in `nexu-io/open-design` because the
  repo is ~3.5 GB and never finishes cloning. The template's example assets stay in that repo.
- **`poster-hero`** — single-template 1080×1920 vertical poster with a dominant subject,
  short headline and CTA, for Moments-style shares. Same source, install route and
  asset caveat as `social-x-post-card`.

Catalogue grows from 166 → 168 skills.

## [2.15.0] — 2026-12-07

### Added

- **`ai-component-metadata`** — per-component metadata for agents: props, variants, states, use
  cases and anti-patterns, with a schema template and a Python extractor. Community,
  `thedesignproject/agent-skills` (issue #30).
- **`logo-to-stickers`** — logo or brand mark to a consistent die-cut sticker set; needs an
  image-generation host that returns transparency. Experimental, `huyanxius/logo-to-stickers`
  (issue #21).

Catalogue grows from 164 → 166 skills.

## [2.14.2] — 2026-12-07

### Fixed

- `baseline-ui`, `fixing-accessibility` and `fixing-motion-performance` no longer install from
  `ibelick/ui-skills`, which is now a website with no `SKILL.md` files. They point at
  `ibelick/skills`, where the same skills live under `skills/<name>/`.
- `expo-skills` dropped `expo-skill-feedback`, removed upstream, and picked up `expo-mascot`.
- The pointers for those four skills name their new upstream in the `das` frontmatter and the
  "full skill" link. A new `test/pointers.test.js` check keeps both fields in step with `stub.yaml`
  for every stub, which the generator does not rewrite.

### Removed

- `hig-doctor` — upstream deleted the `hig-doctor-audit` skill; the audit is now the
  `npx hig-doctor` CLI and the `hig-mcp` server. `apple-hig-skills` still installs the 14 HIG
  reference skills the same repository ships.

---

## [2.14.1] — 2026-11-17

### Fixed

- `npx design-agent-skills --dry-run` with no profile flag in a non-interactive shell installed instead
  of previewing. It now takes the same path as `--all` and prints the dry-run list (#27).
- `--list` and `--list --json` counted experimental stubs that no profile installs (165 against the 109
  of `--all`). They now count what the profiles install and say how many experimental skills are left
  out; `--include-experimental` counts them (#28).

---

## [2.14.0] — 2026-11-17

Experimental stubs are now opt-in in the `npx` CLI, as `install.sh`, CLAUDE.md and the README always said.

### Changed

- **`npx design-agent-skills` leaves experimental stubs out by default.** Every profile (`--picks`,
  `--essentials`, `--all`, the bare non-interactive install, `--category`) used to include them with a
  warning. Counts are now Picks 20, Essentials 70, All 109 (were 21, 97, 165). Pass
  `--include-experimental` to get the old behaviour. `add <skill>` is unchanged: naming a skill installs it.
- **"All" now names the skills it installs** (routers included) in a single `npx skills add --skill ...`
  call instead of installing the whole package, which would have pulled the experimental tier in.
  With `--include-experimental` it still installs the whole package.

### Fixed

- The CLI, `install.sh` and the docs disagreed about experimental stubs. Regression tests cover the
  dry-run output of every profile and the arguments passed to `npx skills add`.

---

## [2.13.0] — 2026-11-17

One new skill, from a community request. Catalogue: 164 → 165 skills; nothing removed.

### Added

- **`agentic-design-systems`** — Scaffold or audit a component library whose main consumer is an
  AI agent: machine-readable metadata for props, variants, relationships, component-scoped tokens
  and anti-patterns. Not covered by the token, DESIGN.md or governance skills already listed.
  rank 3, tier community (`thedesignproject/agent-skills`; 102 stars, MIT)

---

## [2.12.0] — 2026-10-27

Three new skills plus a metadata audit of the whole catalogue, both prompted by a review of the
wider design-skill ecosystem. Catalogue: 161 → 164 skills; nothing removed.

### Added

- **`magic-ui`** — Magic UI animated React components (marquee, globe, blur-fade, magic-card,
  shiny-button), installed through the shadcn registry rather than copied. Fills the one real gap
  the audit found: an animated-component catalogue, which existed only as a buried sub-skill inside
  a stale third-party package and was unreachable by intent. rank 2, tier official
  (`magicuidesign/magicui`; 22.8k stars, MIT)
- **`dimensional-drawing`** — Apple-style monochrome dimensional drawing of a component:
  plan view, shadow envelope, exploded axonometric, nested-corner detail, and variable tables.
  Ships a companion motion skill for an ~11 s specification film. rank 3
  (`enesozturk/dimensional-drawing`; 1k stars, MIT, two skills)
- **`scroll-world`** — Scroll-scrubbed “fly through the world” landing page assembled from
  AI-generated scenes with frame-identical seams. Declares its paid dependencies (funded
  Higgsfield or Monid account) in `requires:`. rank 3
  (`oso95/scroll-world`; 10.5k stars, MIT)

### Changed

- **Ranks corrected against reality** — `ui-ux-pro-max` 3→2 (141k stars, the largest upstream in
  the catalogue); `hyperframes` 3→2 (73k stars, official); `framer-motion-skills` 1→3 (10 stars,
  unofficial, and its `framer-motion-core` skill does not exist); `ui-craft` 1→2 and
  `wcag-ai-skill` 1→3, removing duplicate Picks; `animate-skill` 2→3 (stale, unlicensed,
  duplicates `emilkowalski-skill`).
- **Tiers corrected** — `taste-skill` (103k stars, a Pick), `open-design` (104k stars),
  `cloudai-threejs` and `claudedesignskills` are no longer `experimental`, which is reserved
  for new or unverified sources and is excluded from default installs.
- **Categories corrected** — `open-design` and `superdesign-skill` out of `creative-3d`;
  `copywriting-skill` and `humanize-text` to `content-design`; `design-tokens-skill` and
  `taste-design-stitch` to `figma-code`.
- **Domain routers** — `motion-catalogue` gains `design-motion-principles`, `fixing-motion-performance`,
  `magic-ui` and `scroll-world`; `figma-catalogue` gains `composio-artifacts`.

### Fixed

- **Install truth** — `hallmark` 88→227 MB, `impeccable` 737→854 MB, `styleseed` 179→77 MB,
  so the clone-size warning fires on the skills that need it and not on the ones that don't.
  `threejs-claude-skill-package` now names all 24 skills instead of installing a bare repo.
  `claudedesignskills` declares its Blender, Spline, Rive and Substance accounts.
  `hyperframes` follows upstream's restructure: `installed_as` is now the four skills upstream
  labels core (`hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`) instead of
  six names that no longer exist, which is what the real-install check was failing on.
- **Hardcoded counts in router prose** — the count-claim lint gate only catches two-digit numbers
  (single-digit claims are deliberately allowed), so a dozen “8 skills”, “6 Anthropic skills” and
  “24 skills” lines had accumulated in the catalogue tables. Those rows now describe capabilities
  instead of counting them.
- **Trigger collision test** — the duplicate-trigger test compared case-sensitively, so
  `core web vitals` and `Core Web Vitals` coexisted; comparison is now case-insensitive and
  `addyosmani-quality` uses a distinct trigger.

---

## [2.11.0] — 2026-10-27

One new skill, prompted by a review of the wider design-skill ecosystem (the other thirteen
suggestions there were already in the catalogue, or had no `SKILL.md` to install).
Catalogue: 160 → 161 skills; nothing removed.

### Added

- **`anatomy`** — Interactive isometric figures that explain a mechanism by drawing it: a real
  machine whose moving parts *are* the concept, with one lit accent part and a live readout.
  Outputs framework-free TS/SVG, React components, or A4 PDFs. rank 2
  (`wheresryan22/anatomy`; 21k stars, MIT, single skill at the repo root)

### Notes

- Fills a real gap: every existing diagramming skill draws static pages, and nothing in the
  catalogue produced an interactive explanatory figure.
- Slow, high-detail skill (30–90 min for a Figure), so it stays rank 2 rather than a Pick.

---

## [2.10.0] — 2026-10-21

Gap analysis against `nexu-io/open-design`, then a full audit of every install command in the
catalogue (each one was run for real with the skills CLI) and a rebuild of how install
instructions are stored, generated and checked. Catalogue: 151 → 160 skills; nothing removed.

### Added

- **`hallmark`** — Anti-AI-slop design skill: design, `audit`, `redesign`, and `study`
  (extract design DNA from a screenshot or URL). rank 2 (`Nutlope/hallmark`)
- **`kami`** — Paper-style typesetting for resumes, one-pagers, white papers, letters, and
  decks (PDF/PNG/PPTX). rank 2 (`tw93/Kami`; manual sparse clone, the repo is too big for the
  CLI's clone timeout)
- **`html-ppt`** — HTML PPT Studio: themes, layouts, full-deck templates, presenter mode.
  rank 3 (`lewislulu/html-ppt-skill`)
- **`humanize-ppt`** — Outline director and post-render checkup for agent-made decks; a
  planner, not a renderer. rank 3 (`LearnPrompt/humanize-ppt`)
- **`huashu-art-motion`** — Art-style and explainer video animation by code. rank 3
  (`alchaincyf/huashu-art-motion`)
- **`oil-motion`** — Scroll/pointer-driven web animation from AI video or sprite sequences.
  rank 3 (`oil-oil/oil-motion`)
- **`wpds`** — Official WordPress Design System skill. rank 3, official
  (`WordPress/agent-skills --skill wpds`)
- **`building-components`** — Vercel's guide to accessible, composable UI components. rank 2,
  official (`vercel/components.build`). Previously advertised inside `vercel-skills` under an
  install command that did not exist.
- **`motion`** — The Motion team's own animation skill (Motion, formerly Framer Motion, plus
  CSS): best practices, docs and example search, CSS springs, performance audits, upgrade
  guides. rank 2, official (`motiondivision/ai-kit`)

### Changed — how installs are described and checked

- **`stub.yaml` is now the single source of truth for installing.** The install section of every
  pointer `SKILL.md` is generated between `das:install` markers (`npm run generate`; a test
  fails if a pointer drifts from its stub). New fields: `installed_as` (required: the skill names
  the install produces), `install_default`, `install_extra`, `install_claude` (a complete
  plugin route), `install_mode: npx | manual | builtin` with `manual_reason` and
  `install_steps`, `install_check`, `requires`, `license`, `size_mb`, `conflicts_with`.
- **Offline lint** (`npm run lint:stubs`, also part of the tests): install target must be the
  stub's own upstream repo, no `-g`/`-y`/`--all`/placeholders in `stub.yaml` (including manual
  `install_steps`), every `--skill` listed in `installed_as`, plugin routes must include the
  `install` step, no hardcoded skill/agent counts in descriptions or triggers (also "31 design
  skills"), every stub listed in `design-catalogue`, and `stub.yaml` values that a real YAML
  parser would read differently (an unquoted `: ` or ` #`) must be quoted.
- **Name collisions are declared.** Two stubs from different upstreams that write the same skill
  directory — or one that writes another stub's own pointer directory — must list each other in
  `conflicts_with`; the pointer then says so. 23 such pairs existed and are now declared.
- **`npm run verify:installs`** (`scripts/check-installs.mjs`) runs the real skills CLI: `--list`
  mode checks every target resolves and offers the `--skill` names; `--real` installs each stub
  into a scratch directory and requires the directories that land to equal `installed_as`
  exactly (manual stubs replay only `git clone` / sparse-checkout / `npx skills add <path>`, never
  with `-g`, then must land exactly `installed_as` and satisfy a relative `install_check`;
  nothing downloaded is ever executed). Only stubs with `size_mb >= 100` get a longer clone
  timeout, so a repo that is too big for the CLI's 300 s default but not marked heavy fails
  here instead of for users. Runs on PRs (changed stubs) and weekly (everything).
  `check-upstreams.mjs` only proves a repo is alive, which is why none of the breakage below
  was caught.
- **Manual pointers get the same scope handling as `npx` ones.** `install_steps` no longer
  carry `-y`/`-g`; the pointer renders Global (`-g -y`) and Project (`-y`) variants, probes a
  project-relative `install_check` under both `~` and the project, accepts a directory, never
  counts the pointer's own `SKILL.md`, and tells users to delete a leftover staging clone
  (`git clone` refuses a non-empty directory).
- **`install.sh`** — `status` follows `installed_as` (it kept reporting `stub` forever) and
  `install_check` (file or directory, `~`, absolute, or relative to the scope root), reports a
  dangling pointer symlink as `BROKEN` before anything else, and is several times faster:
  `stub_yaml_value` is pure bash (it forked three processes per field, ~480 per `help`),
  per-stub facts are read once instead of once per agent column, and names are sanitised by
  one `awk`. The reader strips only a quote pair that wraps a whole value, so commands with
  quoted multi-word `--skill` names print correctly in `update`, and a test pins it to the JS
  reader for every scalar key of every stub. `install.sh` tests: 95 s → 32 s.
- **One stub reader.** `scripts/lib/stub.mjs` now reads CRLF, empty values and trailing
  comments, is used by every script (`check-upstreams`, `generate-readme-table`, `--only`
  parsing and `pool()` are shared instead of copied), and was diffed against Ruby's real YAML
  parser on all 166 stubs. `bin/cli.mjs` ships on its own, so a test pins its view of type, tier,
  rank and category to the shared reader instead.
- **`scripts/check-upstreams.mjs`** fired ~160 requests at once, which trips GitHub's secondary
  rate limit and left up to a fifth of the catalogue "could not verify" (the weekly run too).
  It now runs a bounded pool and retries 403s.
- **`scripts/add-skill.mjs`** writes the new schema, rejects `--type router` (it crashed),
  refuses to overwrite an existing stub and a name that is not lowercase-and-hyphens.
  **`generate-readme-table.mjs --write`** updates the README table in place.
- **Weekly `upstream-check.yml`** runs the real-install step even when the upstream step fails.

### Fixed — install commands

Every stub's command was run for real with the skills CLI; the ones that failed or installed
something other than documented are listed here.

- **~25 stubs installed nothing.** `--skill` matches the upstream `SKILL.md` frontmatter
  `name`, not our directory name, and the old test enforced the directory name. Every upgrade
  for `taste-skill`, `ux-writing-skill`, `guizang-ppt`, `d3js-skill`, `wireframe-skill`,
  `cloudflare-web-perf`, `mobile-app-design`, … failed with "No matching skills found".
- **54 dead install targets in 11 package stubs** — per-skill shorthand such as
  `npx skills add anthropics/frontend-design` or `vercel-labs/<skill>` is read as a repo name
  and fails. Rewritten as `owner/repo --skill name`.
- **Bare-repo installs that pulled the whole library** are now targeted lists:
  `coreyhaines-marketing` (3 of ~50), `softaworks-agent-toolkit` (7 design-adjacent),
  `wondelai-skills` (8 of 65), `openai-skills`, `deanpeters-pm-skills`,
  `figma-official-skills` (the 16 real skills), `expo-skills` (25 real names; 11 of the
  15 old ones were gone), `fal-ai-skills` (16).
- **Repos that moved or merged:** `ux-ui-mastery` is now `phazurlabs/sumi`;
  `apple-hig-skills` was renamed; `threejs-claude-skill-package` lives under
  `Impertio-Studio`; `brand-design-md` under `SpaceZephyr`; `markdown-viewer-skills` merged its
  14 engine skills into `documd-visuals`; `design-sprint` is now `create-issue` in
  `aoshimash/skills` (upstream merged it); `hig-doctor` installs the real audit skill
  `hig-doctor-audit`; `phuryn-pm-skills` is installable with `npx` again (the old regression
  test claiming otherwise was wrong) as a targeted list of its product-management skills, not a
  bare install that wrote generic names (`code-review`, `retro`, `sql-queries`, `draft-nda`, …)
  over users' own skills; the full set stays on its plugin route; `styleseed` is one skill,
  not a clone + `cp`.
- **Routes that could not work** replaced: `textual-tui-skill` (`curl -o` failed,
  `quickstart.sh` does not install the skill), `logo-designer-skill` and
  `interface-design-dammyjay` (`claude plugin add` / `claude skills add` are not Claude Code
  commands), `google-fonts-skill` (plugin install without `marketplace add`, wrong skill name),
  `claude2figma` (no skill is named `claude2figma`; it installs four others).
- **Manual routes where the CLI cannot do it**, each stating why in the pointer:
  `simota-agent-skills` (cyclic symlinks make the CLI report success and install nothing),
  `kami`, `hyperframes` (sparse clones), `design-with-claude` (upstream frontmatter is not
  valid YAML), `nanobanan-ppt`, the gstack skills (`design-consultation`, `design-html`,
  `design-review-garrytan`, `plan-design-review`, which need gstack's shared tooling),
  `threejs-ecs-ts` (raw-URL install of 12 core topics; upstream has no `SKILL.md`),
  `software-ux-research` (sparse clone of a mirror).
- **Pointers described things that do not exist** and were rewritten from what upstream
  ships: `ink-google` (upstream `ink` is the `@json-render/ink` terminal renderer, not an
  "editorial design" skill; now installs from its canonical home `vercel-labs/json-render`),
  `design-brief` (a visual brief that writes `DESIGN.md`, not a project brief),
  `plan-design-review` (reviews a plan, not live UI), `design-for-ai` (a four-stage workflow,
  not CHECKER/APPLIER), `taste-skill` (v1 dials no longer exist), `accessibility-agents`,
  `google-stitch-skills`, `taste-skill`, `ux-designer-skill`, `mobile-app-design`,
  `wireframer`, `figma-skill`, `generative-media-skills`, and others. Hardcoded
  skill/agent/command counts were removed from all pointers; they go stale on every release.
- **`requires` / `license` heads-ups** now appear in every pointer and the README where they
  matter: accounts and API keys (`superdesign-skill`, `sleek-design-mobile-apps`, `fal-ai-skills`,
  `generative-media-skills`), data sent to a third party (`antvis-chart-skills`,
  `excalidraw-agents365` via Kroki), files written into the project (`wireframer` writes
  `CLAUDE.md`/`agents.md`, `styleseed` writes `STYLESEED.md`), runtime network fetches
  (`vercel-skills`, `brand-design-md`), copyleft or restricted licences (`wcag-ai-skill`,
  `remotion`, `digidai-pm`), and downloads large enough to hit the CLI's clone timeout.
- **54 pointers** looked for installed skills under the legacy `~/.design-agent-skills/`
  path, so "already installed?" was always false. Now `~/.agents/skills` / `.agents/skills`.
- **`nimbalyst-skills`** is a `platform` stub: `/mockup`, `/excalidraw`, `/datamodel` are
  built into the Nimbalyst app, not installable skills. **`open-design`** is `builtin` for the
  same reason (an app).
- Triggers that promised things the skill no longer does were replaced
  (`design-brief`, `frontend-design` "nordic design" → "swiss design", `ux-ui-mastery`,
  `open-design` — its "31 design skills" and "71 design systems" counts were still there —
  `markdown-viewer-skills`, `antvis-chart-skills`, `design-for-ai`).
- **17 `stub.yaml` files were not valid YAML for a real parser:** 16 had `requires:` items like
  `- Network access: x`, which parse as a mapping instead of a string, and `creative-director`'s
  `license: CC-BY-4.0 (attribution required: …)` is a syntax error. Our line reader accepted them
  all. They are quoted now, the lint rejects the pattern, and a Ruby-parser diff over every stub
  shows the two readers agree.
- Router rows, README table and counts regenerated or corrected (All 160, Essentials ~96,
  Picks 24; official 34, community 72, experimental 60), and a test now keeps the README
  counts in sync with the stubs.

### Restored

Five pointers that an earlier pass of this release had removed. None was unfindable, so none
is removed: each was repaired.

- **`software-ux-research`** — the original `vasilyu1983/AI-Agents-public` returns 404; installs
  from the auto-generated mirror `gabrielmoreira/agent-skills-mirror` (skill v1.3, licence
  unknown).
- **`ink-google`** — see above; the skill exists, the old description did not.
- **`data-viz-agent`** — upstream is a subagent definition; installed here as a skill.
- **`distinctive-frontend`** — the advertised npm package was never published and the original
  repo ships a loose `.md`; installs from a verbatim copy in `Zambudio/buenchollo-app`
  (a personal app repo, so it can vanish).
- **`service-blueprint`** — installs the package that ships the JSON schema and render pipeline.

### Judgement calls worth a second look

- Plugin routes (`install_claude`) were checked against upstream manifests and READMEs only;
  running them would write into `~/.claude`.
- `accessibility-agents` lists all 108 skill names in `installed_as` on purpose (its routers
  dispatch the others by name); `designer-skills` installs all 111.
- `composio-artifacts` and `mobile-app-design` moved `official` → `community` (the publisher is
  not the platform owner). No tier, rank or category was changed on popularity grounds.
- `distinctive-frontend`, `software-ux-research` rely on mirrors; `threejs-ecs-ts` installs 12
  of about 50 topics.

### Changed — tests and docs

- **CLAUDE.md** — rewritten for the schema, install-route rules, `conflicts_with`, and the
  checklist; the type:skill rule that `--skill` must equal the directory name was wrong.
- **Tests** — new `pointers`, `check-installs` and README-count suites, a fake skills CLI
  fixture (with a local git repository for manual routes), fixture-catalogue `install.sh status`
  tests, bash-versus-JS and CLI-versus-JS reader agreement tests over every stub. Removed two
  obsolete guards (a per-stub install-target regex that the lint now does properly, and the
  phuryn "no npx" check, replaced by a check of the targeted list). The upgrade-command test now
  compares the pointer's parsed `--skill` names with `stub.yaml` exactly; the old substring check
  passed for a wrong name that merely contained the right one (`ux-writing` in `ux-writing-skill`).
  New tests were checked to fail when the fix they cover is removed.

---

## [2.9.2] — 2026-08-31

### Fixed

- **Flaky `install.test.js`** — `doctor exits 0 or 1` and `status exits 0 with claude
  agent dir present` failed locally as 15s timeouts. Not a network issue: `install.sh`
  forks one subprocess per skill in several loops (`doctor` alone forks ~130 `awk`s),
  which costs ~8s standalone on macOS and longer when `node:test` runs these
  concurrently. Raised the `spawnSync` budget to 60s. 28/28 pass locally now.

### Added

- **`npm run test:fast`** — `stubs.test.js` + `cli.test.js` only: 2675 assertions, no
  subprocesses, ~1s. Enforces every catalogue rule, so it is the gate that matters when
  adding a skill. `preversion` now runs this instead of the full suite, which used to
  hang `npm version` on the slow shell-integration tests.

### Changed

- **CLAUDE.md** — Release section rewritten: `main` is protected, so the version bump
  needs its own PR before the tag is pushed. Documents that auto-merge is disabled and
  that same-file PRs serialize behind `gh pr update-branch`. Testing section documents
  the fast/full split.

---

## [2.9.1] — 2026-08-31

### Changed

- **`design-with-claude`** — Now installable via the skills CLI. Upstream added a
  `SKILL.md`, so the pointer moves from `install: false` to `install: true`:
  `install_default` becomes `npx skills add imsaif/design-with-claude`, the plugin
  command is preserved as `install_claude`, and `upstream_path` is set. The description
  now covers `npx dwic-audit`, a deterministic WCAG/token scan across 8 categories.
  Contributed by the upstream author (#17).
- **`design-catalogue` / `content-catalogue` routers** — `design-with-claude` rows and
  the trigger table updated to match.

### Fixed

- **Stale specialist counts** — Dropped the `"38 design commands"` trigger and removed
  the hardcoded specialist count from the `design-with-claude` pointer and both
  catalogue rows. A count in a pointer goes stale on every upstream release.

### CI

- `actions/checkout` 6 → 7 (#14), `actions/setup-node` 6 → 7 (#15).

### Tests

- Regression guard: `design-with-claude` may not hardcode a specialist or command count.

---

## [2.9.0] — 2026-07-20

### Added

- **`swiftui-design-skill`** — SwiftUI *visual design* craft: distinctive iOS/macOS interfaces that avoid generic AI-slop, covering design direction, typography, color, spacing, brand integration, and design review. Complements the code-focused `swiftui-patterns` / `swiftui-claude-skills`. v1.0.0 (`wholiver/swiftui-design-skill`, 146 ★). Sourced from a gap analysis of `nexu-io/open-design`.

### Fixed

- **`remotion`** — upstream `remotion-dev/skills` restructured: the single `skills/remotion/SKILL.md` was split into 10 sub-skills (`remotion-best-practices`, `remotion-create`, `remotion-render`, `remotion-captions`, `remotion-docs`, `remotion-interactivity`, `remotion-markup`, `remotion-saas`, `remotion-upgrade`) + `mediabunny`. The old `--skill remotion` install and `upstream_path` were dead. Re-typed `skill` → `package` pointing at the whole repo so all sub-skills install; `check-upstreams.mjs --paths` now reports it clean.

### Changed

- **README** — regenerated the Skills table; corrected stale counts (All 150 → 151, Essentials 91 → 92, community tier 51 → 64).

Full-catalogue freshness check: `check-upstreams.mjs --paths` reports 0 dead across all 148 non-router upstreams. Catalogue grows from 150 → 151 skills.

## [2.8.1] — 2026-06-14

### Fixed

Repaired 12 stale/dead upstream pointers surfaced by the new `Upstream URL check` (full-catalogue run). All now resolve — `check-upstreams.mjs --paths` reports 0 dead, 0 stale.

Upstreams that moved into a monorepo (URL + `upstream_path` updated, install now selects the skill with `--skill`):

- **`baseline-ui`**, **`fixing-accessibility`**, **`fixing-motion-performance`** → consolidated into `ibelick/ui-skills`
- **`design-lab`** → `0xdesign/design-plugin` (`design-and-refine/skills/design-lab`)
- **`swiftui-patterns`** → `dimillian/Skills` (`swiftui-ui-patterns`)
- **`bencium-ux-designer`** → `bencium/bencium-marketplace`
- **`wcag-audit-patterns`** → `wshobson/agents` (`plugins/accessibility-compliance/skills/wcag-audit-patterns`)
- **`addyosmani-quality`** → `addyosmani/web-quality-skills` (per-skill repos consolidated; install list updated to `--skill`)

`upstream_path` corrected (repo unchanged, `SKILL.md` had moved out of the repo root):

- **`excalidraw-agents365`** → `skills/excalidraw-skill/SKILL.md`
- **`creative-director`** → `creative-director/SKILL.md`
- **`make-interfaces-better`** → `skills/make-interfaces-feel-better/SKILL.md`

Re-typed (GitHub repo gone, capability moved):

- **`figma-official-skills`** — `github.com/figma/skills` was deleted; Figma's official skills are now served via the Figma Dev Mode MCP, not an installable repo. Re-typed `package` → `platform` and pointed at the Figma MCP docs. No GitHub fetch, so the freshness check no longer flags it; all cross-references and its rank-1 slot are preserved.

---

## [2.8.0] — 2026-06-14

### Added

UX strategy, research, and design-ops depth — eight best-in-class skills from `Owl-Listener/designer-skills` plus three deeper external skills, chosen after auditing every Owl skill and web-researching more extensive public alternatives. Skills where the catalogue already indexed a superior upstream (Laws of UX → `ux-ui-mastery`, critique → `design-auditor`, tokens → `design-tokens-skill`, etc.) were deliberately not duplicated.

- **`localization-design`** — RTL mirroring, per-language text-expansion budgets, non-Latin typography, cultural color/icon traps. rank 2, `type: skill` (`Owl-Listener/designer-skills`)
- **`content-strategy`** — Content audit, typed content model, voice/tone, governance, hierarchy. rank 2, `type: skill` (`Owl-Listener/designer-skills`)
- **`search-ux`** — Search input, autocomplete, ranking, faceted filters, zero-results state, search analytics. No dedicated public search-UX skill existed. rank 2, `type: skill` (`Owl-Listener/designer-skills`)
- **`interfaces-that-feel`** — Emotional-design method: felt-state → physical analogue → motion/copy/spacing. rank 2, `type: skill` (`Owl-Listener/designer-skills`)
- **`design-impact-reporting`** — Design ROI: user→product→business metrics, scorecard / before-after / A-B / portfolio formats. rank 2, `type: skill` (`Owl-Listener/designer-skills`)
- **`design-debt-audit`** — Design-debt taxonomy, audit process, Severity×Frequency/Effort scoring, debt register. rank 2, `type: skill` (`Owl-Listener/designer-skills`)
- **`design-negotiation`** — Evidence-based advocacy scripts: timeline / scope / stakeholder override / headcount. No public rival found. rank 2, `type: skill` (`Owl-Listener/designer-skills`)
- **`design-system-governance`** — Ownership models, contribution lifecycle, semver-as-contract, deprecation policy, quality gates. rank 2, `type: skill` (`Owl-Listener/designer-skills`)
- **`software-ux-research`** — Research-ops powerhouse: survey design, repository management, usability testing (ISO 9241), JTBD. rank 2, `type: skill` (`vasilyu1983/AI-Agents-public`)
- **`information-architecture-and-navigation`** — Polar-bear IA: organization/labeling/navigation/search systems, taxonomy, wayfinding, findability. rank 2, `type: skill` (`jpoindexter/design-and-ai-skills`)
- **`service-blueprint`** — NN/g service blueprints: five swim lanes, lines of visibility, JSON schema + HTML/Mermaid render pipeline. rank 2, `type: package` (`j-clegg/service-blueprint-skill`)

### Changed

- **`design-catalogue`, `design-engineering-catalogue`, `content-catalogue` routers** — added the eleven new skills to their domain sections.
- **CI** — new `scripts/check-upstreams.mjs` upstream-freshness check: PR CI gates the skills a PR changes (`--only`); the weekly `Upstream URL check` workflow now runs it over the whole catalogue (`--paths`), authenticated for a 5000 req/hr limit. Dead (404/451) upstreams fail; archived/moved are warnings.
- **CI** — the README count guard now also validates the **Picks** and **Essentials** profile numbers against live `rank == 1` / `rank <= 2` stub counts, not just the total.

### Fixed

- **CHANGELOG `[2.6.0]`** — corrected the Essentials count from `~77 → ~78` to `~77 → ~79` (`phuryn-pm-skills`’ rank-3→2 promotion was missed in the original note). Closes #10.

Catalogue grows from 139 → 150 skills.

---

## [2.7.0] — 2026-05-27

### Added

- **`design-motion-principles`** — Motion and interaction design skill with two modes: **Create** (build React / Framer Motion / CSS components with purposeful motion) and **Audit** (motion-gap analysis + anti-AI-slop checklist → branded HTML report with auto-looping CSS demos). Applies three lenses — Emil Kowalski (restraint), Jakub Krehel (production polish), Jhey Tompkins (creative experimentation) — weighted to project context. rank 2, `type: package` (`kylezantos/design-motion-principles`, 555 ★)

### Changed

- **README** — Skill counts updated: All 138 → 139, Essentials ~79 → ~80, tier-2 implementation pointer count 136 → 139.
- **`design-catalogue`** — Added `design-motion-principles` to Motion & Animation catalogue index and routing guide.

Catalogue grows from 138 → 139 skills.

---

## [2.6.0] — 2026-05-25

### Added

- **`assimovt-productskills`** — 16-skill PM package filling the catalogue's biggest PM gaps: Now/Next/Later roadmaps, North Star metrics frameworks, A/B experiment design, competitor analysis, Playing-to-Win strategy docs, launch plans, and Shape Up scope-cutting / bet-sizing. rank 2 (`assimovt/productskills`, 40 ★)
- **`chadboyda-gtm`** — 18 go-to-market skills: positioning/ICP, AI pricing, sales-motion design, outbound, multi-platform launches, retention, and GTM metrics/attribution. rank 3 (`chadboyda/agent-gtm-skills`, 42 ★)

### Changed

- **`phuryn-pm-skills`** — Refreshed stale metadata: upstream grew from 6 skills to 65 skills / 36 workflows across 8 plugins and moved to a Claude plugin marketplace. Updated description and install command (`claude plugin marketplace add phuryn/pm-skills`); promoted rank 3 → 2.
- **`pm-skills`** — Corrected upstream drift: 63 → 55 skills (26 phase, 8 foundation, 6 utility, 15 sprint).
- **`design-catalogue` + `content-catalogue` routers** — Added Product & PM rows and routing-guide entries for the two new skills; synced PM skill counts.
- **README** — Skill counts (136 → 138), Essentials (~77 → ~79), supply-chain tier counts, and Product & PM table.

### Tests

- **`test/stubs.test.js`** — Added metadata regression guards locking the corrected `pm-skills` count and the `phuryn-pm-skills` plugin-marketplace install path.

Catalogue grows from 136 → 138 skills. Test suite grows from 2462 → 2496 tests.

---

## [2.5.1] — 2026-05-23

### Fixed

- Re-tag from v2.5.0 → v2.5.1 after v2.5.0 was tombstoned by GitHub when a partial release was deleted. No code changes.

---

## [2.5.0] — 2026-05-23

### Added

- **CLI: `--version` / `version`** — `npx design-agent-skills --version` or `version` prints the catalogue version and exits cleanly.
- **CLI: `search <query>`** — find skills by name or category substring. `--json` flag outputs structured results. Returns exit 0 with "No skills found" message when nothing matches.
- **`scripts/recategorize.mjs`** — maintenance tool for moving a skill to a new category. Updates both `stub.yaml` and the `das:` block in `SKILL.md` atomically. `--dry-run` previews changes without writing.
- **Dependabot npm monitoring** — `.github/dependabot.yml` now also watches the npm ecosystem for dependency updates.
- **`test/add-skill.test.js`** — 15 tests covering `scripts/add-skill.mjs`: source-pattern checks, dry-run with all flags exits 0, no files written on dry-run, correct stub.yaml and SKILL.md output, `npx skills add --skill` command format, and package-type SKILL.md shape.
- **`install.sh status` tests** — 4 new tests: exits 0 with no agents, exits 0 with claude agent dir, prints `skill` and `tier` column headers.
- **`install.sh remove` tests** — 5 new tests: exits 1 without args, exits 1 for unknown skill, removes single symlink, `--all` removes all symlinks, reports removed count.

Catalogue at 136 skills (unchanged). Test suite grows from 2423 → 2462 tests.

---

## [2.4.0] — 2026-05-23

### Added

- **CLI: `add <skill>` command** — `npx design-agent-skills add <skill-name> [-g]` installs a single skill by name without opening the TUI.
- **CLI: `CATEGORY_DESCRIPTIONS`** — `--list` now shows a short description alongside each category's skill count. `--list --json` includes a `description` field per entry.
- **`install.sh --picks`** — new global flag; only links rank-1 (best-in-class) skills when running `install`.
- **`install.sh --essentials`** — new global flag; only links rank-1 and rank-2 skills.
- **`install.sh help` computed tier counts** — official/community/experimental counts are now computed at runtime instead of hardcoded, staying accurate as skills are added.
- **`scripts/add-skill.mjs`** — interactive wizard for adding new skill stubs. Accepts all fields via CLI flags (`--name`, `--upstream`, `--category`, `--tier`, `--rank`, `--type`, `--yes`, `--dry-run`) for scripted use; prompts for any missing fields interactively.
- **`test/install.test.js`** — first test coverage for `install.sh`: 19 tests covering help output, install command with HOME isolation, `--picks`/`--essentials` rank profiles, and doctor command.

### Fixed

- **`install.sh` detected_agents bug** — `[ -d "$root" ] && echo` in the while loop body exits 1 when an agent's root dir doesn't exist; with `set -euo pipefail` this killed the script on systems where the last agent in `USER_AGENTS` is not installed. Fixed by adding `|| true` to each `&&` chain in `detected_agents()`.

## [2.3.0] — 2026-05-23

### Added

- **CLI: `doctor` command** — checks trigger phrase collisions across the full catalogue, reports broken symlinks in installed skills, and flags categories with no rank-1 entry. Exits 1 if issues found.
- **CLI: `--json` flag on `--list`** — outputs categories + counts as a JSON array for scripting. `npx design-agent-skills --list --json`.
- **CLI: experimental-tier warning** — when a filtered install set includes experimental-tier skills, a `⚠` warning is shown before installing.
- **CI: `test.yml` — Validate README skills table step** — `generate-readme-table.mjs --check` runs on every PR; fails if the README Skills section drifts from stub data.
- **CI: `upstream-check.yml` — rank-1 gap report** — weekly run now also reports categories with no rank-1 skill (warning only, does not fail).
- **Branch protection** — `main` now requires the `validate` CI check to pass before merging.
- **`npm version` hooks** — `preversion` runs `npm test`; `version` atomically writes `VERSION` and stages it. Running `npm version <X>` now handles both files safely.

### Fixed

- **`doctor` command** — was documented in README but not implemented; now works.
- **`content-design` category — 0 skills** — `ux-writing-skill` was miscategorized as `visual-components`; fixed to `content-design`. `product-position` (B2B messaging/positioning) also moved from `product-pm` to `content-design`. Category now has 2 skills.
- **6 categories with no rank-1 skill** — promoted one best-in-class skill per category: `remotion` (creative-3d), `emilkowalski-skill` (design-engineering), `email-html-mjml` (email-design), `interaction-design` (interaction-polish), `anthropics-skills` (official-suites), `textual-tui-skill` (tui-terminal).
- **CLAUDE.md worked example** — `stub.yaml` in the worked example now includes `category: tui-terminal`.
- **Undocumented stub.yaml fields** — `install_default`, `installed_as`, `note`, `install_claude`, `install_npm` are now documented in CLAUDE.md and allowed-listed in `stub.yaml field validation` test.

### Changed

- **`readStubs()`** — removed SKILL.md fallback for category (dead code after Q2 migration); now reads category directly from stub.yaml. Added `tier` field to returned stub objects.
- **`test/stubs.test.js`** — added `stub.yaml field validation` suite (142 tests); unknown fields now fail CI immediately.
- **`test/cli.test.js`** — 28 → 40 tests; added source-pattern coverage for `--json` and `doctor`, and integration tests for `--essentials`, `--all`, `--category` + `--dry-run`, `--list --json`, and `doctor`.
- **README Skills section** — regenerated from `scripts/generate-readme-table.mjs`; now stays in sync via CI check.
- **CLAUDE.md** — test count updated to 2401; stub.yaml fields section complete.

## [2.2.0] — 2026-05-23

### Added

- **CLI: `--help` / `-h` flag** — prints usage, all flags, examples, and valid categories. Running `npx design-agent-skills --help` now works correctly.
- **CLI: `--list` command** — shows all categories with per-category skill counts. `npx design-agent-skills --list` or `npx design-agent-skills list`.
- **CLI: `--dry-run` flag** — previews what would be installed (any profile/category) without making changes. Composable: `--picks --dry-run`, `--category figma-code --dry-run`.
- **CI: `test.yml` workflow** — PR gate on every push/PR to main. Runs the full test suite and validates that the README skill count matches the actual catalogue.
- **CI: `upstream-check.yml` workflow** — weekly scheduled check (Monday 09:00 UTC) that fetches all `type:skill` upstream URLs via GitHub API and fails on 404/451. Runnable manually via `workflow_dispatch`.
- **Dependabot** — weekly GitHub Actions version updates (`.github/dependabot.yml`).
- **PR template** — `.github/PULL_REQUEST_TEMPLATE.md` with add-a-skill and bug-fix checklists.
- **`scripts/sync-categories.mjs`** — one-time migration: writes `category:` from SKILL.md `das:` block into each `stub.yaml`. Run with `--dry-run` to preview.
- **`scripts/rank-audit.mjs`** — shows rank distribution (R1/R2/R3) by category; flags categories with no rank-1 entry.
- **`scripts/generate-readme-table.mjs`** — generates the `## Skills` section of README from stub data. Run with `--check` to diff against current README.
- **19 VALID_CATEGORIES** — added `motion-animation`, `design-engineering`, `design-research` to both `bin/cli.mjs` and `test/stubs.test.js`.

### Fixed

- **README skill count** — corrected from 142 to 136 (routers are not user-facing skills and were incorrectly included).
- **`isInstall` detection** — flags passed as first arg (`--picks`, `--category`) no longer fall through to `npx skills` delegation; correctly treated as install commands.
- **Publish gate: VERSION sync check** — `publish.yml` now verifies `VERSION` matches `package.json` before `npm publish`.
- **CLAUDE.md** — updated test count (1580 → 2252), category table (16 → 19 entries), and removed hardcoded count from test file description.
- **Stub category migration** — all 136 non-router `stub.yaml` files now carry an explicit `category:` field (was read-only from SKILL.md).

### Changed

- **`test.yml`** — replaced the inline duplicate-trigger script (covered by `npm test`) with a README count validation step.
- **`test/cli.test.js`** — expanded from 17 to 28 tests: source-pattern coverage for all new flags + 6 integration tests that spawn the real CLI binary.

## [2.1.2] — 2026-05-23

### Fixed

- **Category TUI** — all categories showed 0 skills and installs returned "No skills match". Root cause: `readStubs()` read `category` from `stub.yaml`, but all 142 stubs store category in `SKILL.md` frontmatter under `das.category`. CLI now falls back to SKILL.md when `stub.yaml` has no `category` field.
- **CI** — npm OIDC Trusted Publishing failed with misleading E404 because Node 20 ships npm v10, which doesn't implement the OIDC handshake. Switched to Node 24 (npm v11).

---

## [2.1.1] — 2026-05-23

### Fixed

- **All stubs** — stub decision trees now tell the agent to surface `! npx skills add …` as a chat message when auto-install is blocked (Claude Code auto-mode). Includes scope guidance: add `-g` for global install or omit for project-only. Pattern A stubs (scope-detection format) already handled scope correctly; this fixes B/C/D patterns.

---

## [2.1.0] — 2026-05-23

### Changed

- **`bin/cli.mjs`** — replaced numbered text prompts with a clack-style arrow-key TUI. `◇`/`◆`/`●`/`○` symbols, `↑↓` navigation, `ENTER` to confirm, `Q`/`Ctrl-C` to quit. Category sub-prompt shows per-category skill counts. Install output uses `✓`/`✗` per skill with elapsed time. Zero new dependencies — pure Node.js raw mode + ANSI escape codes.

---

## [2.0.0] — 2026-05-23

### Added

- **Install profiles** — `--picks` (18 skills), `--essentials` (~77 skills), `--all` (142, default). Interactive prompt when no flag is given.
- **Category filter** — `--category <name>` installs all skills in a specific domain; composable with any profile (`--picks --category accessibility`)
- **`rank` field in stub.yaml** — required on all non-router stubs: `1` = Picks, `2` = Essentials, `3` = Extended. Enforced by test suite.
- **`★` markers in README** — 18 Picks-tier skills marked in the skills table.
- **`.npmignore`** — excludes `test/`, `docs/`, `.claude/`, `CLAUDE.md`, `CHANGELOG.md` from the published package.

### Changed

- **`bin/cli.mjs`** — fully rewritten: profile selection prompt, `--picks` / `--essentials` / `--all` / `--category` flags, per-skill install loop for filtered installs, batch install preserved for `--all`.
- **`test/stubs.test.js`** — added `rank` validation: non-router stubs must have `rank` of `1`, `2`, or `3` (1674 → 1958 tests).
- **`.gitignore`** — added `docs/plans/` and `node_modules/`.
- **`CLAUDE.md`** — documented `rank` field, rank assignment criteria, `--category` flag; updated checklist and common mistakes.

### Breaking

- All non-router `stub.yaml` files now require a `rank` field. Any fork that adds stubs without `rank` will fail `npm test`.

---

## [1.9.0] — 2026-05-23

### Added

- **`product-position`** — B2B SaaS positioning and messaging advisor: positioning docs, messaging hierarchy, competitive framing, strategic narratives — Dunford, JTBD, Raskin, Lochhead frameworks (`firatcand/founder-skills`)
- **`lenny-skills`** — 86 PM and product design skills from Lenny Rachitsky's framework: behavioral product design, conducting interviews, designing surveys, running design reviews, user onboarding, growth loops, design systems (945 ★) (`RefoundAI/lenny-skills`)

### Changed

- **`design-catalogue` + `content-catalogue` routers** — Added product-position and lenny-skills to Product & PM section; 2 new routing guide entries

Catalogue grows from 140 → 142 skills.

---

## [1.8.0] — 2026-05-23

### Added

- **`user-research-cookiy`** — End-to-end user research: study planning, AI-moderated interviews, survey design, transcript synthesis, research reports (141 ★) (`cookiy-ai/user-research-skill`)
- **`interaction-design`** — IxD principles, component state design, micro-interaction timing, affordances, task flows — 6 Norman + 19 Tognazzini principles (`rastian/interaction-design-skills`)
- **`format-storybook`** — Storybook story formatting: file structure, template composition, controls, Chromatic visual regression, CSF patterns (`mikemai2awesome/agent-skills`)
- **`design-sprint`** — Coding-agent design sprint: research codebase → design feature → decompose into parent + sub-issues with dependencies (`aoshimash/skills`)
- **`dark-pattern-audit`** — Static audit of codebase + copy for deceptive dark patterns — confidence-graded, source-located findings across pricing, consent, subscriptions, CTAs (`SidKH/skills`)

### Changed

- **`design-catalogue`** — Added user-research-cookiy (new Design Research section), design-sprint (Product & PM), dark-pattern-audit (Accessibility), interaction-design + format-storybook (Design Engineering); 5 new routing guide entries
- **`content-catalogue`** — New "Design Research" section with user-research-cookiy; design-sprint added to PM section; new triggers: "user research skills", "design research skills", "design sprint skills"
- **`design-engineering-catalogue`** — Added interaction-design and format-storybook to Design Engineering table
- **`accessibility-catalogue`** — Added dark-pattern-audit to Accessibility & Quality table

Catalogue grows from 135 → 140 skills.

---

## [1.7.0] — 2026-05-22

### Added

- **`textual-tui-skill`** — Textual (Python) deep-dive: 40+ widgets, TCSS styling, reactive attrs, background workers, Pilot API testing, 10 common pitfalls (`aperepel/textual-tui-skill`)
- **`CLAUDE.md`** — Contributor guide: evaluation criteria, stub.yaml/SKILL.md format, router update checklist, versioning, category reference, common mistakes

### Changed

- **`design-catalogue` + `content-catalogue` routers** — Added textual-tui-skill to TUI & Terminal Design section

Catalogue grows from 134 → 135 skills.

---

## [1.6.0] — 2026-05-22

### Added

- **`ux-writing-skill`** — Systematic UX writing: microcopy, button labels, error messages, empty states, form copy, a11y writing, voice/tone framework. v1.6.0 (`content-designer/ux-writing-skill`, 85 ★)
- **`copywriting-skill`** — 5-skill product copywriting toolkit: web copy, SEO copy, social copy, French copy, tone-of-voice generator; anti-AI-pattern layer (`judicael-s/Copywriting-skill`)
- **`humanize-text`** — Scores and rewrites text across 7 AI-pattern dimensions (AI vocabulary, content inflation, UX copy quality…); works on raw text, Figma URLs, and screenshots (`gregorymm/humanize-text`)

### Changed

- **`content-catalogue` router** — Added "Content Design & Copy" section routing to new skills; extended description and triggers to include UX writing, copywriting, microcopy, and content design

Catalogue grows from 131 → 134 skills.

---

## [1.5.0] — 2026-05-22

### Added

- **`material-3-skill`** — Material Design 3 / Material You for Jetpack Compose (primary) and Flutter (secondary); dynamic color, tonal surfaces, 30+ components, 10-category MD3 compliance audit (`hamen/material-3-skill`)
- **`styleseed`** — Design engine with 69 brand-agnostic rules, 60+ interchangeable brand skins (Toss, Stripe, Linear, Vercel, Notion…), 13 slash commands incl. `/ss-tokens`; Tailwind v4 + Radix UI (`bitjaru/styleseed`)
- **`awesome-design-skills`** — Pointer to bergside's 67-skill aesthetic registry (glassmorphism, brutalism, claymorphism, neumorphism, editorial, bento, riso…) distributed via `npx typeui.sh pull <slug>`

Catalogue grows from 128 → 131 skills.

---

## [1.4.2] — 2026-05-22

### Fixed

- **bin entry** — renamed `bin/cli.js` → `bin/cli.mjs` so npm publish retains the bin entry in ESM packages (was silently stripped under `"type": "module"`)

---

## [1.4.1] — 2026-05-22

### Fixed

- **ESM conversion** — converted `bin/cli.js` from CommonJS `require()` to ESM `import` to match `"type": "module"` package setting

---

## [1.4.0] — 2026-05-22

### Added

- **Test suite** — 1510 tests across 6 suites using `node:test` (zero dependencies):
  - `test/stubs.test.js` — file presence, stub.yaml validity (type, tier), SKILL.md frontmatter (name, description, triggers), type:skill upgrade commands use `skills add` not curl, catalogue-level invariants (6 routers, no duplicate triggers)
  - `test/cli.test.js` — bin/cli.js exists, is executable, references correct package and delegates to skills CLI
- **`npm test`** script added to package.json
- **`"type": "module"`** — package is now ESM
- **Engine bumped** to `>=18` (required for `node:test`)

---

## [1.3.0] — 2026-05-22

### Changed

- **Primary install path** — `npx skills add podo/design-agent-skills [-g]` replaces custom install.sh. Integrates with the [skills CLI ecosystem](https://github.com/vercel-labs/skills) and its 33+ supported agents.
- **Two-tier model (Option C)** — catalogue now has explicit tiers:
  - **Tier 1 — Routing layer** (6 domain catalogues): `type: router` in stub.yaml; permanently owned by this repo; `skills update` always reaches them.
  - **Tier 2 — Implementation pointers** (122 skills): upgrade on first use via `skills add owner/repo --skill <name> [-g]`; ownership transfers to upstream post-upgrade.
- **Upgrade path for type:skill pointers** — all 47 `type: skill` SKILL.md files rewritten: curl commands replaced with `skills add owner/repo --skill <name>` + scope detection (checks `~/.agents/skills/<name>` vs `.agents/skills/<name>` to select `-g` flag).
- **Canonical install path** — full skills now land at `~/.agents/skills/<name>/` (global) or `.agents/skills/<name>/` (project) — the standard `skills` CLI canonical location. Previous `~/.design-agent-skills/` path retired.
- **bin/cli.js** — rewritten as thin wrapper around `npx skills add podo/design-agent-skills`; scope TUI passes `-g` flag; `update`/`remove`/`list` delegated to `skills` CLI directly.
- **README** — install section, commands, how it works, pointer types table, supply chain all updated to reflect new architecture.

---

## [1.2.0] — 2026-05-22

### Added

- **npm package** — `npx design-agent-skills` now works as the primary install path. On first run: clones to `~/.design-agent-skills`. On subsequent runs: pulls latest, then installs.
- **5 domain catalogue routers** — `motion-catalogue`, `figma-catalogue`, `accessibility-catalogue`, `design-engineering-catalogue`, `content-catalogue`. Route by domain before reaching implementation skills.
- **`remove` command** — `install.sh remove <skill>` unlinks a specific skill from all detected agents. `remove --all` unlinks everything.
- **`doctor` command** — detects exact trigger collisions, substring overlaps (`--substr`), orphaned symlinks, and relocated installs.
- **`update --dry-run` / `--frozen`** — preview changes without applying; warn on upstream drift vs lockfile.
- **`lock` command** — generates `design-agent-skills.lock` (SHA256 of every installed skill).
- **Tier classification** — all 128 skills classified as `official` (28), `community` (35), or `experimental` (60). Experimental excluded by default; opt in with `--include-experimental`.
- **`--scope=project`** — link skills to project-level `.claude/skills/` instead of `~`. Warns when user-scope-only agents (codex, droid) are detected but skipped.
- **`installed_as` field** — multi-skill packages (expo-skills: 15 skills, software-mansion-skills: 5 skills, and others) now declare the exact skill names they install, enabling partial-install detection.
- **Symlink fragility detection** — `doctor` reports `BROKEN` (target missing) and `RELOCATED` (target outside current install dir) with recovery instructions.

### Fixed

- `"frontend design"` trigger on `anthropics-skills` renamed to `"Anthropic frontend design"` — previously bled into `microsoft-skills` `"frontend design review"`.
- `"flow field"` trigger on `algorithmic-art` renamed to `"flow field art"` — previously bled into `p5js-hermes` `"flow field p5"`.
- 10 exact trigger collisions across the catalogue resolved.

### Changed

- README rewritten: stubs framing replaced with skill pointer language; domain catalogues documented; trigger routing and overlap map added; supply chain position documented.

---

## [1.1.0] — 2026-05-22

### Added

62 new skill stubs discovered via deep research across GitHub, X, and community sources.

#### Design Engineering
- `frontend-design` — 8 aesthetic anchors (Brutalist, Nordic, Cyberpunk, Vaporwave…) with locked CSS tokens per theme (Ilm-Alan)
- `huashu-design` — Magazine-grade typography, animated prototypes, 20 design philosophies, MP4 export (alchaincyf)
- `brand-design-md` — Fetches exact design tokens for 62 world-class brands at runtime (zephyrwang6)
- `ai-graphic-design-skill` — Maps 15 AI tools to design scenarios + 2025-26 Creative Director roadmap (designrique)
- `logo-designer-skill` — Brand interview → 3-5 SVG concepts → PNG export 16px–2048px (neonwatty)
- `distinctive-frontend` — 4 themed design systems with pre-configured type pairings and staggered animations (Koomook)
- `design-for-ai` — CHECKER (7-category audit) + APPLIER (6-phase creation) dual-mode plugin (ryanthedev)

#### Motion & Animation
- `motion-design-skill` — Official LottieFiles: timing, easing, choreography, Disney 12 principles for UI
- `gsap-skills` — Official GSAP: 8 skills covering core, timeline, ScrollTrigger, Flip, Draggable, SplitText, React, perf
- `framer-motion-skills` — 6 Framer Motion skills: core, Next.js, variants, scroll, gestures, layout (C-Jeril)
- `animate-skill` — Emil-inspired Next.js/React patterns: hover, toast, text reveal, modals (delphi-ai)
- `animate-css-skill` — Animate.css v4 + scroll triggers + RTL + prefers-reduced-motion (msrbuilds)
- `css-animation-skill` — Scrapes live app design language, interviews, produces standalone animation file (neonwatty)
- `wiggle-claude-skill` — Animates SVG logos → Lottie JSON → GIF + MP4 (talknerdytome-labs)
- `claudedesignskills` — 22-skill bundle: Three.js, GSAP, R3F, Framer, Babylon, A-Frame, PixiJS, Rive, Lottie (freshtechbro)
- `hyperframes` — "Write HTML → render video": 11 skills for GSAP/CSS/Lottie/Three.js + TTS media (HeyGen)

#### Interaction & Polish
- `neo-user-journey` — UX journey mapping + Playwright testing + 50+ patterns + Nielsen scoring (Cornjebus)
- `simota-agent-skills` — 15 design sub-skills: Vision, Muse, Frame (Figma bridge), Pixel, Clay, Dot, Sketch (simota)
- `design-auditor` — 19-category audit: typography, dark mode, RTL, dark patterns, Nielsen; 0-100 score (Ashutos1997)

#### Visual, Components & Color
- `design-tokens-skill` — W3C DTCG token spec: OKLCH, references/aliasing, Terrazzo, Figma exports (ilikescience)
- `google-fonts-skill` — 1,923 Google Fonts with mood tags + 73 pairings + CSS vars + Tailwind config (sliday)
- `mobile-app-design` — iOS HIG + Android MD3 + RN best practices — 26K words (awesome-skills)
- `mobile-app-ui-design` — Professional mobile UI: intentional, smooth, alive interfaces (ceorkm)
- `sleek-design-mobile-apps` — Sleek platform: design screens, projects, assets via natural language (sleekdotdesign)

#### Accessibility & Quality
- `mastepanoski-skills` — 6 audit skills: ux-audit-rethink, Nielsen, WCAG POUR, Don Norman, cognitive walkthrough (mastepanoski)
- `wcag-ai-skill` — WCAG 2.2 practical guidance for design, frontend, QA, remediation, conformance (Raze-Systems)
- `accessibility-agents` — 25 specialist a11y agents: 9 web code, 6 document (Office/PDF), markdown auditors (Community-Access)

#### Design Review & Creative Direction
- `ux-ui-mastery` — 19-skill suite: cognitive psych, spatial UX, ambient/zero UI, iOS 26 Liquid Glass, WCAG 3.0 (phazurlabs)
- `designer-skills` — 91 skills, 9 plugins, 28 commands: design research, systems, ux-strategy, critique (Owl-Listener)
- `design-with-claude` — 38 design specialist slash commands: dashboards, b2b SaaS, healthcare UX, data viz (imsaif)
- `ux-designer-skill` — Synthesizes 19 authoritative UX sources (NNG, Laws of UX) with 2026 best practices (szilu)
- `wondelai-skills` — Skills from Refactoring UI, The Design of Everyday Things, Sprint, Lean UX, Inspired (wondelai)

#### Figma & Design-to-Code
- `claude2figma` — 4 skills enforcing design system compliance with token binding verification (senlindesign)
- `work-with-design-systems` — Inspect (WCAG audit, scoring) + Build (6-phase, variable bindings) dual-mode (natdexterra)
- `figma-variables-tokens-generator` — Questionnaire → W3C token ZIP + Figma plugin for import (Shanmus4)
- `figma-skill` — Figma API + Community resources → design tokens → 7 frameworks (nafiurrahmanniloy)
- `extract-design-system` — Reverse-engineers tokens from any live website → tokens.json + tokens.css (arvindrk)

#### Official Platform Suites
- `software-mansion-skills` — Official Software Mansion: React Native animations, gestures, SVG, on-device AI
- `callstack-agent-skills` — Official Callstack: RN best practices, GitHub workflows, build artifacts, upgrade
- `expo-skills` — Official Expo: Expo projects + EAS, fine-tuned by Expo team

#### Diagrams & Wireframing
- `wireframe-skill` — NL → wireframe JSON + interactive HTML with drag/drop, undo/redo (yhassy)
- `claude-wireframe-skill` — 5 UX approaches as interactive prototypes, B&W first then color (Magdoub)

#### Data Visualization & Charts
- `claud3` — D3 v7 + Tufte principles: 80+ chart types, dark theme, annotations, responsive (dtran320)
- `data-analysis-skill` — Multi-expert parallel analysis → HTML reports + PowerPoint export (dongzhang84)

#### 3D, Creative & Media
- `webgpu-claude-skill` — Three.js TSL, node materials, GPU compute, WGSL — r183+ (dgreenheck)
- `threejs-ecs-ts` — Three.js + Entity Component Systems + TypeScript (Nice-Wolf-Studio)
- `threejs-claude-skill-package` — 24 skills: WebGL, WebGPU, R3F, physics, IFC/BIM (OpenAEC Foundation)
- `generative-media-skills` — 41 workflows: Midjourney v7, Flux Kontext, Kling 3.0, Veo3, Suno audio (SamurAIGPT)
- `open-design` — 31 skills + 71 brand design systems, local-first Claude Design alternative (nexu-io)
- `superdesign-skill` — Infinite-canvas ideation: brand extraction, design drafts, IDE-native (superdesigndev)

#### Presentations
- `revealjs-skill` — Reveal.js: themes, Chart.js, speaker notes, PDF export (ryanbbrown)
- `marp-slides` — MARP + 22 example decks, SVG charts, dashboard components (robonuggets)
- `slidev-skill` — Official Slidev: developer presentations in Markdown with Vue + animations
- `cc-slidev` — Slidev plugin with evidence-based design guardrails for tech talks (rhuss)
- `marp-slide-quality` — SlideGauge scoring: overflow, contrast, density checks before render (nibzard)

#### Product & PM
- `pm-skills` — 63 skills: Triple Diamond, 30 phases, Design Sprint, Foundation Sprint (product-on-purpose)
- `claude-pm-skills` — Product thinking, discovery, prioritization, launch (pratikshadake)

#### Email Design *(new category)*
- `email-html-mjml` — MJML 4.x → cross-client HTML email, WCAG 2.1 AA, Outlook-safe (framix-team)

#### TUI & Terminal Design *(new category)*
- `tui-design-skill` — Terminal UI design for Bubble Tea (Go), Ratatui (Rust), Textual (Python), Ink (TS) (gfargo)

#### Apple / iOS 26 *(extends existing Apple HIG)*
- `liquid-glass-skill` — .glassEffect(), GlassEffectContainer, iOS 26 migration (haider-nawaz)
- `swiftui-claude-skills` — WWDC 2025 verified, iOS 26.4 RC, SwiftUI patterns (199-biotechnologies)

---

## [1.0.0] — 2026-05-22

### Added

Initial release with 62 skill stubs across 14 categories.

#### Design Engineering
- `taste-skill`, `impeccable`, `ui-craft`, `emilkowalski-skill`, `make-interfaces-better`

#### Motion & Animation
- `algorithmic-art`, `shader-dev`, `p5js-hermes`, `remotion`

#### Interaction & Polish
- `taste-design-stitch`, `design-lab`, `interface-design-dammyjay`, `bencium-ux-designer`

#### Visual, Components & Color
- `color-expert`, `baseline-ui`, `shadcn-ui`, `ui-ux-pro-max`, `platform-design-skills`, `apple-hig-skills`, `hig-doctor`, `swiftui-patterns`, `ink-google`

#### Accessibility & Quality
- `fixing-accessibility`, `fixing-motion-performance`, `wcag-audit-patterns`, `addyosmani-quality`, `cloudflare-web-perf`, `react-doctor`

#### Design Review & Creative Direction
- `creative-director`, `design-brief`, `design-consultation`, `design-review-garrytan`, `plan-design-review`, `design-html`, `digidai-pm`

#### Figma & Design-to-Code
- `figma-official-skills`, `openai-skills`, `google-stitch-skills`, `extract-design-md`

#### Official Platform Suites
- `anthropics-skills`, `vercel-skills`, `microsoft-skills`, `composio-artifacts`

#### Diagrams & Wireframing
- `excalidraw-diagram`, `hand-drawn-diagrams`, `excalidraw-agents365`, `wireframer`, `softaworks-agent-toolkit`, `nimbalyst-skills`

#### Data Visualization & Charts
- `antvis-chart-skills`, `markdown-viewer-skills`, `d3js-skill`, `data-viz-agent`

#### 3D, Creative & Media
- `cloudai-threejs`, `fal-ai-skills`

#### Presentations
- `nanobanan-ppt`, `guizang-ppt`, `frontend-slides`

#### Product & PM
- `deanpeters-pm-skills`, `phuryn-pm-skills`, `coreyhaines-marketing`

#### Meta
- `design-catalogue`
