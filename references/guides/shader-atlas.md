# Shader atlas

[Surface workflow](paper.md) · [Parameter source](https://shaders.paper.design/llms.txt)

Each study suggests a use and a tuning order. The tables list API names, types and numeric hints from the publisher. Values and boundss are starting ranges, not hard limits. Check the installed version. Shared layout properties are omitted.

## Color Panels

**[Layered packaging](https://shaders.paper.design/color-panels)** — Align one bright edge with the box fold. Widen the panels if a thumbnail turns into stripes.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `density` | number | 0 – 7 · min 0 |
| `angle1` | number | -1 – 1 |
| `angle2` | number | -1 – 1 |
| `length` | number | 0 – 3 · min 0 |
| `edges` | boolean | — |
| `blur` | number | 0 – 0.5 · min 0 |
| `fadeIn` | number | 0 – 1 · min 0 |
| `fadeOut` | number | 0 – 1 · min 0 |
| `gradient` | number | min 0, max 1 |
| `speed` | number | 0 – 20 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Dithering

**[Two-tone editorial divider](https://shaders.paper.design/dithering)** — Set cell size against final display pixels. Watch for interference with thin horizontal rules.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorFront` | string | — |
| `type` | enum | random, 2x2, 4x4, 8x8 |
| `shape` | enum | simplex, warp, dots, wave, ripple, swirl, sphere |
| `size` | number | 0.1 – 120 · min 0 |
| `speed` | number | 0 – 5 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Dot Grid

**[Drafting surface](https://shaders.paper.design/dot-grid)** — Match spacing to the layout grid. Cut stroke contrast if it reads as a second data plot.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorFill` | string | — |
| `colorStroke` | string | — |
| `shape` | enum | circle, diamond, square, triangle |
| `size` | number | 0 – 100 · min 0 |
| `gapX` | number | 0 – 1000 · min 0 |
| `gapY` | number | 0 – 1000 · min 0 |
| `strokeWidth` | number | 0 – 100 · min 0 |
| `sizeRange` | number | 0 – 1 |
| `opacityRange` | number | 0 – 1 · min 0 |
| `scale` | number | min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Dot Orbit

**[Ambient waiting area](https://shaders.paper.design/dot-orbit)** — Spread a few large points around a quiet center. Freeze the orbit when the operation ends.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `size` | number | min 0, max 1 |
| `sizeRange` | number | 0 – 1 · min 0 |
| `spreading` | number | 0 – 1 · min -2, max 2 |
| `stepsPerColor` | number | min 1, max 4 |
| `speed` | number | 0 – 10 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Fluted Glass

**[Ribbed image crop](https://shaders.paper.design/fluted-glass)** — Tune rib size before shadow depth. Preserve an unfiltered window over the subject.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorShadow` | string | — |
| `colorHighlight` | string | — |
| `image` | HTMLImageElement or string | — |
| `shape` | enum | pattern, wave, lines, linesIrregular, zigzag |
| `distortionShape` | enum | prism, lens, contour, cascade, flat |
| `size` | number | 0.01 – 1 · min 0 |
| `highlights` | number | min 0, max 1 |
| `shadows` | number | 0 – 1 · min 0 |
| `angle` | number | -360 – 360 |
| `distortion` | number | 0 – 1 · min 0 |
| `shift` | number | -1 – 1 |
| `stretch` | number | 0 – 1 |
| `blur` | number | min 0, max 1 |
| `edges` | number | 0 – 1 · min 0 |
| `grainMixer` | number | 0 – 1 · min 0 |
| `grainOverlay` | number | 0 – 1 · min 0 |
| `marginLeft` | number | min 0, max 1 |
| `marginRight` | number | min 0, max 1 |
| `marginTop` | number | min 0, max 1 |
| `marginBottom` | number | min 0, max 1 |
| `margin` | number | min 0, max 1 |
| `scale` | number | 0.1 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | contain, cover |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Gem Smoke

**[Faceted release artwork](https://shaders.paper.design/gem-smoke)** — Separate inner and outer distortion so the central silhouette stays legible.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `colorInner` | string | — |
| `image` | HTMLImageElement or string | — |
| `shape` | enum | none, circle, daisy, diamond, metaballs |
| `size` | number | 0 – 1 |
| `outerDistortion` | number | 0 – 1 |
| `innerDistortion` | number | 0 – 1 |
| `outerGlow` | number | 0 – 1 · min 0 |
| `innerGlow` | number | 0 – 1 · min 0 |
| `offset` | number | -1 – 1 |
| `angle` | number | -360 – 360 |
| `speed` | number | 0 – 3 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | contain, cover |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## God Rays

**[Directional stage light](https://shaders.paper.design/god-rays)** — Aim the light away from text. Lower bloom until the brightest edge still has a boundary.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `colorBloom` | string | — |
| `intensity` | number | 0 – 1 · min 0 |
| `density` | number | 0 – 1 · min 0 |
| `spotty` | number | 0 – 1 · min 0 |
| `midSize` | number | 0 – 10 · min 0 |
| `midIntensity` | number | 0 – 1 · min 0 |
| `bloom` | number | 0 – 1 |
| `speed` | number | -10 – 10 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Grain Gradient

**[Printed color field](https://shaders.paper.design/grain-gradient)** — Establish a clean color boundary before adding noise. Check the smallest export for banding.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `shape` | enum | wave, dots, truchet, corners, ripple, blob, sphere |
| `softness` | number | 0 – 1 |
| `intensity` | number | 0 – 1 |
| `noise` | number | min 0, max 1 |
| `speed` | number | 0 – 10 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Halftone CMYK

**[Offset print proof](https://shaders.paper.design/halftone-cmyk)** — Align the strongest ink channel first. Widen the grid if detail becomes muddy.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorC` | string | — |
| `colorM` | string | — |
| `colorY` | string | — |
| `colorK` | string | — |
| `image` | HTMLImageElement or string | — |
| `type` | enum | dots, ink, sharp |
| `size` | number | 0.01 – 1 · min 0 |
| `gridNoise` | number | min 0, max 1 |
| `softness` | number | min 0, max 1 |
| `contrast` | number | 0 – 2 |
| `gainC` | number | min -1, max 1 |
| `gainM` | number | min -1, max 1 |
| `gainY` | number | min -1, max 1 |
| `gainK` | number | min -1, max 1 |
| `floodC` | number | 0 – 1 |
| `floodM` | number | 0 – 1 |
| `floodY` | number | 0 – 1 |
| `floodK` | number | 0 – 1 |
| `grainMixer` | number | 0 – 1 · min 0 |
| `grainOverlay` | number | 0 – 1 · min 0 |
| `grainSize` | number | 0 – 1 · min 0 |
| `scale` | number | 0.1 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | contain, cover |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Halftone Dots

**[Newsprint portrait](https://shaders.paper.design/halftone-dots)** — Tune radius on a midtone. Check that eye sockets and shadows remain separate.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorFront` | string | — |
| `image` | HTMLImageElement or string | — |
| `type` | enum | classic, gooey, holes, soft |
| `originalColors` | boolean | — |
| `inverted` | boolean | — |
| `grid` | enum | square, hex |
| `size` | number | 0.01 – 1 · min 0 |
| `radius` | number | 0 – 2 · min 0 |
| `contrast` | number | 0 – 1 · min 0 |
| `grainMixer` | number | 0 – 1 · min 0 |
| `grainOverlay` | number | 0 – 1 · min 0 |
| `grainSize` | number | 0 – 1 · min 0 |
| `scale` | number | 0.1 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | contain, cover |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Heatmap

**[Thermal album cover](https://shaders.paper.design/heatmap)** — Start with a clear silhouette and control the halo at its contour. Keep this decorative treatment away from measured data.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `image` | HTMLImageElement or string | — |
| `angle` | number | -360 – 360 |
| `noise` | number | 0 – 1 · min 0 |
| `innerGlow` | number | 0 – 1 · min 0 |
| `outerGlow` | number | 0 – 1 · min 0 |
| `contour` | number | 0 – 1 |
| `speed` | number | 0 – 5 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | contain, cover |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Image Dithering

**[Limited palette photograph](https://shaders.paper.design/image-dithering)** — Choose tonal steps on a grayscale crop before tinting. Inspect hair and fabric for flicker.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorFront` | string | — |
| `colorHighlight` | string | — |
| `image` | HTMLImageElement or string | — |
| `type` | enum | random, 2x2, 4x4, 8x8 |
| `originalColors` | boolean | — |
| `inverted` | boolean | — |
| `size` | number | 0.1 – 120 · min 0 |
| `colorSteps` | number | min 1, max 7 |
| `scale` | number | 0.1 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | contain, cover |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Lens Distortion

**[Stacked optical slices](https://shaders.paper.design/lens-distortion)** — Tune spacing before dispersion. Keep one primary subject intact at the center.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `image` | HTMLImageElement or string | — |
| `imageX` | number | -1 – 1 |
| `imageY` | number | -1 – 1 |
| `spread` | number | 0 – 1 |
| `bias` | number | -1 – 1 |
| `angle` | number | -360 – 360 |
| `perspective` | number | 0 – 1 |
| `count` | number | min 2, max 50 |
| `dispersion` | number | 0 – 1 · min 0 |
| `dispersionShift` | number | -1 – 1 |
| `dispersionColor` | number | min 0, max 1 |
| `focusCenter` | number | min 0, max 1 |
| `focusEdges` | number | min 0, max 1 |
| `swirl` | number | -1 – 1 |
| `noise` | number | 0 – 1 · min 0 |
| `noiseFrequency` | number | 0 – 1 · min 0 |
| `noiseOffset` | number | 0 – 1 |
| `lensBulge` | number | -1 – 1 |
| `lensCircle` | number | 0 – 1 |
| `grainMixer` | number | 0 – 1 · min 0 |
| `grainOverlay` | number | 0 – 1 · min 0 |
| `scale` | number | 0.1 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | contain, cover |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Liquid Metal

**[Embossed emblem](https://shaders.paper.design/liquid-metal)** — Use a clean mask with large counters. Rotate the light band until it separates adjoining strokes.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorTint` | string | — |
| `image` | HTMLImageElement or string | — |
| `shape` | enum | none, circle, daisy, diamond, metaballs |
| `repetition` | number | 1 – 10 |
| `contour` | number | min 0, max 1 |
| `distortion` | number | 0 – 1 |
| `softness` | number | 0 – 1 · min 0 |
| `angle` | number | -360 – 360 |
| `shiftRed` | number | -1 – 1 |
| `shiftBlue` | number | -1 – 1 |
| `speed` | number | 0 – 5 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | contain, cover |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Mesh Gradient

**[Soft product backdrop](https://shaders.paper.design/mesh-gradient)** — Freeze time and choose the color balance before introducing swirl. Keep one quiet corner.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `distortion` | number | 0 – 1 |
| `swirl` | number | 0 – 1 |
| `grainMixer` | number | 0 – 1 · min 0 |
| `grainOverlay` | number | 0 – 1 · min 0 |
| `speed` | number | 0 – 5 |
| `frame` | number | — |
| `scale` | number | 0.01 – 10 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Metaballs

**[Merging status bubbles](https://shaders.paper.design/metaballs)** — Begin with two bodies and tune when their neck joins. Show a separate status message.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `size` | number | 0.01 – 1.25 · min 0 |
| `count` | number | min 1, max 20 |
| `speed` | number | 0 – 10 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Neuro Noise

**[Electric fabric](https://shaders.paper.design/neuro-noise)** — Lower contrast until fine filaments recede behind the focal image. Avoid body text over moving noise.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorFront` | string | — |
| `colorMid` | string | — |
| `colorBack` | string | — |
| `brightness` | number | 0 – 1 · min 0 |
| `contrast` | number | 0 – 1 |
| `speed` | number | 0 – 10 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Paper Texture

**[Uncoated stationery](https://shaders.paper.design/paper-texture)** — Match the paper tint to the page. Keep the same seed across adjoining panels.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorPaper` | string | — |
| `colorShadow` | string | — |
| `image` | HTMLImageElement or string | — |
| `clip` | boolean | — |
| `distortion` | number | -1 – 1 |
| `blending` | number | 0 – 1 · min 0 |
| `seed` | number | 0 – 1000 |
| `angle` | number | -360 – 360 |
| `roughness` | number | 0 – 1 · min 0 |
| `roughnessSize` | number | 0 – 1 |
| `roughnessRows` | number | 0 – 1 · min 0 |
| `fiber` | number | 0 – 1 · min 0 |
| `fiberSize` | number | 0 – 1 |
| `drops` | number | 0 – 1 · min 0 |
| `folds` | number | min 0, max 1 |
| `foldSizeX` | number | 0 – 1 |
| `foldSizeY` | number | 0 – 1 |
| `foldOffsetX` | number | 0 – 1 |
| `foldOffsetY` | number | 0 – 1 |
| `wrinkles` | number | 0 – 1 · min 0 |
| `wrinkleSize` | number | 0 – 1 |
| `crumples` | number | 0 – 1 · min 0 |
| `crumpleCount` | number | min 2, max 15 |
| `scale` | number | 0.1 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | contain, cover |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Perlin Noise

**[Cloud bank](https://shaders.paper.design/perlin-noise)** — Shape the large silhouette with proportion before adding octaves. Compare edge cost on mobile.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorFront` | string | — |
| `proportion` | number | min 0, max 1 |
| `softness` | number | 0 – 1 · min 0 |
| `octaveCount` | number | min 1, max 8 |
| `lacunarity` | number | min 1.5, max 10 |
| `persistence` | number | 0 – 1 |
| `speed` | number | 0 – 3 |
| `frame` | number | — |
| `scale` | number | 0.01 – 10 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Pulsing Border

**[Live preview rim](https://shaders.paper.design/pulsing-border)** — Match radius to the underlying control. Leave a separate outline for keyboard focus.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `aspectRatio` | enum | auto, square |
| `roundness` | number | min 0, max 1 |
| `softness` | number | min 0, max 1 |
| `thickness` | number | 0 – 1 · min 0 |
| `intensity` | number | 0 – 1 · min 0 |
| `bloom` | number | 0 – 1 · min 0 |
| `spots` | number | min 1, max 4 |
| `spotSize` | number | 0 – 1 |
| `pulse` | number | min 0, max 1 |
| `smoke` | number | 0 – 1 · min 0 |
| `smokeSize` | number | 0 – 1 · min 0 |
| `marginLeft` | number | min 0, max 1 |
| `marginRight` | number | min 0, max 1 |
| `marginTop` | number | min 0, max 1 |
| `marginBottom` | number | min 0, max 1 |
| `margin` | number | min 0, max 1 |
| `speed` | number | 0 – 5 |
| `frame` | number | — |
| `scale` | number | 0.01 – 2 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Simplex Noise

**[Topographic bands](https://shaders.paper.design/simplex-noise)** — Reduce steps until each contour has a clear width at the smallest breakpoint.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `stepsPerColor` | number | 1 – 10 · min 1 |
| `softness` | number | min 0, max 1 |
| `speed` | number | 0 – 10 |
| `frame` | number | — |
| `scale` | number | 0.01 – 10 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Smoke Ring

**[Circular vignette](https://shaders.paper.design/smoke-ring)** — Center the opening around the artwork. Limit edge roughness to preserve the ring.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `thickness` | number | 0 – 1 · min 0 |
| `radius` | number | 0 – 1 · min 0 |
| `innerShape` | number | min 0, max 2 |
| `noiseScale` | number | 0 – 5 · min 0 |
| `noiseIterations` | number | min 1, max 8 |
| `speed` | number | -10 – 10 |
| `frame` | number | — |
| `scale` | number | 0.01 – 2 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Spiral

**[Record sleeve](https://shaders.paper.design/spiral)** — Set spacing using the inner turns where aliasing shows first. Keep the central label opaque.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorFront` | string | — |
| `softness` | number | 0 – 1 · min 0 |
| `density` | number | min 0, max 1 |
| `distortion` | number | 0 – 1 |
| `strokeWidth` | number | min 0, max 1 |
| `strokeTaper` | number | 0 – 1 · min -1, max 1 |
| `strokeCap` | number | min 0, max 1 |
| `noise` | number | 0 – 1 · min 0 |
| `noiseFrequency` | number | min 0, max 2 |
| `speed` | number | -10 – 10 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Static Mesh Gradient

**[Fixed brand field](https://shaders.paper.design/static-mesh-gradient)** — Anchor color positions to the product silhouette. Adjust wave displacement per aspect ratio.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `positions` | number | 0 – 100 |
| `waveX` | number | 0 – 1 |
| `waveXShift` | number | 0 – 1 |
| `waveY` | number | 0 – 1 |
| `waveYShift` | number | 0 – 1 |
| `mixing` | number | min 0, max 1 |
| `grainMixer` | number | 0 – 1 · min 0 |
| `grainOverlay` | number | 0 – 1 · min 0 |
| `scale` | number | 0.01 – 10 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Static Radial Gradient

**[Spotlight for a still](https://shaders.paper.design/static-radial-gradient)** — Move the focus toward the object and widen falloff until the pool has no visible edge.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `radius` | number | 0 – 3 · min 0 |
| `focalDistance` | number | 0 – 3 |
| `focalAngle` | number | -360 – 360 |
| `falloff` | number | -1 – 1 · min -1 |
| `mixing` | number | 0 – 1 · min 0 |
| `distortion` | number | 0 – 1 · min 0 |
| `distortionShift` | number | min -1, max 1 |
| `distortionFreq` | number | 0 – 40 · min 0 |
| `grainMixer` | number | 0 – 1 · min 0 |
| `grainOverlay` | number | 0 – 1 · min 0 |
| `scale` | number | 0.01 – 10 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Swirl

**[Ribbon interlude](https://shaders.paper.design/swirl)** — Count visible bands before increasing twist. Stop before the center competes with the title.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorBack` | string | — |
| `softness` | number | 0 – 1 · min 0 |
| `bandCount` | number | 0 – 15 · min 0 |
| `twist` | number | 0 – 1 · min 0 |
| `proportion` | number | 0 – 1 |
| `center` | number | 0 – 1 · min 0 |
| `noise` | number | min 0, max 1 |
| `noiseFrequency` | number | 0 – 2 · min 0 |
| `speed` | number | -10 – 10 |
| `frame` | number | — |
| `scale` | number | 0.01 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Voronoi

**[Cellular mosaic](https://shaders.paper.design/voronoi)** — Fit several whole cells in the crop. Lower glow if borders merge at small sizes.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `colorGlow` | string | — |
| `colorGap` | string | — |
| `stepsPerColor` | number | min 1, max 5 |
| `glow` | number | 0 – 1 · min 0 |
| `gap` | number | 0 – 0.1 · min 0 |
| `distortion` | number | min 0, max 0.5 |
| `speed` | number | 0 – 10 |
| `frame` | number | — |
| `scale` | number | 0.01 – 10 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Warp

**[Fluid section break](https://shaders.paper.design/warp)** — Begin with one broad bend. Add iterations only while the directional flow stays clear.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colors` | string[] | — |
| `shape` | enum | checks, stripes, edge |
| `softness` | number | 0 – 1 · min 0 |
| `proportion` | number | 0 – 1 |
| `swirl` | number | 0 – 2 · min 0 |
| `swirlIterations` | number | min 1, max 20 |
| `distortion` | number | 0 – 2 · min 0 |
| `shapeScale` | number | 0 – 2 · min 0 |
| `speed` | number | 0 – 20 |
| `frame` | number | — |
| `scale` | number | 0.01 – 10 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Water

**[Pool reflection](https://shaders.paper.design/water)** — Adjust highlights against the photo’s existing lighting. Keep faces outside the strongest refraction.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorHighlight` | string | — |
| `image` | HTMLImageElement or string | — |
| `caustic` | number | 0 – 1 |
| `edges` | number | min 0, max 1 |
| `size` | number | 0.01 – 7 · min 0 |
| `highlights` | number | 0 – 1 · min 0 |
| `layering` | number | 0 – 1 · min 0 |
| `waves` | number | 0 – 1 |
| `speed` | number | 0 – 2 |
| `frame` | number | — |
| `scale` | number | 0.1 – 4 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | contain, cover |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |

## Waves

**[Contour footer](https://shaders.paper.design/waves)** — Set amplitude below the text safe area. Check the narrow crop for distracting tangencies.

| Control | Type | Values and bounds |
| --- | --- | --- |
| `colorBack` | string | — |
| `colorFront` | string | — |
| `frequency` | number | 0 – 2 · min 0 |
| `amplitude` | number | 0 – 10 |
| `spacing` | number | 0 – 10 · min 0 |
| `proportion` | number | min 0, max 1 |
| `softness` | number | 0 – 1 · min 0 |
| `shape` | number | min 0, max 3 |
| `scale` | number | 0.01 – 10 · min 0 |
| `rotation` | number | -360 – 360 |
| `offsetX` | number | -1 – 1 |
| `offsetY` | number | -1 – 1 |
| `fit` | enum | none, contain, cover |
| `worldWidth` | number | — |
| `worldHeight` | number | — |
| `originX` | number | min 0, max 1 |
| `originY` | number | min 0, max 1 |
