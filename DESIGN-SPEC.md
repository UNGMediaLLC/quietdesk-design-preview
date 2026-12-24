# Quiet Desk interface specification

Retain the Workbench title bars, paper surfaces, green controls and amber feedback. The animated desk carries the visual identity; the surrounding interface makes the five stops easy to read and navigate.

## Reference decisions

- [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/accessibility): primary guide. Clear hierarchy, visible focus, readable text, ample targets, safe-area awareness, and a usable reduced-motion experience. Use 48 CSS px as the project's control minimum, not as a claim that CSS pixels and Apple points are interchangeable.
- [Material 3](https://m3.material.io/foundations/layout/understanding-layout/overview): compact to expanded layouts and role-based type. Adopt reflow, not its window-class thresholds, full column grid, or type sizes.
- [Fluent 2](https://fluent2.microsoft.design/layout): 4 px spacing base and shared alignment. Adopt that base, not Fluent's component or typography metrics.
- [IBM Carbon](https://carbondesignsystem.com/elements/spacing/overview/): named spacing tokens, structured grid and role-based typography. Adopt finite tokens and shared edges, not the full 2x Grid or Carbon type scale.
- [Atlassian](https://atlassian.design/foundations/spacing/): 8 px foundation with fractional and multiple tokens; use proximity to show relationships. Adopt the grouping principle, not a second spacing scale or Atlassian text metrics.
- [Ant Design](https://ant.design/components/grid/): 24-column grid, responsive spans and gutters; useful for dense apps. Adopt predictable collapse and alignment, not the dashboard grid, breakpoint ladder or default type ramp.

## Layout and component rules

- Use one 4 px family, in root-relative units: 4, 8, 12, 16, 20, 24, 32, 48, 72 and 80. Use tighter spacing within groups than between them. Safe area, borders, artwork clearance and illustration geometry are not spacing tokens.
- One content column through 44rem. Above that, allow paired examples and multi-column content where useful. Keep the animated panels on a common rail and preserve the same reading order at every width.
- Use system sans for headings and prose, monospace for Workbench chrome and document samples. Body is 1rem with 1.55 line height; captions and chrome are .875rem. Headings use bounded responsive sizes. Keep prose near 60 characters per line where the panel permits it.
- Keep controls at least 3rem tall, distinguish links from copy, provide visible keyboard focus and retain static feedback with reduced motion. The canvas is decorative and must not intercept input.
- Review all five stops, CTA and sequence controls, pricing rows, examples and footer at narrow and wide widths. Check horizontal overflow, keyboard travel and the static reduced-motion path before publishing.
