# Field notes and original examples

The examples below are adaptations. Open [Studio](studio.html) for eleven interactive studies. Search [the index](catalog.tsv) for additional names. See [sources](sources.md) for further reading.

## 1 · Awesmos — compose the page around the proof

[In-depth guide](guides/awesmos.md) · [Working example](examples/awesmos.html)

[Feature Bento](https://awesmos.com/?component=feature-bento) distributes small working examples across a section. [Orbit Hero](https://awesmos.com/?component=orbit-hero) keeps the message readable while media moves around it. Choose a template for page order, a block for a section, a component for one interaction.

**Try a photo delivery page.** Replace six identical feature tiles with one wide filmstrip showing a selection and a narrow column containing the delivery title, count and action. On narrow screens put the title first, then the strip, then the action. Use the selected frame as the next section’s opening image. If the strip already moves, keep the heading stationary. Use a real preview or an honest sample. Reserve the media ratio before it loads.

**Test** whether a visitor can identify the deliverable and take the next step with animation paused. For a table-heavy internal tool start with §8 instead.

## 2 · OrbUI — one place for agent state

[In-depth guide](guides/orbui.md) · [Working example](examples/orbui.html)

[Tool Call](https://orbui.dev/components/tool-call), [Agent Steps](https://orbui.dev/components/agent-steps) and [Streaming Text](https://orbui.dev/components/streaming-text) separate execution, progress and output. Map real events to the smallest visible change.

| Event | Stable status slot | Available action |
| --- | --- | --- |
| Request accepted | Waiting | Cancel if supported |
| Tool starts | Checking 12 files | Stop if supported |
| First output | Keep step history collapsed and append answer in place | Stop |
| Tool fails | Name failed step and retain draft | Retry failed step if safe |
| Completion | Replace activity with result count | Inspect result |

Keep one status region with polite announcements for milestones. Avoid reading each token aloud. Preserve manual scroll position when someone scrolls back. Ignore late events belonging to a cancelled run. Show observable work only. For a compact change try 180ms ease-out with a 3px translation. Reduced motion swaps the label immediately.

## 3 · Hover.dev — show what can move

[In-depth guide](guides/hover.md) · [Working example](examples/hover.html)

[Slide Tabs](https://www.hover.dev/components/tabs) suggests a shared highlight. [Spotlight Button](https://www.hover.dev/components/buttons) gives the pointer a visible response. Keep committed selection distinct from preview. Measure the highlighted item relative to the track after resize, scroll or font changes. On pointer leave restore keyboard focus or the selected item.

For a quieter version reserve the underline and expand it from the reading edge.

```css
.choice { position:relative }
.choice::after { content:""; position:absolute; inset:auto 0 0; height:2px;
  background:currentColor; transform:scaleX(0); transform-origin:left }
.choice:dir(rtl)::after { transform-origin:right }
.choice:is(:focus-visible,[aria-current="page"])::after { transform:scaleX(1) }
@media (hover:hover) { .choice:hover::after { transform:scaleX(1) } }
@media (prefers-reduced-motion:no-preference) {
  .choice::after { transition:transform 160ms ease-out }
}
```

Keep the focus outline. Never require a first tap just to expose the actual action.

## 4 · Paper Shaders — direct the eye with material

[In-depth guide](guides/paper.md) · [Working example](examples/paper.html)

Choose [Mesh Gradient](https://shaders.paper.design/mesh-gradient) for broad light, Paper Texture for grain, Halftone Dots for an editorial image or Fluted Glass for a decorative crop. Check the [shader parameters](https://shaders.paper.design/llms.txt) for your version.

**Art direction example.** In a poster crop use the page ground twice, a midtone and one warm accent. Begin with distortion 0.25, swirl 0.12, grainOverlay 0.04 and speed 0. Scrub frame until the highlight clears the text. Keep a CSS radial gradient underneath. Place text outside the filtered layer and mark decoration aria-hidden with pointer-events none. For motion, enable only when visible and allowed, with a pause option for continuous movement. Use a static fallback on graphics failure. Inspect a low-powered phone before accepting GPU work. Studio shows the CSS fallback.

## 5 · Bencho — make input and response agree

[In-depth guide](guides/bencho.md) · [Working example](examples/bencho.html)

[Chapter scrubber](https://bencho.dev/blocks/scrubber) makes nearby ticks react to proximity. [Hold to delete](https://bencho.dev/blocks/hold-delete) makes elapsed effort visible. [Voice recording](https://bencho.dev/blocks/goo-record) changes the control as the task changes.

**Scrubber recipe.** Keep a native range input. Let d be distance from the thumb in tick intervals. Render tick height as 8 + 16 × max(0, 1 − d/4)² pixels. Keep the track and hit area fixed, preview locally on input, commit expensive work once on change. Supply a meaningful aria-valuetext. Disable spring lag while dragging. For a hold gesture cancel on early release, pointer cancellation, loss of focus or Escape. Provide a conventional confirmation path for people unable to hold. Use actual recorder events to start a timer.

## 6 · Transitions.dev — preserve the anchor

[In-depth guide](guides/transitions.md) · [Working example](examples/transitions.html)

Identify the element that should stay in place as the view changes.

- A menu expands from the trigger corner. Try 250ms in and 150ms out. Recompute origin if placement flips.
- A panel keeps its leading edge related to the selected row. Try 400ms in and 350ms out for a large surface, shorter for frequent use.
- A subtle value change holds the numeral column still. Reserve the widest expected value and use tabular digits.
- For generation previews, match progress to real work and keep the final content accessible.

On reversal transition from the current position. Cancel stale close callbacks. A closing overlay must stop intercepting input and return focus appropriately. Test opening, closing and reopening before the first animation finishes. Reduced motion must reach the final state without waiting for transitionend.

## 7 · EvilCharts — design around a comparison

[In-depth guide](guides/evilcharts.md) · [Working example](examples/evilcharts.html)

Use ranked horizontal bars for a category decision, a line for a trend, a brush for selecting an interval and a Sankey only for real flows. [Chart config](https://evilcharts.com/docs/chart-config.md) ties each stable series key to one label and color across the legend, plot and tooltip.

**Example.** “Which room has capacity?” Order by free hours, print 12 h, 7 h, 3 h alongside room names and draw bars against the same zero baseline. Keep a fixed domain across filters when comparison matters. Treat missing values as unknown. If a room has no reading, show a gap and an accessible label. For a dataset with different opening hours use free percentages and disclose the denominators. Avoid smoothing that invents peaks. Provide exact values without hover, keyboard access to filters and a text or table equivalent.

Prefer the existing chart runtime. Check provider compatibility before adopting components.

## 8 · BoardUI — order the dashboard by decision

[In-depth guide](guides/boardui.md) · [Working example](examples/boardui.html)

Identify the question someone needs to answer before choosing a grid.

**Example.** On a bookings dashboard put the time scope beside the page title. Lead with exceptions requiring attention. Give upcoming jobs the widest column, capacity by room the smaller column, and keep row actions aligned. A selected room filters the jobs and creates a removable filter with a count. Make the same scope apply to totals and rows. A zero count with filters offers Clear filters. A truly empty account offers its first useful action.

For narrow screens keep job, date and status visible. Move secondary metadata into details. Preserve sort, selected rows and scroll on return. Test 0 rows, 1 long name, 100 rows and a failed refresh with previous data intact.

## 9 · Originkit — coordinate a group

[In-depth guide](guides/originkit.md) · [Working example](examples/originkit.html)

Compare [Coverflow Gallery](https://www.originkit.dev/components/coverflowgallery), [Flip Gallery](https://www.originkit.dev/components/flip-gallery) and [3D Stagger Flip](https://www.originkit.dev/components/3d-stagger-flip). Use coverflow when neighboring choices matter, a flip when two faces belong to one item, and stagger for a small introductory phrase.

**Example.** A three-frame portfolio gives the selected work full contrast and crops the neighbors. Keep captions outside the transforms. Use stable item IDs, native previous and next buttons and optional swipe. Limit an entrance stagger to min(index, 4) × 35ms. Rapid navigation should render the newest selection directly. Keep the full heading accessible if decorative letters are split. In reduced motion use a static strip with a visible selected border. For repeated browsing skip the entrance entirely.
