---
name: UI and UX Interaction Checklist
description: Use this when designing, building, or reviewing web and app interfaces, animations, buttons, modals, menus, or interactive states.
---

# UI and UX Interaction Checklist

Apply these 10 interaction and layout rules when designing, building, or reviewing user interfaces.

## Motion and Transitions
1. **Pulse to confirm:** Give action buttons a quick press-down and bounce pulse before switching to a success state (such as a green "Saved" state) instead of snapping instantly.
2. **Expand the same element:** Grow a clicked card or container into its expanded view (shared layout transition) instead of swapping it for a disconnected screen or card.
3. **Crossfade icons with a blur:** Transition between icon states with a subtle blur crossfade instead of a hard swap.
4. **Rubber-band past the edge:** Allow scrollable lists and containers to stretch slightly past their boundary and spring back instead of stopping abruptly.
5. **Reveal with masks:** Use a directional masked wipe reveal for hero cards and media entrances instead of a plain opacity fade.
6. **Frequency of use:** Skip animations on high-frequency controls (such as dropdown menus, context menus, and repeated navigation actions) so they open instantly.

## Focus, Layout, and Speed
7. **Stage the focus:** Dim the background behind modals, dialogs, and popovers so the active surface holds full visual attention.
8. **Fitts's law:** Make primary targets large and close to the user's cursor or thumb (for example, full-width modal buttons) instead of small targets tucked in a corner.
9. **Hick's law:** Trim menus and option lists down to the essential actions so users decide faster.
10. **Doherty threshold:** Respond to user input in under 400 ms using optimistic UI updates instead of waiting on the server.

## Low-Power Devices and Older Browsers
- Design every transition as progressive enhancement so core actions work cleanly without animations on older browsers or low-RAM/low-CPU devices.
- Avoid heavy blur filters, large clip-path masks, or continuous layout recalculations when hardware acceleration is limited; fall back to simple opacity or instant state changes.
- Test on constrained devices and older browser engines, and keep `prefers-reduced-motion` fallbacks instant and lightweight.

## Review Pass
- Check each new screen, modal, menu, and interactive control against items 1–10 before shipping.
- Respect `prefers-reduced-motion` when implementing motion rules 1–5.