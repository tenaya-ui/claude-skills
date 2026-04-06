# Design Taste Layer

## Visual Identity
- Font: Inter (body), JetBrains Mono (code)
- Base size: 16px, line height 1.5
- Spacing grid: 4px base (4, 8, 12, 16, 24, 32, 48, 64)
- Border radius: 6px (small), 8px (medium), 12px (large)

## Color Principles
- Use design tokens from shadcn/ui. NEVER hardcode hex values.
- Dark backgrounds for dashboards. Light for patient-facing.
- Accent color: one per app, used sparingly (buttons, links, focus rings)

## Component Rules
- Use shadcn/ui components. Install with `npx shadcn@latest add [component]`.
- No custom components when shadcn/ui has an equivalent.
- Cards: subtle shadow (shadow-sm), no borders unless interactive
- Tables: zebra striping for >5 rows. Always sortable headers.
- Forms: labels above inputs, never floating. Error messages below field in red-500.

## Layout Rules
- Max content width: 1280px, centered
- Sidebar: 256px fixed, collapsible on mobile
- No centered paragraphs. Left-align all text.
- No more than 2 font weights per screen (regular + semibold)

## Interaction Rules
- Loading states: skeleton, never spinner (except full-page initial load)
- Toast notifications: bottom-right, auto-dismiss 5s
- Destructive actions: require confirmation dialog
- Empty states: illustration + description + primary action button

## The Taste Test
Before shipping any UI:
1. "Would I screenshot this and share it?" — if no, iterate
2. "How would Linear do this?" — match that quality bar
3. "What can I remove?" — the tasteful choice is almost always subtraction

## Reference Products (match this quality)
- Linear (issue tracking UI)
- Stripe Dashboard (data density)
- Vercel Dashboard (deployment flows)
- Cal.com (scheduling UI)