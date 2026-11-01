# Pre-Delivery Checklist

Walk every item. Any failure means go back and fix it.

## Content Truthfulness
- [ ] Every numeral on the page matches the source data (re-verified, not written from memory)
- [ ] Multiples / percentages / orders of magnitude survive arithmetic (25× is not "two orders of magnitude")
- [ ] The signature element comes from the content itself, and you can explain "why only this page could look this way"

## Design Discipline
- [ ] Single accent color (semantic green/red excepted); every usage matches a role declared in the design plan; no large-area fills (backgrounds only as 10–25% tints)
- [ ] Radius strategy consistent site-wide (all-rounded or all-square)
- [ ] Checked against `anti-patterns.md`: the three default skins + rejected patterns, none triggered
- [ ] Every decorative element has a stated information payload; everything you couldn't justify is deleted
- [ ] Charts follow `chart-colors.md`: sequential by default, ≤5 categorical hues, no red+green pairing, grayscale-distinguishable
- [ ] Icons follow `icons.md`: four measured tiers (controls / wayfinding / identity marks / restrained pictograms), one consistent grid per family (16/20/24), UI glyphs `currentColor`, ≤24px, inline SVG; decorative filler icons still banned
- [ ] Mixed-size rows (index bar + numeral + headline) share one optical center axis (e.g. `align-items: center`) — no baseline/self-override mixing

## Engineering Quality
- [ ] Zero external dependencies (no web fonts / images / CDN); system sans first; numerals tabular-nums; mono only for code/identifiers/logs (or a documented case-level exception)
- [ ] Long CJK headlines use inline-block semantic chunks, no orphan characters (confirmed via screenshot)
- [ ] Motion: one choreographed sequence only + `prefers-reduced-motion` fallback
- [ ] Bilingual pages: toggle button states correct, default language correct, no duplicate ids
- [ ] Keyboard focus visible (`:focus-visible`)
- [ ] Mobile grid collapses correctly (confirmed via narrow-viewport screenshot)

## Contrast & States
- [ ] Body text vs background ≥ 4.5:1 (WCAG 2.2 SC 1.4.3 AA); large text (≥24px, or ≥18.66px bold) ≥ 3:1
- [ ] Non-text elements: focus indicators and control boundaries ≥ 3:1 (SC 1.4.11)
- [ ] Spot-checked at least 3 places (body text, muted text, accent text) via the browser DevTools color picker (Chrome / Edge / Firefox all show the contrast ratio and AA/AAA pass/fail directly)
- [ ] Exempt: purely decorative text, logotypes, disabled components
- [ ] Every interactive element has visible hover and focus states; focus indicator ≥2px with ≥3:1 contrast against the background (live claude.com measured: `outline: 2px solid #c46849`, offset 4px on product pages; `#c96442`, offset 2px on brand pages)
- [ ] Disabled state: alpha fade-out (text-muted color, alpha ≤50%; Material 3: 38% foreground) — exempt from contrast thresholds, but no hover effect and a non-color cue it is inert (e.g. `cursor: not-allowed`)
- [ ] Conditional states where applicable: async data → loading and error states; data-driven page → empty state. Missing means go back and build them

## Light Accessibility Checks
- [ ] Keyboard smoke test: complete the primary flow with Tab / Shift+Tab / Enter / Space / Esc; no keyboard trap; focus is never fully obscured by sticky or floating content (WCAG 2.2 SC 2.1.1, 2.1.2, 2.4.11)
- [ ] Zoom and reflow smoke test: at 200% text zoom and approximately 320 CSS px viewport width, no content or functionality is lost and no unintended two-dimensional scrolling appears (SC 1.4.4, 1.4.10); use a responsive browser viewport where headless width limits prevent this check
- [ ] Semantics: informative non-text content has a text alternative; headings, lists, form labels, and errors expose their relationships programmatically; icon-only controls have accessible names (SC 1.1.1, 1.3.1, 3.3.1, 3.3.2, 4.1.2)
- [ ] Pointer access: interactive targets are at least 24 × 24 CSS px or meet an SC 2.5.8 exception; dragging interactions have a single-pointer alternative (SC 2.5.7, 2.5.8)
- [ ] Dynamic status messages are exposed to assistive technology without moving focus (SC 4.1.3)
- [ ] Where applicable: media has captions / audio description, help remains consistent, previously entered data is not requested again unnecessarily, and authentication does not rely solely on a cognitive function test (SC 1.2.2–1.2.5, 3.2.6, 3.3.7, 3.3.8)
- [ ] Scope: these are lightweight smoke checks, not a full WCAG 2.2 AA conformance audit; a formal AA requirement needs the complete A + AA criteria and manual assistive-technology testing

## Verification
- [ ] Headless browser screenshots via `scripts/headless-shot.sh` (auto-detects Chrome / Edge / Chromium / Brave / Vivaldi / Opera, Firefox fallback; on Chromium passes `--virtual-time-budget=5000` so animations finish) inspected with your own eyes: first screen, full-length page, narrow viewport
- [ ] Animations are progressive enhancement: if the animation never runs (headless capture, reduced-motion, no-JS), every element is still fully visible — entrance animations with `fill: both` that freeze content at `opacity: 0` fail this check
- [ ] Narrow-viewport screenshots: Chromium headless (Chrome / Edge) enforces a minimum layout width (~534px measured via a `window.innerWidth` probe page) regardless of `--window-size`; below that, the screenshot is a CROP of a wider layout and mimics horizontal overflow. Probe `innerWidth` before "fixing" CSS; treat ~534px as the narrowest testable width
- [ ] Temporary screenshots / preview files deleted
