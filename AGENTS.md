# AGENTS.md

Guidance for AI coding agents working in this repository. Verified against `main` at
commit `a0efcd6` (2026-11-29). Keep this file in step with the repo: if you change CI,
the screenshot script's interface, or the skill's layout, update the matching section.

## 1. What this project is

`shawn-0106t/skills` — a personal collection of **Agent Skills** for `SKILL.md`-compatible
coding agents (Claude Code, Kimi Code, and others). A skill is a self-contained directory
whose `SKILL.md` (YAML frontmatter + instructions) an agent reads on demand; optional
`references/`, `scripts/`, `assets/`, and `evals/` folders support it.

The repo contains exactly one skill: **`rationalism-design`**, a single-page web design
playbook. Its stated belief is "modern is not one fixed look — it is the inevitable form
of the specific content". It ships a gated design workflow, eight case files, an AI-default
anti-pattern list, a pre-delivery checklist, chart and icon grammars, a section-rail
component spec, and a bundled 105-glyph icon library.

What it is **not**: there is no application, no package manifest (`package.json`,
`pyproject.toml`, `Cargo.toml`, lockfiles — none exist), no dependency install, no build
pipeline, no release artifacts, and no tags. The only executable code is
`rationalism-design/scripts/headless-shot.sh`. The skill's product is a single
self-contained HTML file that the *agent* writes; this repo supplies the rules, not a
generator.

Distribution is copy-based: users copy the skill folder into their agent's skills
directory (`~/.claude/skills/`, `~/.kimi-code/skills/`) and reload. Nothing is published
to a registry.

Composition: ~2.5 MB total — 105 SVG icons, 4 PNG screenshots, 3 demo HTML pages,
1 shell script, 2 GitHub config files, and Markdown for everything else.

License: MIT © 2026 Shawn Qi, **except** `rationalism-design/assets/icons/`, which is a
Moonshot AI icon set (all rights reserved) — see `NOTICE.md`.

## 2. Repository layout

```
.
├── README.md, README.zh-CN.md      # bilingual pair; mirrors of each other
├── LICENSE, NOTICE.md              # NOTICE carries the icon-library carve-out
├── .github/workflows/ci.yml        # two jobs: gitleaks (full history), shellcheck
├── .github/dependabot.yml          # weekly grouped GitHub Actions bumps
├── .gitignore                      # secret patterns + OS/editor/local byproducts
├── demo/                           # before/after exhibit embedded in both READMEs
│   ├── before.html                 # same README content, default agent output
│   ├── after.html                  # same content, skill applied
│   ├── after-side-nav.html         # after.html + section-rail component
│   └── *.png                       # 4 screenshots; before-after.png is the hero
└── rationalism-design/             # the skill (directory name == frontmatter name)
    ├── SKILL.md                    # entry point: disciplines, workflow, case table
    ├── scripts/headless-shot.sh    # the one executable (tracked mode 100755)
    ├── references/                 # 8 case files + 5 cross-cutting grammars
    ├── evals/evals.json            # 3 trigger/quality prompts (manual, not in CI)
    └── assets/icons/               # 105 fill-style glyphs + README index
```

Case files: `case-anthropic-editorial`, `case-claude-code-rationalism`,
`case-claude-duet`, `case-kimi-brand-visual-infra`, `case-kimi-chat-app`,
`case-kimi-platform-mono-docs`, `case-porsche-dark-spec`, `case-quota-tray-panel`.
Cross-cutting grammars: `anti-patterns`, `chart-colors`, `checklist`, `icons`,
`nav-section-rail`.

## 3. Runtime architecture

- **Trigger surface.** The agent matches a request against the frontmatter `description`
  in `SKILL.md`. That one long line is the whole trigger: it names the deliverable types
  (HTML page, report, dashboard, landing page, side panel, data-driven page), the
  complaint phrasings ("too generic", "too templated", "too AI-flavored"), reference-site
  requests, and what the skill contains. Scope changes start here.
- **Progressive disclosure.** `SKILL.md` stays short (91 lines): scope boundary → five
  core disciplines → six-step workflow → case-library table (`Style | When to use | File`).
  Depth lives in `references/` and is loaded only when its table row applies. Do not inline
  case detail into `SKILL.md`; add a reference file and a table row.
- **Paths.** `SKILL.md` cites `references/<file>.md` and runs the helper as
  `<skill-dir>/scripts/headless-shot.sh` (the agent's cwd is not the skill directory).
  Reference files name siblings as inline code, e.g. `case-claude-code-rationalism.md`,
  rather than as links; only in-page navigation uses `[text](#anchor)`. The icon library is
  addressed as `../assets/icons/`.
- **Execution.** Nothing runs except the screenshot helper, which the agent calls with bash.
  The design output is plain HTML/CSS/JS written by the agent — no framework, no build.

## 4. Build, test, run

No build, no install, no package manager.

CI (`.github/workflows/ci.yml`) runs on push to `main`, on every PR, and on manual
dispatch, with `contents: read`. It has exactly two jobs:

| Job | Gate | Notes |
|---|---|---|
| `gitleaks (full history)` | any finding | Installs pinned **8.29.1**, then `gitleaks detect --source . --log-opts=--all --redact --no-banner --exit-code=1`; requires `fetch-depth: 0` |
| `shellcheck` | severity `warning` or worse | `git ls-files '*.sh'` → `mapfile` → `shellcheck -S warning`; ShellCheck is preinstalled on the Ubuntu runner, so any tracked `*.sh` is automatically gated |

Local equivalents before proposing a change:

```bash
git ls-files -z '*.sh' | xargs -0 shellcheck -S warning
gitleaks detect --source . --log-opts=--all --redact --no-banner   # needs gitleaks 8.29.1
bash rationalism-design/scripts/headless-shot.sh demo/after.html /tmp/after.png 1280 2400
```

There is no Markdown lint and no link checker — broken links and stale tables are caught
by review, not by CI.

**Testing strategy.** No test framework and no automated assertion over skill content.
Three substitutes, in order of value:

1. **Run the skill.** Copy `rationalism-design/` into `~/.claude/skills/` or
   `~/.kimi-code/skills/`, reload the agent, and execute the three prompts in
   `evals/evals.json`. Check that the output picks the intended case and honors its rules.
2. **Screenshot the agent's output** with `headless-shot.sh` — first screen (~800 px
   tall), full length, narrow viewport — and inspect it with your own eyes. Inside the
   skill this check is mandatory, not optional.
3. **CI**, for the only two things that regress mechanically here: leaked secrets and
   broken shell.

**Screenshot helper interface** (`rationalism-design/scripts/headless-shot.sh`):

```
headless-shot.sh <page.html> <out.png> [width=1280] [height=800]
```

`set -euo pipefail`; rejects non-integer dimensions; refuses a missing page. Browser
detection order: `$HEADLESS_BROWSER` override → Chromium-family on `PATH` (Chrome, Edge,
Chromium, Brave, Vivaldi, Opera) → Chromium-family well-known install paths (Windows via
`ProgramFiles` / `ProgramFiles(x86)` / `LOCALAPPDATA`, macOS `/Applications` and
`~/Applications`) → Firefox → Firefox install paths. When nothing is found it exits 1 and
lists every path searched. Chromium gets `--headless --disable-gpu --hide-scrollbars
--no-sandbox --virtual-time-budget=5000 --user-data-dir=<tmp>`; Firefox gets `--headless
-profile <tmp>` and no virtual-time budget. Windows paths are converted with `cygpath`,
so the script runs from Git Bash / MSYS; under native Linux/macOS it falls back to `PATH`
names and the `/Applications` locations.

## 5. Language, formatting, and code style

**Language.** English is the source language for `SKILL.md`, `references/`, script
comments, demo copy, CI comments, and `NOTICE.md`. Chinese appears where the subject is
Chinese-language material: the mirrored `README.zh-CN.md` and its `中文` switcher label;
quoted UI strings and trigger phrases in the Kimi case files (for example the homepage
trigger `参考 kimi.com 应用界面`); category labels in `assets/icons/README.md` (e.g.
`Actions (编辑与操作)`); the `月之暗面` company name in licensing text; one CJK line-break
example each in `SKILL.md` and `anti-patterns.md`; and the eval prompts with their expected
outputs.

**Prose.** Imperative, rationale-first: state the rule, then why it holds ("Decoration
either encodes information or gets deleted"). Headings are short Title Case noun phrases
(`## When to Use`, `## Key Components`, `## Anti-Examples`), with a few lowercase second
words (`## Dark mode`). Em dashes carry the explanation; backticks mark identifiers, hex
values, CSS properties, and paths. Rules are numbered with a bolded lede. Grammar files
(`chart-colors.md`, `icons.md`) wrap prose near 100 columns; case files keep each rule on
one long line and push measurements into tables. Checklists use `- [ ]` with one assertable
claim per line. Every claim should carry either a reason or a measurement — unbacked
assertion is what this repo exists to reject.

**Markdown tables.** Color tables have three columns (role / hex / usage); component
tables use (token / measured value / role).

**Demo HTML.** 2-space indent; section comments in CSS (`/* ---- hero ---- */`) and HTML
(`<!-- 06 Install -->`); semantic markup; zero external requests of any kind. The two
`after*` pages declare every token as a custom property in `:root` and open with a CSS
header comment stating the design system, the declared accent roles, the unit strategy
(rem for text, px for hairlines/chips/focus rings), and any case-level brand decision —
keep that comment true when editing the CSS. JavaScript only where interaction demands it:
`after-side-nav.html` carries one small `IntersectionObserver` scroll-spy, `after.html`
carries none.

**Shell.** POSIX-safe bash with `set -euo pipefail`, small `log()` / `die()` helpers (the
latter writes to stderr), quoted expansions, `${arr[@]+"${arr[@]}"}` style guards for empty
arrays, and no GNU-only flags beyond what `ubuntu-latest` and Git Bash both provide. Treat
`shellcheck -S warning` as a hard gate.

## 6. Editing rules specific to this repo

**Frontmatter.** `name: rationalism-design` must equal the directory name. `description`
is a single long line and is the trigger. Changing scope means changing that line, then
both READMEs, which restate the same scope in prose.

**Changing or adding a case touches four places**, exactly as the `sync` commits do:

1. the case file in `references/`,
2. the case-library table row in `SKILL.md`,
3. the case table **and** the directory tree in `README.md`,
4. the same two spots in `README.zh-CN.md`.

**Case-file template.** Open with `# Case: <source> — <Style Name>`, then a header
paragraph containing `Source:` (URL or local artifact, distillation date, tools and
viewport used, what was re-verified and when) and `Temperament:`. Then these sections, in
whatever order the case needs (most files use all of them): `## When to Use`,
`## Three Inviolable Rules`, `## Colors`, `## Type Scale`, `## Layout Concept`,
`## Signature Element`, `## Key Components`, `## Acceptance Checklist`,
`## Anti-Examples`. Case-specific sections (`## Spacing`, `## Radius`, `## Shadows`,
`## Dark mode`, `## File Surfaces`, `## Motion`) are inserted where the measured system
needs them. `case-claude-code-rationalism.md` is the fullest example;
`case-porsche-dark-spec.md` is the shortest.

**Claim labels — the most important editorial rule.** Every value is either *measured*
(probed from the live site or the shipped artifact) or a *case stance* (a deliberate
simplification or deviation). Never present a stance as a measurement, and never let a
reader infer that a stance was probed. Counts (×N occurrences) are **version-locked** to a
dated pass or a CSS md5 — cite the version alongside the count, and prefer durable values
and relative orders over counts.

**Re-verification.** Case headers carry their verification dates. Work that re-measures a
live site lands as `rationalism-design: sync YYYY-MM-DD — <what changed, what was retired>`.
When a claim goes stale, retire it explicitly instead of silently editing it.

**Eval format.** `evals/evals.json` is an object with `skill_name` plus an `evals` array
of `{id, prompt, expected_output, files}` entries — three of them today. Prompts are
realistic Chinese briefs; `expected_output` names the case that must be selected and the
invariants that must survive — and, for confusable pairs, the case that must *not* be
selected (Anthropic editorial vs Claude Code; the 400 px tray panel vs a generic
dashboard). `files` is empty; there are no fixtures.

**Commit messages.** Prefix with the area touched, as recent history does:
`rationalism-design:` (skill content), `ci:`, `repo:`, `README:`, `add demo:`. One logical
change per commit. Sync commits state what changed and what was retired.

## 7. Design rules the skill enforces

Any demo, example, or documentation change must stay consistent with these — they are the
playbook's contract, and a doc that contradicts them teaches the wrong thing.

- **Deliverable:** one HTML file, zero external dependencies (no web fonts, CDN images,
  icon libraries); icons are inline SVG only.
- **Typography:** system sans first (`system-ui` stack); numerals use
  `font-variant-numeric: tabular-nums` instead of a font switch; mono is reserved for code,
  raw identifiers, logs, terminal excerpts, or a documented case-level exception. rem for
  text-heavy pages, px for tool/dashboard UI; hairlines always px.
- **Color and shape:** exactly one accent family, with roles declared in the design plan
  before building; one radius strategy site-wide; no large-area accent fills (backgrounds
  at 10–25% tint at most). Charts are sequential by default, ≤5 categorical hues, never
  red paired with green, grayscale-distinguishable.
- **CJK headlines:** break long Chinese headlines into `display:inline-block` semantic
  chunks so no orphan character wraps alone.
- **Motion and accessibility:** one choreographed sequence plus a `prefers-reduced-motion`
  fallback; animations are progressive enhancement (everything visible if they never run).
  Body text ≥4.5:1, large text ≥3:1, focus indicator ≥2 px at ≥3:1. Hover, focus, disabled,
  loading, empty, and error states must exist where applicable. Light keyboard, zoom/reflow,
  semantics, 24×24 target-size, and dynamic-status checks.
- **Rejected defaults:** the three AI-default skins (cream + serif display + terracotta;
  near-black + neon accent; newspaper hairlines + dense columns), the 2021 deep-space /
  glow / glass kit, generic SaaS card grids, left-edge color bars, decoration unrelated to
  content, and imported component skins.

## 8. Icon library

`rationalism-design/assets/icons/` is a snapshot of Kimi's product UI icon set
("kimi-widget" set, 105 glyphs, 24×24, fill-style, all `currentColor`), frozen 2026-08;
upstream updates do not flow in — refresh only by re-copying.

Consumption rules (stacked on `references/icons.md`): inline the SVG, never reference the
file at runtime; override or delete the hardcoded `width`/`height` and size via CSS;
`aria-hidden="true"` beside a text label, `aria-label` (or visually hidden text) on
icon-only controls; keep the fill style — do not convert to strokes. Hand-drawn additions
must match the fill style and the 24×24 grid.

The index and category groupings live in `assets/icons/README.md`. When adding or removing
glyphs, update that index and the "105-glyph" references in both READMEs.

## 9. Security and licensing

- **No secrets, ever.** `.gitignore` blocks `.env*`, `*.key`, `*.pem`, `credentials*`,
  `secrets*`; CI scans every commit on every branch with gitleaks. Do not put tokens, keys,
  or personal data into examples, demos, eval prompts, or docs.
- **No machine-specific paths or identities.** Docs and scripts use repo-relative paths,
  `$HOME`, or environment variables. Demo and install snippets may use `~` or `/tmp`.
- **Third-party assets.** The icon set is the only third-party material and is explicitly
  outside the MIT license. Do not relicense it, redistribute it separately, or ship it in a
  product. Any new third-party asset needs an entry in `NOTICE.md` and the asset's own
  README, added in the same change.
- **gitleaks pin.** CI stays on 8.29.1 because 8.30.x has a detection regression (rules load
  but never match, gitleaks#2170). Do not bump it without verifying the fix upstream.
- **CI permissions** stay at `contents: read`; do not widen them for convenience.

## 10. Operational notes and gotchas

- **Keep `fetch-depth: 0` and `--log-opts=--all`** in the gitleaks job. Scanning only the
  push range misses history and leaks introduced through forks or squash merges.
- **Line endings.** The Git index stores LF for all text files (there is no `.gitattributes`),
  while Windows checkouts may materialize CRLF. CI runs the shell script on `ubuntu-latest`:
  never introduce CRLF-dependent behavior or GNU-only syntax.
- **Headless narrow screenshots.** Chromium headless enforces a minimum layout width
  (~534 CSS px, measured); `--window-size` below that produces a crop of a wider layout and
  looks like horizontal overflow. Probe `window.innerWidth` before "fixing" CSS.
- **Firefox fallback has no `--virtual-time-budget`,** so entrance animations can be
  captured mid-flight. Rule out a mid-animation capture before chasing a "missing" element.
- **Keep `headless-shot.sh` executable** (mode `100755`). If you recreate or move it, restore
  the bit; users may invoke it as `bash <skill-dir>/scripts/headless-shot.sh`.
- **Copy-in installation makes paths public API.** Renaming or moving files inside
  `rationalism-design/` breaks existing installs and every cross-reference in `SKILL.md` and
  `references/`. Prefer adding over renaming, and update all references in the same change.
- **No versions, one branch.** `main` is the only branch and there are no tags; "current"
  means whatever `main` points at. Dependabot opens weekly grouped minor/patch PRs for
  GitHub Actions and separate PRs for majors, because a major often means a Node runtime
  migration inside the action.
