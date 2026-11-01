# Case: anthropic.com — Editorial Research Collage

Source: https://www.anthropic.com/ — measured 2026-11-01 with Kimi WebBridge computed-style probes and screenshots at a 1234 × 661 CSS px desktop viewport and an emulated 390 × 844 mobile viewport. Values below are measured unless marked *case stance*.

Temperament: **warm editorial intellectualism**. Institutional seriousness comes from typography, whitespace, and an orderly grid; humanity comes from content-specific abstract art. The UI itself stays quiet.

## When to Use
Mission-led brand pages, research and policy hubs, annual/public-benefit reports, editorial landing pages, and article collections with real visual material. Use directly when the user references the anthropic.com homepage or asks for "Anthropic editorial" style. For Claude Code product UI, use `case-claude-code-rationalism.md` instead.

## Three Inviolable Rules
1. **Paper and ink before brand color**: warm ivory surfaces and near-black text carry the interface. Functional controls stay neutral; expressive color belongs inside editorial artwork, not UI hierarchy.
2. **One statement, two voices**: a sans-serif semibold lead flows directly into a serif regular statement at the same size and line-height. Serif is for the editorial/mission voice, not for every heading.
3. **The collage must come from the content**: use real report covers, article illustrations, diagrams, or other artifacts from the host content. If those do not exist, use one meaningful content figure instead of manufacturing a decorative mosaic.

## Colors
| Role | hex | Usage |
|---|---|---|
| paper | `#faf9f5` | Page base; inverse text on the ink footer |
| panel | `#f5f4ed` | Announcement cards, feature panel, quiet navigation controls |
| panel-strong | `#e8e6dc` | Secondary buttons and stronger neutral fills |
| ink | `#141413` | Primary text, primary buttons, footer |
| text-secondary | `#5e5d59` | Metadata, links, supporting copy |
| text-muted | `#87867f` | Captions and lower-emphasis information |
| line | `#dedcd1` | Hairlines and secondary-control borders |

The live page also defines clay and other expressive brand tokens, but the measured homepage UI is overwhelmingly neutral. Do not turn `#d97757` into this case's default button or accent color.

## Type Scale
Measured desktop tiers at 1234px viewport width:

| Tier | Measured value | Treatment |
|---|---|---|
| Mission statement | 37.46 / 48.70px | Sans 600 lead + serif 400 continuation; `letter-spacing: -.01em` |
| Feature headline | 47.71 / 54.39px | Sans 600 |
| Card headline | 21.08 / 26.35px | Sans 700 |
| Body | 16.54 / 25.31px | Sans 400 |
| Caption / metadata | 13 / 20.02px | Sans 400–700; slight positive tracking |

At 390px, the mission statement measures 25 / 32.5px and body text 16 / 24.48px. A suitable fluid approximation is *case stance*:

```css
.mission {
  font-family: serif;
  font-size: clamp(1.5625rem, 1.1rem + 1.8vw, 2.5rem);
  font-weight: 400;
  line-height: 1.3;
  letter-spacing: -.01em;
}
.mission .lead {
  font-family: system-ui, sans-serif;
  font-weight: 600;
}
```

Use system default fonts only: `system-ui, sans-serif` for navigation, headings, body, and controls; generic `serif` for the mission statement's editorial continuation. Do not specify named or downloadable fonts. The measured `anthropicSans` / `anthropicSerif` names establish roles, not a dependency requirement. Mono has no signature role in this case.

## Layout Concept
**Editorial grid + art-directed feature panel + stacked research cards + ink footer.**

- Desktop probe: 12-column grid, 16px gutters, 48px page margins; 1123px content width inside a 1219px layout viewport.
- Mobile probe: 4-column grid, 16px gutters, 32px page margins; 326px content width at 390px with no horizontal overflow.
- Feature panel: 112px vertical padding; ordinary sections use 48px vertical spacing.
- Announcement cards: panel fill, 32px padding, 16px radius, no outer shadow; internal metadata rows use hairline separators.
- On narrow screens, reduce and re-compose collage items rather than shrinking the entire desktop composition into an unreadable thumbnail.

## Signature Element
**The mission statement flowing into a content-derived editorial collage.** The first makes the institution's argument in two typographic voices; the second gives its research and reports a human, material presence. The corresponding material in your page is its own mission plus real editorial artifacts — never stock images added only to imitate the silhouette.

Motion is optional (*case stance*): keep the collage static by default, or use one restrained entrance/recomposition sequence with pause and `prefers-reduced-motion` support. Content must remain fully visible without animation.

## Key Components
- **Navigation**: compact warm-panel pills with 1px warm-gray borders; icon-only controls use small 8–10px corners.
- **Primary button**: ink fill, paper text, 10px radius, 12px 24px padding; no colored glow or diffuse shadow.
- **Secondary button**: panel-strong fill, dark text, 10px radius; use for reading/download actions.
- **Announcement card**: category/date metadata, bold sans title, concise summary, hairline-separated detail rows, quiet CTA.
- **Editorial card**: large content image first, category label and sans headline second; avoid heavy chrome around the image.
- **Footer**: solid ink with paper text and restrained accordion/group navigation.

## Anti-Examples
- Serif applied to every heading, label, and button.
- Clay-filled buttons, colorful functional badges, or multicolor charts introduced only to make the UI feel "Anthropic".
- Random stock-photo mosaics, glassmorphism, gradient glows, or floating cards with large shadows.
- A generic card grid with no mission statement and no real editorial artifacts.
- A desktop collage merely scaled down on mobile, or animation that leaves content hidden when motion is disabled.
