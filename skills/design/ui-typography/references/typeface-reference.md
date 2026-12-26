# Open-Source Typeface & Typography Reference (Optional)

Optional, non-mandatory reference material adapted from *Notes by Cuvii — 字体排版* (`https://cuvii.dev/notes/zh/typography/`). Use only when a project has no established font stack or needs concrete starting presets; never override an existing design system's typefaces or reference a font family the project cannot load.

## Open-Source Web-Ready Typefaces (Optional Suggestions)

- **Product UI sans-serif**: `Inter`, `Geist` (versatile product UI starting points), `Allo`, `Atkinson Hyperlegible Next`.
- **Editorial / display serif**: `Halant`, `Lora`, `Newsreader`.
- **Monospace (code, shortcuts, versions)**: `Paper Mono`.
- **Hybrid-width writing fonts (iA Writer family)**:
  - **Mono**: all characters equal width (`1`).
  - **Duo**: widens `m` and `w` to `1.5`.
  - **Quattro**: widens `m`/`w` to `1.5` and narrows `i`/`l` to `0.5`, making long-form prose easier to read than pure monospace.

## Example Open-Source Pairings

All four pairings below use free, open-source fonts from the article's specimen examples:

| Heading / Primary | Body / Secondary | Role Split |
|---|---|---|
| `Halant` | `Inter` | Serif heading + sans body |
| `Lora` | `Geist` | Serif heading + sans body |
| `Newsreader` | `Allo` | Serif heading + sans body |
| `Inter` | `Paper Mono` | Sans UI/body + monospace code |

## Optical x-Height Reference (at `16px`)

Equal nominal `font-size` values still look different in size depending on x-height. To normalize visual size across two faces, scale by `targetSize = baseSize × (referenceXHeight / targetXHeight)` (for example, matching `Halant` to `16px` `Inter` scales `Halant` to `~19px`):

| Typeface | Approx. x-height at `16px` |
|---|---|
| `Inter` | `~8.7px` (`~55%`) |
| `Atkinson Hyperlegible Next` | `~7.9px` |
| `Halant` | `~7.3px` |
| `Newsreader` | `~7.1px` |

## Concrete Dense-UI Prose Preset (Linear-Style Reference)

Sample parameters for an issue description or dense workspace reading pane using `Inter Variable`:

- `font-size`: `15px`
- `font-weight`: `450`
- `line-height`: `1.60`
- `letter-spacing`: `-0.011em`
- `max-width`: `640px`
- Paragraph gap: `12px`

## Whole-Paragraph Line-Breaking Tools

When static editorial copy warrants higher-than-browser rag or justification quality:

- **Good Rag**: Optimizes whole-paragraph line breaks, tracking, and word spacing for ragged-right paragraphs.
- **Justif**: Whole-paragraph line-breaking engine for justified text to avoid wide word-spacing gaps on individual lines.
