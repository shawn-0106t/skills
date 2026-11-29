# skills

**English** | [中文](README.zh-CN.md)

A personal collection of skills for AI coding agents (Claude Code / Kimi Code and other `SKILL.md`-compatible agents).

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## About

Each skill in this repository is a self-contained directory following the Agent Skills format:
a `SKILL.md` entry point (YAML frontmatter + instructions), optionally backed by
`references/` (distilled case files and checklists) and `scripts/` (helper scripts) folders.
Drop a skill folder into your
agent's skills directory and it becomes available to the agent automatically.

## Skills

| Skill | Description |
|---|---|
| [rationalism-design](rationalism-design/) | Design playbook for building distinctive, engineering-rational web pages that reject the "AI default look". |

## rationalism-design

Core belief: **modern is not one fixed look — it is the inevitable form of the specific content**.
Every page needs a reason why only it could look that way.

Use it when a page looks "too generic / too templated / too AI-flavored", or when building or
redesigning an HTML page, report, dashboard, landing page, side panel, or data-driven page.

Scope: this is a single-page aesthetics playbook. Multi-page products additionally need
information architecture, navigation patterns, and full component-state coverage — for those,
defer to platform design systems (Material 3, Fluent 2). Narrow desktop-shell surfaces — tray
panels, 320–480 px side panels, extension popups, editor webviews — stay in scope; see the
Quiet utility panel case for what changes there.

### Demo

Same content, same machine — the only variable is whether the skill is active:

![The same README content as a web page: default agent output (left) vs. with rationalism-design (right)](demo/before-after.png)

Page sources and full-length screenshots live in [`demo/`](demo/).

### What it provides

- **Five core disciplines** — signature elements derived from the content itself, one accent
  color, type scale as personality, subtraction before delivery, semantic line-breaking for
  CJK headlines.
- **A gated workflow** — clarify the style anchor first (it decides palette, type, layout and
  signature), distill reference sites into design systems instead of skin-copying them, and
  pass a plan-level self-check before writing any code.
- **A distilled case library** — ready-to-use design systems measured from real sites:
  | Case | Temperament | Use for |
  |---|---|---|
  | Claude Code engineering rationalism | paper base, terracotta accent, four radius states | tool interfaces, dashboards, technical product pages |
  | Claude Duet | Sans-only, conversation-to-delivery artifact as hero | proactive assistants, delegation and approval flows, agent launch/waitlist pages |
  | Anthropic editorial research collage | warm paper, sans–serif mission statement, content-derived art collage | mission-led brand pages, research/report hubs, policy and editorial pages |
  | porsche.cn dark performance-spec | zero radius, zero shadow, hairline seams, red ≤5% | data-dense pages, benchmarks, luxury feel |
  | Kimi platform docs monochrome | black-as-accent, neutral shadows, code-as-hero | API/developer docs, technical reference pages |
  | Kimi brand visual infra | two-tier color, fonts-by-role, dual grid, De-coding texture | brand pages, launch pages, marketing pages |
  | Kimi app UI (www.kimi.com) | paper ground, alpha-black label/fill tiers, sparse KMBlue signals/actions/selection | chat/agent product UIs, file cards and file-tree surfaces, assistant homepages, tool shells |
  | Quiet utility panel (Quota Tray) | quiet utility: one card on a transparent window, two per-theme ladders, accent spent only on usage and selection | tray panels, 320–480 px side panels, extension popups, mini dashboards |
- **Cross-cutting grammars** — chart color grammar (sequential by default, ≤5 categorical
  hues, colorblind-safe) and icon discipline (four measured tiers: controls / wayfinding /
  identity marks / restrained pictograms; inline SVG, one consistent grid per family,
  `currentColor`), backed by a bundled 105-glyph fill-style icon library.
- **An AI-default anti-pattern list** — the template skins and lazy patterns that get a design
  plan rejected, checked line by line before building.
- **A pre-delivery checklist** — content truthfulness, design discipline, engineering quality,
  contrast and interactive states (WCAG 2.2 AA contrast spot-checks, focus rings, disabled and
  loading/empty/error states), plus lightweight accessibility smoke checks for keyboard flows,
  zoom/reflow, semantics, target size, and dynamic status. These checks are not a full WCAG
  conformance audit. Mandatory screenshot verification uses the bundled headless-browser script
  (`scripts/headless-shot.sh` auto-detects Chrome / Edge / Chromium / Brave / Vivaldi / Opera,
  with Firefox fallback).

### Structure

```
rationalism-design/
├── SKILL.md                                    # entry point: disciplines + workflow
├── scripts/
│   └── headless-shot.sh                        # headless-browser screenshot helper for delivery verification
├── references/
│   ├── case-claude-code-rationalism.md         # full design system: colors, type, spacing, components
│   ├── case-claude-duet.md                     # delegation/approval flows, conversation-to-delivery artifact
│   ├── case-anthropic-editorial.md             # editorial research collage: sans–serif mission + content art
│   ├── case-porsche-dark-spec.md               # dark spec-sheet design system
│   ├── case-kimi-platform-mono-docs.md         # monochrome docs design system
│   ├── case-kimi-brand-visual-infra.md         # Kimi brand system: two-tier color, fonts-by-role, dual grid
│   ├── case-kimi-chat-app.md                   # current paper-alpha UI + sparse KMBlue signals + file layer (cards, drawer, console)
│   ├── case-quota-tray-panel.md                # narrow tray/side panel: per-theme ladders, usage/selection-only accent
│   ├── chart-colors.md                         # chart color grammar
│   ├── icons.md                                # icon discipline
│   ├── nav-section-rail.md                     # section rail navigation: interaction skeleton + host-derived skin
│   ├── anti-patterns.md                        # AI-default patterns to reject
│   └── checklist.md                            # pre-delivery + light accessibility checks
├── evals/
│   └── evals.json                              # test prompts for triggering and output quality
└── assets/
    └── icons/                                  # 105-glyph fill-style icon library (24×24, currentColor) + index
```

## Installation

Copy the skill folder into your agent's skills directory:

```bash
# Claude Code
cp -r rationalism-design ~/.claude/skills/

# Kimi Code (Windows)
cp -r rationalism-design ~/.kimi-code/skills/
```

Restart the agent (or reload skills), then just describe what you want — e.g. *"build a
dashboard for this data"* or *"this page looks too generic, redesign it"* — and the skill
activates on its own.

## License

[MIT](LICENSE) © 2026 Shawn Qi
