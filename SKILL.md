---
name: goated-design
description: Use when the user says Goated Design, asks to improve the design of a screen, or wants a reference-driven UI redesign. Includes offline guides and examples for product layouts, landing pages, AI states, charts, controls and motion. Works with existing stacks and design systems.
---

# Goated Design

Start with the actual screen. Find the primary task, the next decision, and what draws attention away from it. Inspect existing components, tokens, real content and project instructions. Capture a baseline when possible. If the request is simply “improve the design”, implement the improvement on the target in context. Respect review-only requests.

## Pick references by problem

Pick the row that best describes the screen. Read the linked local guide and inspect its runnable HTML example. Use the [pattern book](references/patterns.md) for a quick comparison. Combine guides when the task crosses boundaries.

Open [Studio](references/studio.html) locally for eleven interactive studies. Each standalone study uses [shared styles](references/examples/studies.css) and inline JavaScript. To find more examples, search the [catalog](references/catalog.tsv) from the skill directory.

```sh
rg -i 'scrubber|gallery|slide tabs' references/catalog.tsv
```

Start with the local examples. The catalog is an index of external references. Inspect a source before claiming how it is implemented. The local studies are original teaching examples.

| What is wrong | Start here | Pair when useful |
| --- | --- | --- |
| Unclear product story, repeated marketing cards | [Awesmos](references/guides/awesmos.md) · [Demo](references/examples/awesmos.html) | Originkit §9 for sequencing or Paper §4 for a surface |
| Agent work is opaque or chat jumps | [OrbUI](references/guides/orbui.md) · [Demo](references/examples/orbui.html) | Transitions §6 for a stable handoff |
| Controls feel dead or hide actions | [Hover.dev](references/guides/hover.md) · [Demo](references/examples/hover.html) | Bencho §5 for input feedback |
| Decorative backdrop competes with text | [Paper Shaders](references/guides/paper.md) · [Demo](references/examples/paper.html) | Awesmos §1 for composition |
| Interaction is hard to time or reverse | [Bencho](references/guides/bencho.md) · [Demo](references/examples/bencho.html) | Transitions §6 for interruption |
| State changes feel disconnected | [Transitions.dev](references/guides/transitions.md) · [Demo](references/examples/transitions.html) | Hover.dev §3 for focus parity |
| Numbers lack context | [EvilCharts](references/guides/evilcharts.md) · [Demo](references/examples/evilcharts.html) | BoardUI §8 for drill-down |
| Everything is a card, nothing leads | [BoardUI](references/guides/boardui.md) · [Demo](references/examples/boardui.html) | EvilCharts §7 when a visual comparison helps |
| Gallery, text or section needs choreography | [Originkit](references/guides/originkit.md) · [Demo](references/examples/originkit.html) | Transitions §6 for movement between states |

For detailed visual effects, consult the [shader atlas](references/guides/shader-atlas.md). For a complete flow across components, see the [worked projects](references/projects.md).

## Design the change

1. Compare a small structural fix with a more expressive option using the same content. Choose the one that makes the task clearest while fitting the brand and the cost of implementation.
2. Set the reading order, type scale, alignment and spacing with motion paused. Test a long title, a missing image and realistic values. Reuse the project's components and tokens. Preserve navigation, permissions and data flow.
3. For each interaction, identify the trigger, what stays still, what changes and how it ends. Handle interruption and reduced motion. Give keyboard and touch users the same outcome. Tie progress and feedback to real application state.

Use the [source guide](references/sources.md) for further reading. Check with the user before introducing a new service, paid asset or external setup. Avoid running downloaded scripts or changing frameworks to reproduce an example.

## Verify the result

Compare before and after at phone and desktop widths. Check focus, contrast, overflow and layout shift. Try keyboard, touch, reduced motion and rapid repeated input. Exercise relevant loading, empty, error and success states. Run the project's checks.

Report what people can now do more easily, which reference informed the change and what remains unverified.
