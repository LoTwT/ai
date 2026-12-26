---
name: ui-typography
description: "Screen typography guidelines for web pages and product UIs covering typographic hierarchy, proximity, fine-grained 12-16px UI type scales, measure/line-height/tracking, line breaking (`text-wrap`), optical x-height sizing, typeface pairing, CJK-Latin mixed typesetting, and web font loading / FOUT & CLS mitigation. Use on demand when designing, implementing, or polishing typography, text-heavy layouts, dense UI type scales, CJK-Latin mixed typesetting, or web font loading (e.g., 字体排版, 挑选字体, 行高字距, 中英混排, 字号体系, 断行, 字体加载). Not for print, PDF, slide, or static document typesetting (such as resumes, reports, or social cards) or backend logic."
---

# UI Typography

## Scope and Precedence

- **Screen-focused and theme-agnostic**: Governs web and product UI typography — hierarchy, spatial rhythm, line breaking, optical sizing, CJK–Latin balance, and font loading — without locking in a specific brand palette or font family.
- **Precedence**: Repository typography tokens take priority when present (while keeping optical sizing, wrapping, CJK spacing, and font-loading safeguards). When loaded alongside `ui-baseline`, `ui-typography` refines `ui-baseline`'s general typographic defaults (type scale steps, intermediate weights, optical sizing, wrapping, CJK–Latin rules, and font loading), while `ui-baseline`'s layout, spacing grid, contrast, and alignment rules remain in force.
- **Incremental polish**: When refining an existing interface, adjust typography within the requested scope without restructuring unrelated layouts or overriding established component tokens.

## Hierarchy, Proximity, and Typographic Color

- **Avoid stacking styles**: Establish hierarchy through deliberate combinations of spacing, size, weight, and contrast rather than changing every property at once. When too many text styles appear inside one region, emphasis cancels out.
- **Inner tight, outer loose**: Keep headings and labels closer to the content they introduce than to preceding sections (for example, `24px` above and `8px` below a compact subheading, or `4px` between a setting title and its description vs `24px` between adjacent items). Clear spatial proximity establishes grouping even when size and weight match body text.
- **Tune typographic color (visual density)**: Treat paragraphs as tonal blocks whose apparent darkness depends on stroke weight, tracking, and line-height as much as foreground color. If a text block feels too heavy without changing ink color, open line-height or tracking slightly, or use an intermediate variable-font weight (such as `450` instead of jumping between `400` and `500`).

## Type Scale (12–16px Granularity)

- **Use `12 / 13 / 14 / 15 / 16px` on demand**: Keep `12px` as the floor, and choose sizes across `12`, `13`, `14`, `15`, and `16px` by functional role and surface density rather than forcing coarse `12 / 14 / 16px` jumps.
- **Dense product UIs**: Information-dense workspaces (consoles, editors, issue trackers, agent threads) benefit from `1px` steps to separate adjacent roles cleanly — for example, `12px` for tags, filenames, and metadata, `13px` with tighter line-height for scannable logs or tool rows, `14px` for panel headers or compact UI text, and `15px` with looser line-height for multi-paragraph prose — with only a few larger display/page-title steps above that band (for example, `20px` and `30px`).
- **Reading and documentation surfaces**: Center long-form body copy on `15px–16px` and step up clearly for section and page headings.

## Measure, Line-Height, and Tracking

- **Constrain reading measure**: Cap prose line length so the eye returns cleanly to the next line without losing its place. Target `45ch–65ch` for Latin prose (roughly 2–3 lowercase alphabets; `1ch` equals the advance width of `0`, so `65ch` typically fits more than 65 Latin letters) and around `40ic` for CJK body text (`~640px` at `16px`), so measure scales automatically when font size changes. Tables, code blocks, and diagrams may break wider than the text column.
- **Couple line-height to measure and size**: Use either unitless ratios or line-heights explicitly paired to each font-size step (such as `18px` on `13px` tool rows vs `24px` on `15px` prose); avoid reusing one fixed pixel line-height across changing font sizes. Widen line-height as measure grows, and tighten it on large multi-line display headings (typical starting ratios: `~1.05–1.2` for display headings where body ratios like `1.5` look disconnected, `~1.35–1.4` for compact UI rows, `~1.5–1.65` for Latin prose, and `~1.6–1.8` for CJK prose). Never pair tight line-heights with `overflow: hidden` where descenders (`g`, `y`, `p`, `q`, `j`) can clip.
- **Adjust tracking by scale and case**: Apply slight negative `letter-spacing` on large display headings (for example, `-0.03em`) where inter-letter gaps become obvious, and positive `letter-spacing` on small all-caps labels (for example, `0.09em`) to aid recognition. Keep body tracking neutral or subtly calibrated to the font (for example, `-0.011em` on Inter at `15px`), relying on font kerning rather than manual per-pair overrides.

## Line Breaking and Wrapping

- **Match wrapping mode to text role** (progressive enhancement):
  - Multi-line UI and section headings: use `text-wrap: balance` (effective for short, few-line headings) to keep line lengths even.
  - Landing-page and marketing headlines: prefer intentional semantic line breaks (for example, wrapping each phrase in an `inline-block` `<span>` or dedicated line element) over mechanical balancing when balancing would split a phrase awkwardly.
  - Body paragraphs: use `text-wrap: pretty` to reduce single-word runts on the last line (note: CSS `widows` and `orphans` govern paged/multi-column breaks, not paragraph runts).
- **Avoid justified text in narrow or fluid Latin columns**: For space-separated scripts such as Latin/English, browsers default to greedy (first-fit) line breaking, so `text-align: justify` creates uneven rivers of whitespace when a line holds few words; prefer ragged-right alignment unless using a dedicated whole-paragraph engine (see [typeface-reference.md](references/typeface-reference.md)). Justified CJK body text is acceptable because CJK can wrap between almost any two characters.
- **Bind inseparable tokens**: Use non-breaking spaces (`&nbsp;`) — not hard `<br>` tags — to keep short pairs together across viewport widths, especially numbers with units (`128&nbsp;GB`).

## Optical Sizing and Typeface Pairing

- **Evaluate fonts in real UI and body context**: Do not pick a UI typeface from oversized specimen headlines alone. Verify small-size disambiguation (`I`/`l`/`1`, `rn`/`m`) and paragraph texture. Use `font-variant-numeric: tabular-nums` for column-aligned or live-updating numbers, and monospace fonts for code, keyboard shortcuts, and version numbers.
- **Match x-height, not nominal `px`**: `font-size` sets only the invisible em square; typefaces with larger x-heights appear noticeably larger at the same pixel size. When mixing typefaces — especially inline monospace `code` inside proportional prose — scale the visually larger/wider font relatively (such as `~0.875em`, i.e., `14px` inline code in `16px` prose, or via `font-size-adjust` where supported) so visual size and typographic color stay balanced.
- **Optional open-source reference**: When a project has no established font system and you want optional, non-mandatory open-source typeface ideas, x-height comparisons, a dense-UI prose preset, or whole-paragraph line-breaking tools, consult [typeface-reference.md](references/typeface-reference.md).

## CJK–Latin Mixed Typography

- **Balance optical weight and scale**: Independently designed CJK and Latin fonts frequently mismatch in apparent size, vertical feel, or stroke weight at identical `font-size`. Place the dedicated Latin face before the CJK face in `font-family` (or split via `unicode-range`). For mixed prose nodes, calibrate relative Latin scale via `@font-face` `size-adjust` (with static font files, you can also map a slightly lighter cut to the body `font-weight` descriptor if scaled-up Latin strokes look heavier than surrounding hanzi; variable fonts cannot be remapped this way). Adjust element-level `font-size` and `font-weight` directly only on isolated or separately wrapped Latin elements.
- **Space scripts cleanly**: Keep spacing between CJK characters and Latin letters or digits subtle (no wider than `1/4` em). Treat CSS `text-autospace: normal` (supported in Chrome 140+, Safari 18.4+, Firefox 145+, off by default) as progressive enhancement — older browsers simply omit the gap. If identical spacing across older browsers is required, keep manual spaces consistently across the copy instead; do not rewrite an existing project's copy spacing conventions unless asked.
- **Compensate centered full-width punctuation (Simplified Chinese)**: Simplified Chinese full-width trailing stops such as `。` sit bottom-left inside a `1em` box with `~0.5em` built-in trailing whitespace, pulling centered headings visually left (Traditional Chinese fonts center the stop and need no offset). For fixed centered display lines ending in full-width punctuation, exclude or offset that `~0.5em` width in layout (for example, place the stop in an out-of-flow `position: absolute; left: 100%` `<span>` on a `position: relative; display: inline-block` wrapper, or compensate with `margin-inline-end: -0.5em`, or `text-indent: 0.5em` for single-line headings only); do not rely on CSS `hanging-punctuation`, which lacks cross-browser support (unsupported in Chromium and Firefox).
- **Protect fixed Chinese phrases selectively**: Because browsers can wrap between almost any two hanzi, wrap key multi-character terms in fixed marketing or hero copy with `white-space: nowrap`. Audit from start to end across wide, medium, and narrow viewports because protecting an earlier word shifts subsequent breaks. Leave dynamic lists and user-generated text to natural wrapping, keeping only numbers and units bound with `&nbsp;`.

## Web Font Loading and CLS

- **Calibrate fallback metrics to limit FOUT-driven CLS**: Under `font-display: swap`, swapping from fallback to web font causes FOUT, and width or metric mismatches trigger re-wrapping and Cumulative Layout Shift (CLS). Define a dedicated fallback `@font-face` (using `src: local(...)`) with `size-adjust`, `ascent-override`, and `descent-override` to match the target web font (tools such as Fontaine, Capsize, or `next/font` can generate these metrics). Safari before 27.3 ignores `ascent-override` and `descent-override` and applies only `size-adjust`, so verify vertical metrics in Safari separately.
- **Minimize CJK font payloads**: Subset CJK fonts to the exact glyphs used on static or fixed-copy pages (landing pages, docs). On dynamic sites, split fonts with `unicode-range` so browsers download slices on demand.
- **Prevent single-glyph CJK downloads**: Even one CJK character styled with a CJK web font triggers downloading its entire `unicode-range` chunk (for example, a `中` language-switcher label on an English page). Style isolated CJK UI controls with a system font stack or render them as inline SVG to avoid the extra network request.

## Render Verification

- **Verify rendered typography**: Inspect the actual rendered text in a browser across standard desktop and narrow/mobile viewports (and across the font-load transition when web fonts are used). Check measure, descender clearance under `overflow: hidden`, heading/paragraph wrapping, inline code and CJK–Latin optical alignment, and layout stability on font swap.
- **Report verification gaps honestly**: If the current environment cannot render or inspect the live page in a browser, explicitly state which visual checks remain unverified; never fabricate visual verification results.
