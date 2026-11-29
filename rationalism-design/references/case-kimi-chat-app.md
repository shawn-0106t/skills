# Case: Kimi App — Paper-Alpha Chat UI

Source: distilled from live www.kimi.com and re-verified 2026-11-01 through Kimi WebBridge on the logged-in zh-CN K3.1 Pro interface at a 1234 × 661 CSS px viewport. Verification covered chat home with collapsed/expanded sidebar, My Kimi, plugins, scheduled tasks, inspiration, PPT, 3D Make onboarding/home, conversation + preview, account/appearance settings, and dark chat home. Core light/dark color tokens and light interaction variants were re-captured from computed styles. A second pass on 2026-11-29 re-measured the file layer — attachment cards, file row cards, the file-tree drawer, and the single-file document console — in light and dark (see [File Surfaces](#file-surfaces)). DOM occurrence counts are version-locked to these passes; this was an interface-level review, not a full token-manifest or hover/active audit.

Temperament: **chromatic restraint on paper**. The core functional layer is primarily alpha-black on a warm-white ground; hierarchy comes from alpha steps and fill shifts. KMBlue is a sparse signal, action, and selection color — no longer only a 5px dot. Content, third-party tool icons, and special creation surfaces may carry richer color without changing the core shell.

**Claim labels.** Values tagged *measured* were verified in the 2026-11-01 pass. Values tagged *case stance* are deliberate simplifications for rebuilding. Do not present stances as measurements or apply chat-home geometry to every product surface.

## Three Inviolable Rules
1. **One functional hue, four alphas — per polarity**: the core functional layer is alpha-black on paper in light and alpha-white on ink in dark. Labels Primary / Secondary / Tertiary / Quaternary = `#000000e6` / `#00000099` / `#00000073` / `#0000004d` in light ↔ `#ffffffd6` / `#ffffff8f` / `#ffffff6b` / `#ffffff42` in dark *(both poles re-measured)*. Hierarchy comes from alpha steps, not arbitrary fixed grays.
2. **Core interaction state lives in tokens**: Fills, Separators, and KMBlue ship measured `-hover` / `-active` variants. Interaction is primarily a fill or border alpha shift, not hover-elevation or a new hue. This rule covers the core token layer; it is not a claim that every token on every new surface has been recounted.
3. **KMBlue stays sparse in the core shell**: use it for small badges, text actions, notification signals, and selection outlines. Do not turn it into the default primary-button fill, large banner, or general link color. Content hues, third-party icons, and purpose-built surfaces such as the 3D Make blueprint onboarding are separate systems, not violations of the core shell.

## When to Use
Chat/agent product UIs, assistant homepages, conversation shells, and related tool interfaces that want the current Kimi-app look ("参考 kimi.com 应用界面").

Scope the geometry by surface: the 240px sidebar + centered composer describes **chat home**, not conversation preview, settings, media libraries, or every creation tool. Those surfaces share the token foundation but have their own layouts and media treatments. The file layer (attachment cards, file row cards, file-tree drawer, document console) has its own measured spec in [File Surfaces](#file-surfaces).

Boundary with the other Kimi cases:
- `case-kimi-brand-visual-infra.md`: brand/marketing system with signature blue `#007CFF` and expressive pastels. Do not substitute its blue for the app's measured `#1783ff`.
- `case-kimi-platform-mono-docs.md`: achromatic developer-docs chrome with code-as-hero.
- This case: alpha-black on paper for the conversational product shell, with sparse KMBlue signals and surface-specific exceptions.

## Colors
Core values below were *measured* in the current pass.

Grounds:

| Role | token | value | Usage |
|---|---|---|---|
| page ground | `--Bg-GroundPC` | `#fbfaf9` | App/sidebar ground |
| main panel | `--Bg-Primary` | `#fff` | Elevated main surface |
| secondary fill | `--Bg-Secondary` | `#f5f5f5` | Secondary surfaces; dark composer uses the dark counterpart |

Labels:

| Role | token | value |
|---|---|---|
| primary | `--Labels-Primary` | `#000000e6` |
| secondary | `--Labels-Secondary` | `#00000099` |
| tertiary | `--Labels-Tertiary` | `#00000073` |
| quaternary | `--Labels-Quaternary` | `#0000004d` |

Fills and interaction variants:

| token | rest | hover | active |
|---|---|---|---|
| `--Fills-F1` | `#00000008` | `#0000000f` | `#00000014` |
| `--Fills-F2` | `#0000000d` | `#00000014` | `#00000019` |
| `--Fills-F3` | `#00000026` | `#0000002d` | `#00000031` |
| `--Fills-F4` | `#00000040` | `#00000045` | `#00000049` |

Separators: `--Separators-S1` = `#00000021`; hover `#00000028`; active `#0000002c`.

KMBlue family:

| token | value |
|---|---|
| `--Colors-KMBlue` | `#1783ff` |
| `-hover` / `-active` | `#167ff7` / `#167cf2` |
| `--Others-KMBlueDisabled` | `#1783ff66` |

Measured current uses include small New/membership badges with blue text on 10% blue fill, text actions, and appearance-selection outlines. Content examples include data heatmaps, status colors, syntax, and third-party tool icons; keep these inside their content or tool context.

Masks: `--MaskBg-Base` `#0006`; `--MaskBg-Gray` `#303030e6`; `--MaskBg-ToastPC` `#2b2b2b` in light.

### Dark mode
Trigger `prefers-color-scheme: dark` → `html.dark` was re-confirmed. Appearance settings provide light, system, and dark choices.

| Role | token | light | dark |
|---|---|---|---|
| page ground | `--Bg-GroundPC` | `#fbfaf9` | `#181817` |
| main panel | `--Bg-Primary` | `#fff` | `#121212` |
| secondary fill | `--Bg-Secondary` | `#f5f5f5` | `#1f1f1f` |
| labels 1–4 | `--Labels-*` | `#000000e6 / 99 / 73 / 4d` | `#ffffffd6 / 8f / 6b / 42` |
| fills F1–F4 | `--Fills-*` | `#00000008 / 0d / 26 / 40` | `#ffffff0d / 1a / 2e / 40` |
| separator | `--Separators-S1` | `#00000021` | `#ffffff1f` |
| KMBlue | `--Colors-KMBlue` | `#1783ff` | `#1a88ff` |
| user bubble | `--Others-BubbleBlue` / `--Others-BubbleGray_PC` | `#1783ff` / `#f5f5f5` | both `#292929` |

Flip the grounds, labels, fills, separators, and bubbles as a coordinated set. Dark bubbles stay neutral; do not carry the light blue bubble into dark mode.

## Type Scale
The current body stack is system-native *(measured)*:

`-apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, Roboto, "Noto Sans", Ubuntu, Cantarell, "Helvetica Neue", sans-serif, Arial, "PingFang SC", "Source Han Sans SC", "Microsoft YaHei UI", "Microsoft YaHei", "Noto Sans CJK SC"`

Use these semantic tiers as a *case stance* derived from the current interface. The older `--ui-T1/T2/B1/B2/C1/C2` names were not present on the current root and must not be cited as live tokens.

| Tier | size / line-height | Usage |
|---|---|---|
| T1 | 18 / 26 | Page titles |
| T2 | 16 / 24 | Section titles |
| B1 | 15 / 22 | Body / list items |
| B2 | 14 / 20 | Default UI body; dense controls also resolve to 13.33px |
| C1 | 12 / 18 | Captions |
| C2 | 10 / 14 | Micro-labels |

Chrome is dominated by weights 400 and 500. Conversation markdown can use 16 / 26 for primary content and 14 / 22 for tool output; content headings and special templates may use heavier weights. Do not impose the chrome-only 400/500 limit on authored content.

## Radius
Radius is surface-dependent *(measured)*; the former 10px + 20px pair is no longer dominant.

- `12px` — common controls, new-chat surface, many app elements
- `24px` — current chat-home composer
- `16px` — plugin cards, settings groups, and content cards
- `20px` / `26px` — media and template surfaces in inspiration/PPT/3D Make
- `8px` / `10px` — support controls and sidebar items; circles use `50%`

Case stance: anchor core controls on 12px, the composer on 24px, and content cards on 16px. Reserve 20/26px for media surfaces instead of forcing every component into one radius ladder.

## Shadows and Blur
The current chat-home composer uses the same static shadow in light and dark *(measured)*:

```css
box-shadow:
  rgba(0, 0, 0, 0.03) 0 4px 12px 0,
  rgba(0, 0, 0, 0.07) 0 5px 16px -4px;
```

It has **no backdrop blur and no inset etch** in either theme. The expanded light sidebar separately resolves to `rgba(0,0,0,.1) 0 4px 16.4px 0`.

Do not apply the old “one `blur(15px)` per page” rule across the site. In the current DOM pass, inspiration used `blur(15px)` ×45, PPT ×31, and 3D Make ×12; conversation preview also used `blur(5px)`. These are surface-specific media/overlay treatments, not reasons to add glass effects to the core chat home.

Case stance: keep hover interaction free of lift shadows. Use static shadows for layering and reserve blur for surfaces that already need media overlay or floating-panel treatment.

## Layout Concept
- **Chat home**: 240px paper sidebar when expanded, white main panel, centered composer with shortcut pills below. A collapsed navigation rail is also supported.
- **Conversation**: chat column with bottom composer; preview/artifact mode can become a chat + preview split with its own toolbar.
- **My Kimi / settings**: centered content or dedicated settings navigation with grouped 16px-radius surfaces; blue may appear in data, actions, and selection states.
- **Plugins / tasks**: searchable card collections or task empty/list states; blue badges and text actions are permitted.
- **Inspiration / PPT / 3D Make**: media-led grids and template previews. 3D Make onboarding has a separate full-blue blueprint language; do not treat it as the default Kimi chrome.

## Signature Element
**Paper-and-alpha restraint with sparse KMBlue signals**: warm grounds, alpha-based hierarchy, the KIMI wordmark, a 24px-radius composer, capsule shortcuts, and small blue indications or actions where they carry meaning. The signature is not a quota of exactly one blue element.

## Key Components
Geometry below is *case stance* unless explicitly marked measured.

Sidebar nav item:

```css
.nav-item {
  display: flex; align-items: center; gap: 10px;
  height: 36px; padding: 0 12px; border: 0; border-radius: 10px;
  background: none; color: var(--Labels-Secondary);
  cursor: pointer; text-align: left;
}
.nav-item:hover { background: var(--Fills-F2-hover); color: var(--Labels-Primary); }
.nav-item.on { background: var(--Fills-F3); color: var(--Labels-Primary); font-weight: 500; }
.new-chat { border-radius: 12px; background: var(--Bg-Primary); }
```

Composer *(measured geometry and shadow)*:

```css
.composer {
  border-radius: 24px;
  background: var(--Bg-Primary);
  box-shadow:
    rgba(0, 0, 0, 0.03) 0 4px 12px 0,
    rgba(0, 0, 0, 0.07) 0 5px 16px -4px;
}
.dark .composer { background: var(--Bg-Secondary); }
.composer .pill {
  height: 32px; padding: 0 12px; border-radius: 20px;
  background: var(--Fills-F1); color: var(--Labels-Secondary);
}
.composer .pill:hover { background: var(--Fills-F1-hover); }
.composer .send {
  width: 36px; height: 36px; border-radius: 50%;
}
```

Small signal badge *(color measured; geometry case stance)*:

```css
.signal-badge {
  color: var(--Colors-KMBlue);
  background: #1783ff1a;
  border-radius: 4px;
}
```

Tooltip / dark toast: `--MaskBg-Gray` `#303030e6` and `--MaskBg-ToastPC` `#2b2b2b` are measured tokens. Use them for transient overlays rather than introducing a new neutral palette.

## File Surfaces
*Measured 2026-11-29 at 1234 × 708 CSS px (DPR 2.25) on the logged-in zh-CN interface, light and dark. Scope: attachment cards, file row cards, the header count badge, the file-tree drawer, and the single-file document console.*

Four surfaces carry files, and they follow one rule: **the file layer adds no colors.** Every fill resolves to `--Bg-Primary`, `--Bg-Secondary`, or a step of `--Fills-F1`/`-F2`; every hairline to `--Separators-S1`; every label to one of the four alpha steps. Only two tones in this layer are not part of that ladder — the code-file glyph `#DF8618` (content, per the content-hue exception) and the `#2b2b2b` count badge, which reuses the toast inverse.

| Surface | Measured class | Geometry |
|---|---|---|
| Attachment card (user's uploads) | `.file-card-container` | 202 × 72 fixed, radius 12 |
| File row card (per-file answer block) | `.preview-card` | column width × 80, radius 16 |
| File-tree drawer (全部文件) | `.file-list` | 660 wide, header 52 |
| Single-file document console | `.editable-file-console` | 660 wide, header 52 |

### Attachment card
- Card: 202 × 72, `min-width: 202px`, `flex: 0 1 auto`, padding `14px 10px`, gap 8, radius 12, `overflow: hidden`, fill `--Fills-F1`, hover `--Fills-F1-hover` *(measured)*
- Glyph: 44 × 44 SVG page (40 × 40 viewBox, white page, `#B2B2B2` rules), not an inline-currentColor icon
- Name: 14 / 20 `--Labels-Primary`, single line, ellipsis. Meta: 14 / 18 `--Labels-Quaternary`, format `<EXT> <size>` — extension first, size second, 4px apart (`MD 14.5 KB`, `HTML 7.64 MB`)
- List: `flex-wrap: wrap`, gap 8, `justify-content: flex-end`. The card never stretches — the column packs as many 202px cards as fit (one per row at the 384px message width, two once the column passes about 412px), and the partial last row stays right-aligned. Same component, not two designs.

### File row card
- Row: column width × 80, padding `14px 16px`, gap 16, radius 16, `--Bg-Primary` fill, 1px `--Separators-S1` border, `justify-content: space-between`, hover fill `--Fills-F1`, `transition: background-color 0.2s` *(measured)*
- Glyph 52 × 52 — folder illustration for 全部文件, page glyph for a single file
- Text block: 4px gap; title 16 / 24 `--Labels-Primary`, subtitle 14 / 20 `--Labels-Tertiary`
- Action: secondary `km-button` — height 32, min-width 62, padding `6px 10px`, radius 10, `--Fills-F2` fill, 14 / 500 primary label. It is a secondary button, not a blue primary one.
- Container: margin-top 16, gap 16

### Header count badge
- 32 × 32 file-entry icon in the chat header, with a count badge anchored on its top-right corner (the badge overlaps the glyph): min-width 12, height 12, padding `0 3px`, radius 6, `#2b2b2b` fill, white 8 / 8 weight 500 *(measured)*. It is the entry point to the file-tree drawer.
- The 8px numeral is a badge cue, not data — keep it out of tables and never set a body label at 8px to match.

### File-tree drawer
- Split, not overlay: 660 wide beside the chat column. Header 52 high, padding `0 10px`, gap 8, 1px `--Separators-S1` bottom border
- Tabs: track 118 × 32, padding 2, gap 2, radius 10, `#f5f5f5` (`--Bg-Secondary`); tab 56 × 28, padding `4px 12px`, radius 8, 14 / 20 at `rgba(0,0,0,.6)`; selected tab takes `#fff` fill and the primary label *(measured)*
- Tree: 240 wide, padding 8, own scroll; 4px resize handle (`cursor: col-resize`) between tree and pane
- Folder row 36 high: padding 8, gap 4, radius 10; chevron 18 × 18 at `rgba(0,0,0,.6)`, 4px right margin
- File row 40 high: padding `8px 8px 8px 24px` — indentation is inline `padding-left` computed per level, 16px per level above the base 8
- Row states: transparent → hover `--Fills-F1` → selected `--Fills-F2`, `transition: background-color 0.15s`. The 24 × 24 row download button sits at `opacity: 0` and only appears on hover
- Glyphs: 22 × 22 box holding an 18 × 18 SVG; page glyph for text files, `</>` in `#DF8618` for `.html`
- Preview pane: 48-high breadcrumb bar (padding `8px 10px`, 1px `--Separators-S1` bottom) showing `parent /` at secondary and the filename at primary, plus two 32 × 32 icon actions (复制 / 下载); body is a syntax-highlighted source viewer at 14 / 22 with a language chip strip on `#f5f5f5`
- Empty state: 48 × 48 folder illustration, 8px gap, 14 / 20 title at `rgba(0,0,0,.45)`, centered — the tree always pairs with a stated empty pane rather than a blank one
- Semantics: rows are `role="treeitem"` with `aria-selected` / `aria-level`; rebuild it as a real tree, not a list of divs

### Single-file document console
- Header 52 high: filename 16 / 24 primary (6px left padding), action cluster on the right (下载 / 全屏预览 / more / close)
- Body: white surface holding a `contenteditable` Lexical document in an iframe. Measured typography: `kme-h1` 22 / 36 weight 600, `kme-h2` 20 / 32 weight 600, paragraph 16 / 26, list item 16 / 26 with `letter-spacing: .5px`, blockquote 14 / 22 with `padding-left: 32px` and `margin: 14px 40px 16px`, inline code monospace at 16 / 26
- Editing chrome (undo / redo / 划选添加批注) floats bottom-right; the document is editable in place, so the console — not the chat — owns the write path

### Rebuild block
Class names below are simplified; the measured names are in the tables.

```css
/* attachment card — fixed size, wraps, right-aligned in the message column */
.attachment-list {
  display: flex; flex-wrap: wrap; justify-content: flex-end;
  gap: 8px; margin: 0 0 8px;
}
.file-card {
  display: flex; align-items: center; gap: 8px;
  width: 202px; min-width: 202px; height: 72px; flex: 0 1 auto;
  padding: 14px 10px; border-radius: 12px; overflow: hidden;
  background: var(--Fills-F1); cursor: pointer;
}
.file-card:hover { background: var(--Fills-F1-hover); }
.file-card .glyph { width: 44px; height: 44px; flex: none; }
.file-card .name {
  font-size: 14px; line-height: 20px; color: var(--Labels-Primary);
  overflow: hidden; white-space: nowrap; text-overflow: ellipsis;
}
.file-card .meta { font-size: 14px; line-height: 18px; color: var(--Labels-Quaternary); }
```

```css
/* file row card — full column, one secondary action at the end */
.file-row {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  min-height: 80px; padding: 14px 16px;
  border-radius: 16px; border: 1px solid var(--Separators-S1);
  background: var(--Bg-Primary); overflow: hidden;
  transition: background-color 0.2s;
}
.file-row:hover { background: var(--Fills-F1); }
.file-row .glyph { width: 52px; height: 52px; flex: none; }
.file-row .title { font-size: 16px; line-height: 24px; color: var(--Labels-Primary); }
.file-row .subtitle { font-size: 14px; line-height: 20px; color: var(--Labels-Tertiary); }
.file-row .action {
  min-width: 62px; height: 32px; padding: 6px 10px; border-radius: 10px;
  background: var(--Fills-F2); color: var(--Labels-Primary);
  font-size: 14px; font-weight: 500;
}
```

```css
/* tree rows — 36 folder / 40 file, 16px indent per level above the base 8 */
.tree-row { border-radius: 10px; padding: 8px; transition: background-color 0.15s ease-in-out; }
.tree-row--folder { display: flex; align-items: center; gap: 4px; min-height: 36px; }
.tree-row--file { min-height: 36px; padding-left: 24px; }
.tree-row:hover { background: var(--Fills-F1); }
.tree-row[aria-selected="true"] { background: var(--Fills-F2); }
.tree-row .row-action { width: 24px; height: 24px; opacity: 0; transition: opacity 0.3s; }
.tree-row:hover .row-action { opacity: 1; }
```

### Dark mode
The file layer flips with the rest of the set *(measured)*:

| Surface | light | dark |
|---|---|---|
| attachment card fill | `#00000008` | `#ffffff0d` |
| attachment name / row title | `#000000e6` | `#ffffffd6` |
| attachment meta | `rgba(0,0,0,.3)` | `rgba(255,255,255,.26)` |
| row card fill | `#fff` | `#ffffff0d` |
| row card border | `#00000021` | `#ffffff1f` |
| row subtitle | `rgba(0,0,0,.45)` | `rgba(255,255,255,.42)` |
| secondary button fill | `#0000000d` | `#ffffff1a` |
| drawer / console header and body | `#fff` | `#121212` |

### Case stance
- **Spend the ladder, not new greys.** Rebuilds that invent `#f7f7f7` / `#e5e5e5` for file surfaces break the alpha logic; F1 fill + S1 border + labels 1/3/4 already separate rest, hover, and selected.
- **Two card species, two jobs.** Attachment cards are fixed-size and wrap; file row cards fill the column and carry the action. Stretching attachment cards, or shrinking row cards to a grid, loses the distinction between "what I uploaded" and "what the assistant produced".
- **A four-step radius ladder inside one component family** — 12 attachment, 16 row, 10 control/tree row, 8 tab. Flattening them to one radius reads as a different product.
- **Icon sizes step by role**: 44 attachment, 52 row, 22 tree glyph, 18 chevron, 48 empty illustration. Do not force them onto one 24px grid.
- **Contrast caveat.** Quaternary meta (`.3`) and tertiary subtitle (`.45`) are below 4.5:1 for body text on paper — this is the shipped Kimi choice for secondary metadata. A rebuild with an AA requirement should lift meta to `--Labels-Secondary` (`#00000099`), or pair the alpha with weight rather than leaving 30% black as the only carrier.
- **No blue in the file layer.** Measured: zero KMBlue across cards, drawer, and console. Selection is a fill step, not an accent.

## Acceptance Checklist
Walk every applicable item before delivery, stacked on top of the general `checklist.md`:

- [ ] Core functional layer uses alpha-black tiers on `#fbfaf9` / `#fff`, not arbitrary fixed grays
- [ ] KMBlue is limited to meaningful signals, badges, text actions, and selection states in the core shell; no default blue primary buttons or large blue banners
- [ ] Content, third-party icons, and special creation surfaces are scoped separately from core chrome
- [ ] Core interaction uses measured fill/border token variants without hover-elevation shadows
- [ ] Composer uses 24px radius, the current two-layer static shadow, no backdrop blur, and no old inset etch; dark composer uses `#1f1f1f`
- [ ] Radius follows surface roles: 12px controls, 24px composer, 16px content cards; 20/26px media surfaces only where appropriate
- [ ] System font stack; chrome weights stay primarily 400/500, with content typography scoped separately
- [ ] Chat home uses the 240px expanded sidebar + centered composer; conversation, settings, and media tools are not forced into that layout
- [ ] Blur and media shadows are chosen per surface instead of applying the old single-blur rule globally
- [ ] Dark mode flips the full token set: alpha-white labels, dark grounds/fills, neutral `#292929` bubbles, and `#1a88ff` KMBlue
- [ ] File layer uses F1/F2 fills, S1 hairlines, and labels 1/3/4 — no new greys and no KMBlue
- [ ] Attachment cards stay 202 × 72 and wrap right-aligned; file row cards fill the column and carry the secondary 预览 button
- [ ] File rows ship hover (`F1`) and selected (`F2`) states, 36/40 heights, 16px-per-level indent, and a hover-revealed row action
- [ ] Every preview console has a 52px header and an explicit empty state instead of a blank pane
- [ ] File-layer radius ladder kept (12 card / 16 row / 10 control / 8 tab); icon sizes stepped by role (44 / 52 / 22 / 18 / 48)
- [ ] If AA is required, quaternary meta is lifted to secondary — 30% black is not left as the only label tier

## Anti-Examples
- **Brand-book blue-washing**: making primary buttons or large banners `#007CFF` / `#1783ff` in the core chat shell
- **Dot-only purism**: removing meaningful blue badges, text actions, or selection outlines because the old case allowed only a 5px dot
- **Fixed-gray substitution**: replacing the alpha ladder with unrelated `#666` / `#999` values
- **Radius regression**: forcing 10px + 20px onto every surface, or restoring the old 20px composer
- **Composer archaeology**: restoring the old inset etch, dark white-inset, or `blur(15px)` on the current composer
- **Homepage absolutism**: applying the centered-composer layout or a one-blur limit to conversation preview, settings, media libraries, and creation tools
- **Card stretching**: letting attachment cards expand to the column width instead of keeping the 202 × 72 card and wrapping it
- **File-layer blue**: painting the selected tree row, the 预览 button, or the drawer header in KMBlue; the measured file layer carries none
- **Radius flattening**: one radius for attachment cards, row cards, tree rows, and tabs instead of the 12 / 16 / 10 / 8 ladder
- **Dark-mode holdovers**: retaining blue user bubbles or black-alpha labels in dark mode
