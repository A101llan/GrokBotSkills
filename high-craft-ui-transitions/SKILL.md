---
name: High-Craft UI Transitions
description: Use this when adding high-craft UI micro-transitions such as theme wipes, number odometers, text decode, drag lift, avatar fan-out, toast stacks, swipe actions, checkmark draws, carousel depth, or delete collapse.
---

# High-Craft UI Transitions

Apply these 10 micro-transitions when building polished web and app interfaces, theme switches, lists, notifications, carousels, and feedback states.

## Theme, Numbers, and Headlines
1. **Dark-mode wipe:** Expand a circular mask of the new theme outward from the toggle's exact coordinates like spreading ink instead of flipping colors instantly.
2. **Number odometer:** Roll each digit column vertically (old digits slide up and fade out while new digits slide up from below) and shift commas smoothly as digit count changes.
3. **Text decode:** Scramble headline characters with cycling accent-colored ASCII symbols before locking each letter sequentially into the final readable text.

## Lists, Avatars, and Notifications
4. **Drag lift:** Scale a held list item up slightly with a growing drop shadow while neighboring items part around it, then settle it flat on release.
5. **Avatar fan-out:** Spread overlapping circular avatars smoothly outward along the X-axis on hover so every avatar becomes fully visible.
6. **Toast stack:** Compress multiple notifications into a 3D scaled-down pile showing depth, then expand them to 100% scale in an evenly spaced vertical list on hover.
7. **Swipe actions:** Slide a list row horizontally to reveal action buttons (such as Archive and Delete) whose widths stretch smoothly behind the row before snapping into place.

## Feedback, Media, and Removal
8. **Checkmark draw:** Animate an SVG circle stroke clockwise until it closes, then immediately draw the checkmark path inside from left to vertex to top-right.
9. **Carousel depth:** Keep the centered card at 100% scale, full opacity, and sharp while adjacent side cards shrink (~80%), dim, and blur; swap focus smoothly on drag.
10. **Delete collapse:** Briefly flash a deleted row red, animate its height and opacity to zero, and smoothly shift the rows below upward to close the gap.

## Low-Power Devices and Older Browsers
- Design every transition as progressive enhancement so core actions work cleanly without animations on older browsers or low-RAM/low-CPU devices.
- Avoid heavy blur filters, large clip-path masks, or continuous layout recalculations when hardware acceleration is limited; fall back to simple opacity or instant state changes.
- Test on constrained devices and older browser engines, and keep `prefers-reduced-motion` fallbacks instant and lightweight.

## Implementation Notes
- Use GPU-composited transforms and opacity where possible so transitions stay smooth.
- Respect `prefers-reduced-motion` by providing instant or subtle opacity fallbacks when reduced motion is enabled.