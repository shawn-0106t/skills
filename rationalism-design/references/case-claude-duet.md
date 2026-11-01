# Case: Claude Duet

Source: distilled from the live `claude.com/product/claude-duet` page on 2026-10-29 using Kimi WebBridge 2.0.23, computed-style probes, DOM scans, and desktop screenshots; responsive probes at 1234px and 390px CSS viewports. Independently re-verified with Playwright 1.63.0 on Chrome at 1440px and 390px: 13/13 computed-style and overflow checks passed, with first-screen, full-page, and mobile screenshots inspected. The live page mixes Serif display type with Sans body copy. **This case deliberately uses Sans-serif only**; font family is a case stance, not a measurement.

Temperament: **calm delegation**. The page should feel like handing work to a dependable colleague: proactive but quiet, capable but not theatrical, warm without becoming editorial decoration.

**Claim labels.** Values marked *measured* come from the live probes above. Values marked *case stance* deliberately simplify the live system or adapt it for reuse. Device chrome and app-icon geometry stay scoped to those artifacts; they are not general UI tokens.

## Three Inviolable Rules

1. **The task lifecycle is the hero.** Show a real sequence of request → background work → approval → finished artifact. A decorative chat bubble, AI orb, sparkle, or abstract neural network is not a substitute.
2. **Paper, not glass.** Use the warm paper base and opaque panels. No backdrop blur, translucent glass cards, gradients, or ambient glow.
3. **Sans-serif only** *(case stance)*. Personality comes from scale, spacing, and the task narrative—not from a Serif display face.

## When to Use

Proactive assistants, agent delegation products, workflow automation, personal productivity, operations copilots, approval-driven services, and launch/waitlist pages for such products. Especially useful when the product acts while the user is away and must communicate judgment, control, and continuity.

Do not use as the default for coding consoles, dense analytics, technical documentation, or pages whose primary evidence is a terminal or benchmark table. Those belong in their own cases.

## Colors

Warm neutrals carry the interface; clay identifies the product and sparse moments of attention. Primary actions use ink, not a large clay fill.

| Role | Hex | Usage | Claim |
|---|---|---|---|
| bg-primary | `#faf9f5` | Page and input background | Measured |
| bg-panel | `#f5f4ed` | Waitlist / lead form panel | Measured |
| bg-device | `#f9f9f7` | Conversation mockup surface | Measured |
| text-primary | `#141413` | Headings, primary CTA fill, dark closing band | Measured |
| text-secondary | `#5e5d59` | Body copy and secondary information | Measured |
| text-tertiary | `#87867f` | Metadata and quiet labels | Measured |
| border | `#e8e6dc` | Hairlines, panel and input borders | Measured |
| border-strong | `#d1cfc5` | Secondary-button ring and stronger boundaries | Measured |
| accent | `#d97757` | App identity, small marks, focus or attention details | Measured token; restrained usage is a case stance |
| accent-deep | `#c46849` | Accessible focus outline | Case stance inherited from the Claude brand system |

**Accent roles:** product identity, current attention state, and focus. Do not use clay for section backgrounds, large CTA fills, decorative icons, or generic highlights. Partner and connector logos may keep their own brand colors as external assets; they do not become interface accents.

The closing CTA may invert to `#141413` with `#faf9f5` text. This is a structural conclusion, not a dark-mode gradient or glow effect.

## Type Scale

**Sans-serif throughout** *(case stance)*. Use system fonts with zero download:

```css
font-family: "Microsoft YaHei", "PingFang SC", -apple-system,
  BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

Mono is unnecessary unless the content itself contains IDs, logs, or code. Numerals stay in the body font with `font-variant-numeric: tabular-nums` when alignment matters.

| Tier | Value | Usage | Claim |
|---|---|---|---|
| display | 38px mobile → 59px desktop | Hero and closing statement | Live sizes measured; Sans adaptation is a case stance |
| section | 28.5px mobile → 34.5px desktop | Major section headings | Measured sizes |
| subsection | 18–20px | Feature and form headings | Measured range |
| lead | 22px / 1.5 | Hero explanation | Measured desktop tier |
| body-lg | 17px / 1.4 | Emphasized body and larger actions | Measured |
| body | 15px / 1.5 | Default reading and FAQ content | Measured |
| caption | 12px / 1.6 | Metadata, quiet labels | Measured |
| mobile-input | 16px / 1.2 | Form controls on narrow screens | Measured; also prevents mobile input zoom |

Case styling: display weight 600, line-height 1.1, tracking around `-0.03em`; section headings weight 600, line-height 1.2–1.3; body weight 400. CJK body line-height stays ≥1.6. Do not add a second typeface to manufacture personality.

## Spacing and Layout

**Layout concept:** a split delegation hero, followed by a centered task thread with judgment and control arguments on either side.

- Desktop hero: two columns—value proposition on the left, one focused form or action panel on the right. Mobile: stack proposition before form.
- Desktop content width: roughly 1100–1200px with generous outer margins; use a consistent base grid.
- Section top space: `192px` on the desktop hero *(measured)*. Use smaller 80–128px rhythms between later sections as a case stance.
- Form panel padding: 24px on narrow screens, up to 48px on desktop *(case stance)*.
- Inputs: 56px high with `16px 24px` padding *(measured)*.
- Feature explanations use hairline-separated rows, not a generic card grid.
- FAQ uses one quiet reading column; the final dark band contains one action, not another feature grid.

The mobile layout must preserve the task sequence and show no horizontal overflow. A 390px probe of the live page had no horizontal overflow *(measured)*.

## Radius

Five general states *(case stance distilled from live values)*:

| Radius | Role |
|---|---|
| `0px` | Structural sections and full-bleed bands |
| `8px` | Buttons and compact action surfaces |
| `16px` | Text inputs and conversational controls |
| `24px` | Lead form and primary task panels |
| `9999px` | Radios, chips, and small pill controls |

The phone frame uses a fluid, device-specific radius—Playwright measured `41.8px` at a 1440px viewport—and an app icon may use its native platform mask. Never propagate those artifact-specific values into ordinary cards or buttons.

## Shadows

The page itself is mostly flat. The waitlist panel has no diffuse shadow *(measured)*. Reserve elevation for the product artifact, where it separates the task thread from the paper.

```css
/* App identity tile — measured */
--shadow-app-icon: 0 4px 24px #0000000d;

/* Central conversation artifact — measured desktop recipe */
--shadow-task-thread:
  0 0 0 1px #1414130d,
  0 28px 64px -28px #1414133d,
  0 10px 22px -14px #1414131f;

/* Radio inset — measured */
--shadow-radio: inset 0 0 0 1px #00000005;
```

Do not put the large task-thread shadow on every card. No colored glow, glass shadow stack, or floating atmospheric animation.

## Signature Element

**A conversation-centered task lifecycle.** The central artifact is not merely a phone mockup; it is evidence of how delegated work unfolds.

Build it from the content's real states:

1. **Request:** the user's actual instruction in plain language.
2. **Work:** a concise status, brief, draft, or intermediate result.
3. **Approval:** a meaningful decision point for a sensitive or consequential action.
4. **Delivery:** the finished doc, sheet, deck, meeting, or other artifact.

On desktop, supporting arguments can flank the artifact: judgment and continuity on one side, approval and visibility on the other. On mobile, keep the artifact in reading order rather than turning it into a background decoration.

If the page lacks a real task flow, do not use this case's phone composition. Choose the artifact that actually proves the product's behavior.

## Key Components

### Lead / waitlist panel

```css
.lead-panel {
  background: #f5f4ed;
  border: 1px solid #e8e6dc;
  border-radius: 24px;
  padding: 24px;
  box-shadow: none;
}

@media (min-width: 768px) {
  .lead-panel { padding: 48px; }
}
```

Use one panel for one action. Do not surround every field with another card.

### Input

```css
.input {
  min-height: 56px;
  padding: 16px 24px;
  color: #141413;
  background: #faf9f5;
  border: 1px solid #e8e6dc;
  border-radius: 16px;
  font: inherit;
  font-size: 15px;
  box-shadow: none;
}

.input:focus-visible {
  outline: 2px solid #c46849;
  outline-offset: 2px;
}

@media (max-width: 767px) {
  .input { font-size: 16px; }
}
```

### Primary action

```css
.button-primary {
  min-height: 40px;
  padding: 8px 24px;
  color: #faf9f5;
  background: #141413;
  border: 0;
  border-radius: 8px;
  font: inherit;
  font-size: 17px;
}

.button-primary:focus-visible {
  outline: 2px solid #c46849;
  outline-offset: 2px;
}
```

Clay is not the default button fill. Keep secondary actions quiet with a paper fill or transparent background and a warm-gray ring.

### Feature rows

Use an outline icon, short heading, and two-line explanation separated by 1px `#e8e6dc` hairlines. The icon must identify the actual capability—judgment, continuity, approval, visibility—not serve as decorative card chrome.

## Motion

Use one choreographed reveal for the task lifecycle or one scroll-triggered sequence, never both. Motion should explain a change from request to work to approval or delivery. Disable nonessential motion under `prefers-reduced-motion`; all task states must remain readable without animation.

## Difference from Claude Code Rationalism

Font family is not the distinction in this case: both are Sans-serif systems.

| Dimension | Claude Duet | Claude Code Rationalism |
|---|---|---|
| Product evidence | Delegated task lifecycle and approval states | Real tool / terminal behavior |
| Signature | Conversation → work → approval → delivery | Material honesty and engineering interface |
| General radii | 0 / 8 / 16 / 24 / pill | 0 / 8 / 12 / pill |
| Elevation | Central product artifact may float; page stays flat | Primarily etched surfaces and restrained diffuse tiers |
| Typical page job | Build trust in delegation and capture intent | Explain or expose technical capability |

## Acceptance Checklist

- [ ] Sans-serif only; no Serif display face and no external font dependency.
- [ ] Warm paper base `#faf9f5`; opaque panels; no glass, gradients, or ambient glow.
- [ ] The hero or central artifact proves a real request → work → approval → delivery sequence.
- [ ] At least one consequential approval state is visible when the product performs sensitive actions.
- [ ] Clay appears only in product identity, attention, or focus roles; primary CTA remains ink.
- [ ] General radii stay within 0 / 8 / 16 / 24 / pill; device-specific geometry remains scoped to the device.
- [ ] The page is flat; only the central product artifact carries substantial elevation.
- [ ] Feature explanations use content-specific rows rather than a generic SaaS bento grid.
- [ ] Mobile stacks proposition before action, uses 16px inputs, and has no horizontal overflow.
- [ ] Motion explains task progress and has a reduced-motion fallback.

## Anti-Examples

- Replacing the task lifecycle with a glowing AI orb or decorative chat bubbles.
- Copying the warm palette but filling the page with interchangeable feature cards.
- Using Serif headlines to make the assistant feel "human" *(explicitly excluded from this case)*.
- Making every message, field, and feature a floating rounded container.
- Treating an approval button as visual garnish instead of a meaningful decision with consequences.
- Reusing the phone composition when the product's real evidence is a dashboard, document, or workflow log.
