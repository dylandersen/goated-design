# Hover.dev • Separate preview, focus and selection

[Try a moving indicator](../examples/hover.html) · [Tabs](https://www.hover.dev/components/tabs) · [Buttons](https://www.hover.dev/components/buttons) · [Accordions](https://www.hover.dev/components/accordions)

Slide Tabs makes the pointer's destination visible across a group. Spotlight effects respond within a single target. Expanding sections can devote more space to an active choice. Keep that visual feedback independent of the application state.

## A. Choose the correct control

| User intent | Primitive | Persistent indication |
| --- | --- | --- |
| Go to another page | Anchor with href | aria-current on current page |
| Switch one in-place panel | Tab list with associated tab panels | aria-selected and one tab stop |
| Set a single sort order | Native radio group or select | Checked option |
| Expand independent answers | Details and summary | Open disclosure |
| Invoke an action | Button | Result or pressed state for toggles |

For tabs, move focus with arrows, Home and End. Reverse horizontal direction in RTL. Activate on focus only when content is immediate. For a slow panel wait for Enter or Space. Inactive panels must leave the tab order. A site navigation bar should keep ordinary link behavior including opening in a new tab.

## B. Move a shared highlight

Place a pointer-transparent decorative element inside a positioned track. Keep a second permanent cue, such as an underline, on the true selection. Pointer entry moves the preview. On leave, use the focused item if focus is inside the group, otherwise use the selection. Clear a stale pointer preview when the keyboard takes over.

Measure trigger and track in the same coordinate space. For a scrolling track with a border, local x equals trigger.left − track.left − track.clientLeft + track.scrollLeft. For a separate inner strip use its rect and omit the scroll adjustment. A scaled parent changes viewport pixels, so prefer an untransformed inner strip or layout offsets. Measure again after font loading, localization and resize. Group reads before writes. Disable transitions during a layout recalculation.

## C. Spotlight without a tracking loop

```js
function installLight(button) {
  let frame = 0
  function move(event) {
    if (event.pointerType === "touch") return
    cancelAnimationFrame(frame)
    frame = requestAnimationFrame(() => {
      const box = button.getBoundingClientRect()
      button.style.setProperty("--x", (event.clientX - box.left) + "px")
      button.style.setProperty("--y", (event.clientY - box.top) + "px")
    })
  }
  button.addEventListener("pointermove", move)
  return () => {
    cancelAnimationFrame(frame)
    button.removeEventListener("pointermove", move)
  }
}
```

Apply a radial gradient at var(--x,50%) var(--y,50%) to a pseudo-element behind the label. Limit it to fine pointers with hover and no motion preference. Check the brightest point directly behind a thin glyph. Use a solid focus outline and an immediate pressed color. On dense tables, use a single row tint instead of a spotlight per cell.

## D. Expanding destinations

For a wide case-study strip, keep every title readable while previews expand. A large moving boundary under a stationary pointer can alternate between cards. Keep hit boxes fixed and animate the image inside each box, or commit expansion on click. On small screens use stacked disclosures. When closing an item containing focus, return focus to its trigger before hiding content.

**Stress test** a diagonal pointer exit, tabbing out of the group, first tap on touch, zoomed labels and a language change while selected. Remove all hover styling temporarily. Each destination should still be discoverable.
