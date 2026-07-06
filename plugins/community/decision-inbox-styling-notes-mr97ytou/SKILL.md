# Decision Inbox Styling Notes

These notes capture the approved prototype's visual language for implementation fidelity. They are not a production token contract and do not define repo architecture.

## Core CSS Tokens From Prototype

```css
:root {
  color-scheme: dark;
  --color-bg-deep: oklch(12.73% 0.0287 271.6);
  --color-bg: oklch(15.45% 0.0329 270.1);
  --color-nav: oklch(15.59% 0.0491 285.1);
  --color-well: oklch(19.43% 0.0509 287.8);
  --color-line: color-mix(in oklch, oklch(73.55% 0.0424 268.4) 18%, transparent);
  --color-line-strong: color-mix(in oklch, oklch(73.55% 0.0424 268.4) 32%, transparent);
  --color-text: oklch(96.12% 0.0182 269.1);
  --color-muted: oklch(73.55% 0.0424 268.4);
  --color-soft: oklch(55% 0.04 268.4);
  --color-agent: oklch(90.25% 0.0809 152.2);
  --color-focus: oklch(69.21% 0.1728 288.6);
  --color-data-blue: oklch(76.25% 0.1293 246.3);
  --color-waiting: oklch(87.18% 0.125 91.4);
  --color-risk: oklch(74.48% 0.159 10.6);
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 18px;
  --border-width: 1px;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --font-display: "Cormorant Garamond", Georgia, serif;
  --font-body: Inter, "SF Pro Display", "Segoe UI", system-ui, sans-serif;
  --font-mono: "JetBrains Mono", "IBM Plex Mono", ui-monospace, Menlo, monospace;
}
```

## Usage Rules

- Agent green is the primary CTA and blocking-progress signal.
- Violet/focus is secondary and should not become broad panel color.
- Metadata uses muted/soft colors and must stay secondary.
- Rows use separators, not heavy cards.
- Blocking rows use stronger separator/accent treatment, not alarm styling.
- Do not introduce charts, fake scores, analytics widgets, or confidence percentages.
- Keep primary CTAs in the row and visually close to Hermes recommendation.
- Keep drawer elevation focused and restrained.

## Typography

- Decision questions use strong sans hierarchy.
- Metadata and labels use mono uppercase sparingly.
- Display serif should not become a giant decorative headline.
- Recommendation copy should be short and readable; long rationale belongs in the drawer.

## Motion

- Drawer enter/exit: calm, quick, ease-out.
- Button hover: subtle lift or border change.
- Result state: immediate text feedback before row conceptually leaves the active list.

## Provenance

Formalized by Open Design from candidate 16372df1-c123-4ed8-beec-1e5cb0f6d0f5.
