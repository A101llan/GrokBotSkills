---
name: Named Website Effects
description: >-
  Use this when adding high-impact interactive website effects such as exploded
  views, before-after heroes, liquid distortion, venom buttons, spiral
  galleries, particle portraits, image accordions, ASCII animations, 3D
  parallax, or dither explosions.
---
# Named Website Effects

Apply these 10 named interactive effects when designing high-impact landing pages, product showcases, portfolios, and hero sections. Naming each effect explicitly lets AI coding tools build the exact interaction pattern.

## Scroll and Hero Effects
1. **Exploded view:** Tie scroll progress to a product or UI diagram so its layers separate into labeled sub-components as the user scrolls down, then reassemble cleanly when scrolling back.
2. **Before-after hero:** Place a draggable vertical divider across the hero section so visitors can grab and slide it left or right to compare two complete hero states in place.
3. **Liquid distortion:** Apply a smooth scroll-driven ripple or displacement transition so a hero or section photo melts organically into the next section.
4. **Dither explosion:** Render an image with fine dither dots and animate the dots bursting outward into streams of light as the user scrolls past.

## Interactive Buttons and Galleries
5. **Venom button:** Render organic tendrils that stretch from a button to pull toward the user's cursor on hover while surrounding page elements subtly react to pointer movement.
6. **Spiral gallery:** Arrange portfolio or project cards along a slow orbital spiral around a central headline instead of a flat rectangular grid.
7. **Image accordion:** Display a horizontal row of images where hovering or focusing one card expands it wide while neighboring images compress smoothly into narrow strips.

## Creative Media and Depth Effects
8. **Particle portrait:** Convert a single portrait image into a 3D cloud of points that drift, react to pointer movement, and reform into the portrait.
9. **ASCII animation:** Redraw video frames in real time using monochrome or tinted text characters so motion reads as live typography.
10. **3D parallax:** Pair a flat photograph with a depth map so foreground and background layers shift in 3D perspective as the cursor moves.

## Low-Power Devices and Older Browsers
- Treat every effect as progressive enhancement so headlines, images, links, and calls to action remain readable and usable without WebGL, Canvas, or advanced shaders.
- Detect constrained hardware (`navigator.hardwareConcurrency`, `navigator.deviceMemory`, missing WebGL context, or low FPS) and replace heavy shader, particle, dither, or real-time ASCII loops with static images or lightweight CSS transitions.
- Avoid full-screen continuous canvas redraws, heavy SVG displacement filters, and unthrottled scroll listeners on mobile and older browser engines; pause off-screen animations with `IntersectionObserver`.
- Always honor `prefers-reduced-motion: reduce` by showing the static assembled image, standard button hover, or clean grid layout instead of continuous motion.

## Implementation Notes
- Use GPU-composited transforms (`transform`, `opacity`) for layout-safe effects like image accordions, before-after dividers, and exploded-view layers.
- Keep keyboard and touch accessibility intact: make before-after dividers draggable by touch and arrow keys, and make image accordions expandable on tap or keyboard focus.
- Preload lightweight poster frames for particle portraits, depth-map parallax, and ASCII video so first paint stays fast.