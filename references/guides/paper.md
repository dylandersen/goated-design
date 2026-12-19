# Paper Shaders • Compose a surface in layers

[Try the CSS fallback](../examples/paper.html) · [Local controls for 30 shaders](shader-atlas.md) · [Publisher parameter reference](https://shaders.paper.design/llms.txt)

Start with the least expensive surface that gives the required silhouette. An editorial print may need only two tones and a dot grid. A product configurator may need adjustable reflections on the user's image. Decide what must remain recognizable when the effect is switched off.

## A. Lock composition before motion

Use three layers. The bottom CSS paint is always present. Put a decorative canvas above it, hidden from assistive technology with pointer events disabled. Put real text and controls in normal flow above both. Place effects inside their own clipped layer so focus rings can escape. Reserve the final height before initializing graphics.

For a warm stock and cool ink poster, start with these original values for [Mesh Gradient](https://shaders.paper.design/mesh-gradient).

```js
const proof = {
  colors: ["#fff2d7", "#fff2d7", "#19d6ad", "#1442c7"],
  speed: 0, frame: 3400, distortion: 0.22, swirl: 0.1,
  grainMixer: 0.08, grainOverlay: 0.025
}
```

Keep the palette fixed while testing several frames. Inspect the crop at both extremes of the container. If the lightest spot crosses a white caption, first move the crop, then provide a solid caption plate. Darkening the entire image as a first response can erase the material. Compare the same frame with grain off. Shape breakup and final surface grain solve different problems.

## B. Tune a physical reference

- **Reeded glass on a cover.** Use broad ribs for a thumbnail. Sweep the highlight direction until it agrees with the photographed lighting. Mask an undistorted patch for a recognizable mark. Test the cover at actual list size.
- **Newspaper portrait.** Crop a high-contrast image before sampling. Set screen size while checking eyes and mouth. If the texture shimmers during scroll, increase dot spacing and stop animating scale. Use a pre-rendered asset for fixed artwork.
- **Quiet technical grid.** Set gap from the typographic rhythm. Reduce fill contrast before reducing dot radius. Keep lines away from chart ticks. Remove the grid entirely behind small numeric text.
- **Activity halo.** Bind presence to a real pending operation. Render a named status independently. Stop at a stable frame on completion and use a plain outline when motion is reduced.

## C. Gate work explicitly

```js
function watchSurface(node, setPlaying) {
  let visible = false
  const quiet = matchMedia("(prefers-reduced-motion: reduce)")
  const update = () => setPlaying(visible && !document.hidden && !quiet.matches)
  const observer = new IntersectionObserver(([entry]) => {
    visible = entry.isIntersecting
    update()
  })
  observer.observe(node)
  document.addEventListener("visibilitychange", update)
  quiet.addEventListener("change", update)
  update()
  return () => {
    observer.disconnect()
    document.removeEventListener("visibilitychange", update)
    quiet.removeEventListener("change", update)
    setPlaying(false)
  }
}
```

Combine this gate with the user's pause setting. Use the installed renderer's actual pause API. Setting CSS opacity to zero can leave GPU work running. Release textures and observers when removing the surface. Recover from failed image decode or lost context by revealing the fallback.

**Cost check.** A 1200 × 600 surface at pixel ratio 3 shades 6.48 million pixels per pass. At 1.5 it shades 1.62 million. Compare the difference on the target device before sacrificing the layout. Keep one live preview in a gallery and use stills elsewhere.
