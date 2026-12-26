---
name: ui-baseline
description: "Theme-agnostic web UI baseline covering layout hierarchy, typographic contrast, spatial proximity, spacing grid, radius geometry, progressive interactions, desktop menus, and real-browser render verification. Use standalone when building, restyling, or polishing web pages, components, or typography (e.g., UI 基线, 默认设计规范), and ALWAYS load alongside the `ui` skill whenever `ui` is triggered. Not for backend logic, data pipelines, or print/PDF document typesetting."
---

# UI Baseline

## Scope and Precedence

- **Theme-agnostic**: This baseline governs universal layout structure, typographic hierarchy, spatial rhythm, interaction quality, and render verification. It does not prescribe color schemes, font families, or icon libraries (leave those to project conventions or the `ui` skill).
- **Precedence**: Applies standalone or alongside the `ui` skill. When a repository already defines a design system that conflicts with specific numeric defaults (such as spacing scale, corner radius range, or type scale), follow the repository's tokens while preserving structural restraint, interaction stability, and real-browser render verification. When loaded alongside `ui-typography`, defer to `ui-typography` for detailed type scale steps, line-height/tracking, wrapping, CJK–Latin typesetting, and web font loading.
- **Incremental polish**: When polishing an existing interface (rather than building, restyling, or redesigning it), preserve its existing visual style, content, functionality, and interaction logic. Apply these guidelines within the requested scope (leaving established chrome, copy, resting controls, and density untouched unless targeted), limit structural changes to the minimum needed, and avoid restructuring unrelated layout.

## Layout and Information

- **No nested containers or decorative chrome**: Avoid boxes inside boxes, nested cards, redundant bordered wrappers, colored accent borders/hairlines, decorative dividers, and decorative dots (reserve dots strictly for real live states such as online, running, or alert).
- **Minimal UI copy**: Omit decorative or marketing taglines, redundant subtitles, stacked eyebrows/captions/metadata rows, cluttered secondary badges/labels, and explanatory prose narrating the interface. Keep only functional microcopy that prevents user error or communicates state (e.g., form validation errors, empty-state prompts, destructive action confirmations).
- **Hierarchy through structure**: Distinguish content hierarchy using typographic alignment, spacing, type scale, and subtle surface shifts rather than framing every block with hairline borders or explanatory text.
- **Single primary action**: Reserve the highest visual emphasis (such as primary button styling or accent fill) for the single most important action in each view or group; keep competing actions visually secondary.

## Typography and Contrast

- **Weight and contrast**: Give headings heavier weight and higher contrast against the background; give body and secondary text lighter weight and lower contrast while keeping all text comfortably legible against its surface (at least WCAG AA contrast, applies to both light and dark themes).
- **Size and weight**: Default section and component headings to around `18px` bold (weight `600` or `700`), scaling page-level main headings up as hierarchy requires; compact subheadings may stay closer to body size when clearly separated by spacing. Pick body and UI text sizes on demand across `12px`–`16px` by surface density and role (for example, `15px`–`16px` for primary reading prose, `13px`–`14px` for compact UI rows/controls, never below `12px` for metadata), using weights `400`–`500` (including intermediate variable weights such as `450` when supported). For deeper typography work (measure, tracking, line breaking, optical x-height matching, CJK–Latin balance, or web font loading), load `ui-typography` on demand.
- **Numerals and alignment**: Use tabular numerals (`font-variant-numeric: tabular-nums`) for dynamic or column-aligned numbers such as tables, metrics, prices, and timers. Align mixed-size numbers with their units or currency symbols on the text baseline rather than vertical center, and vertically center icons with single-line text.
- **Restrained heading emphasis**: Avoid inserting decorative italicized foreign words or formulaic serif-italic emphasis inside headings; keep mixed-language terms strictly to real product or domain names.

## Whitespace, Grid, and Radius

- **Generous whitespace**: Set component padding and section margins to roughly `1.5×` typical page density, snapped to the `4px` grid; prefer open space over crowding, and scale proportionally tighter in high-density views such as data tables and toolbars.
- **Proximity and peer consistency**: Group elements by functional relationship, information hierarchy, and interaction flow so intra-group spacing is clearly tighter than inter-group spacing. Keep peer-level elements consistent in spacing, sizing, and alignment.
- **4px spacing grid**: Every numeric spacing value (`margin`, `padding`, `gap`) must be an integer multiple of `4px` unless repository design tokens specify otherwise. Prefer a consistent progression (such as `4`, `8`, `12`, `16`, `24`, `32`, `48`, `64px+`) over ad-hoc intermediate multiples.
- **Corner radius**: Unless the active theme explicitly calls for sharp corners, pick radii from multiples of `4px` within `4px`–`40px`, reserving `2px` for tiny compact elements (such as checkboxes, micro-badges, or inline code). Commit to roughly 3 consistent radius tiers per interface scaled by component size and hierarchy, avoiding ad-hoc values or oversized radii on ordinary surfaces. Keep nested elements close to the outer edge concentric (`outer radius ≈ inner radius + padding`); when padding is generous, pick the inner radius independently from the scale.

## Interaction and Desktop Menus

- **Reveal controls on intent**: Keep secondary action buttons hidden at rest; reveal them when the user hovers, focuses, scrolls close to, or begins interacting with the region.
- **Desktop multi-level menus**: Implement an open delay, a close delay, and a safe triangle together. When the pointer moves from parent menu A toward submenu B, form a triangle from the current pointer coordinates to the top and bottom edge endpoints of submenu B; while the pointer remains inside this triangle, keep submenu B open and defer switching to other menu items crossed along the path.

## Render Verification

- **Verify actual rendered output**: Judge by the actual rendered visuals in the browser, not by source code or computed CSS values. Check alignment, line wrapping/truncation, whitespace rhythm, stacking occlusion/overflow clipping, and key interactive states across at least standard desktop and narrow/mobile viewports.
- **Report verification gaps honestly**: If the current environment cannot render or inspect the live page in a browser, explicitly state which visual checks remain unverified; never fabricate visual verification results.
