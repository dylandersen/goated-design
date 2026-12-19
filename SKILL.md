---
name: goated-design
description: Use when the user says Goated Design, asks to improve the design of a screen, or wants a reference-driven UI redesign. Includes offline guides and examples for product layouts, landing pages, AI states, charts, controls and motion. Works with existing stacks and design systems.
---

# Goated Design

Start with the actual screen. Find the primary task, the next decision, and what draws attention away from it. Inspect existing components, tokens, real content and project instructions. Capture a baseline when possible. If the request is simply “improve the design”, implement the improvement on the target in context. Respect review-only requests.

## Pick references by problem

Pick the row that best describes the screen. Read that section of the [pattern book](references/patterns.md) and add a second only if it solves a separate problem.

Open [Studio](references/studio.html) locally to try the poster gallery and availability dashboard. To find more examples, search the [catalog](references/catalog.tsv) from the skill directory.

```sh
rg -i 'scrubber|gallery|slide tabs' references/catalog.tsv
```

The catalog lists names and links. Inspect the example before drawing conclusions about its implementation.

| What is wrong | Start here | Pair when useful |
| --- | --- | --- |
| Unclear product story, repeated marketing cards | Awesmos §1 | Originkit §9 for sequencing or Paper §4 for a surface |
| Agent work is opaque or chat jumps | OrbUI §2 | Transitions §6 for a stable handoff |
| Controls feel dead or hide actions | Hover.dev §3 | Bencho §5 for input feedback |
| Decorative backdrop competes with text | Paper Shaders §4 | Awesmos §1 for composition |
| Interaction is hard to time or reverse | Bencho §5 | Transitions §6 for interruption |
| State changes feel disconnected | Transitions.dev §6 | Hover.dev §3 for focus parity |
| Numbers lack context | EvilCharts §7 | BoardUI §8 for drill-down |
| Everything is a card, nothing leads | BoardUI §8 | EvilCharts §7 when a visual comparison helps |
| Gallery, text or section needs choreography | Originkit §9 | Transitions §6 for movement between states |

## Design the change

1. Compare a small structural fix with a more expressive option using the same content. Choose the one that makes the task clearest while fitting the brand and the cost of implementation.
2. Set the reading order, type scale, alignment and spacing with motion paused. Test a long title, a missing image and realistic values. Reuse the project's components and tokens. Preserve navigation, permissions and data flow.
3. For each interaction, identify the trigger, what stays still, what changes and how it ends. Handle interruption and reduced motion. Give keyboard and touch users the same outcome. Tie progress and feedback to real application state.

Use the [source guide](references/sources.md) for further reading. Check with the user before introducing a new service, paid asset or external setup. Avoid running downloaded scripts or changing frameworks to reproduce an example.

## Verify the result

Compare before and after at phone and desktop widths. Check focus, contrast, overflow and layout shift. Try keyboard, touch, reduced motion and rapid repeated input. Exercise relevant loading, empty, error and success states. Run the project's checks.

Report what people can now do more easily, which reference informed the change and what remains unverified.
