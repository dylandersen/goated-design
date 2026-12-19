# Transitions.dev • Keep an anchor through change

[Try reversible disclosure](../examples/transitions.html) · [Menu geometry](https://transitions.dev/transitions/menu-dropdown/) · [Library](https://transitions.dev/) · [Publisher guides](https://github.com/Jakubantalik/transitions.dev/tree/main/skills)

The library distinguishes elements changing size, content swapping in a fixed slot and whole surfaces entering. Before choosing an easing curve, name what remains stable. The values below are starting points for the local examples.

## A. Map the relationship

| Change | Anchor | First experiment | Failure to watch |
| --- | --- | --- | --- |
| Menu opens | Nearest trigger corner | 0.98 → 1 scale plus opacity, 150 ms | Origin still below after placement flips |
| Inspector opens | Selected row and list scroll | 12 px from inline end, 210 ms | Background accepts stray input |
| Save resolves | Button width and baseline | Swap icon in 120 ms | Check appears before acknowledgement |
| Row expands | Top edge | Grid track 0fr → 1fr, 190 ms | Hidden children can still receive focus |
| Count changes | Decimal separator | Crossfade in reserved width | Rounding makes total disagree |
| Photo replaces placeholder | Image rectangle | Decode then fade over 160 ms | Old response overwrites new item |
| Back navigation | Previous list position | Reverse direction with short overlap | Lost query and focus |

For a menu compute the closest point on the final floating box to the trigger center. If the trigger is above the box, use the top edge. Clamp x to [0,width]. Recompute after collision handling and scroll. A scale on the whole overlay also scales type. For a long document, move a clipped wrapper instead.

## B. Handle reversal as normal input

Store intent separately from painted progress. A second click updates intent immediately. For a reversible CSS transition, change the target class without resetting inline styles. Move focus out before making a closing subtree inert. Avoid timeouts that unmount a panel while it is reopening. For work that must wait for paint, invalidate old completions.

```js
function disclosure(button, panel) {
  let revision = 0
  return async function setOpen(open) {
    const mine = ++revision
    if (!open && panel.contains(document.activeElement)) button.focus()
    button.setAttribute("aria-expanded", String(open))
    panel.inert = !open
    panel.dataset.open = String(open)
    const running = panel.getAnimations().filter(a => a instanceof CSSTransition)
    await Promise.allSettled(running.map(a => a.finished))
    if (mine !== revision) return
    panel.dataset.settled = String(open)
  }
}
```

Keep this panel mounted with CSS defining both states. Filter to the component's finite transitions. No animations means the wait resolves immediately. Avoid using transitionend as the sole mechanism for correctness. Use a native dialog or the project's accessible modal primitive for modal focus containment and dismissal.

## C. Reorder a queue

Measure old rectangles by persistent ID. Commit the new DOM order. Measure new rectangles in a second pass. Animate each surviving row from translate(old.left − new.left, old.top − new.top) to zero. Read every rectangle before writing transforms. Skip new IDs and zero distances. Give hover effects a nested wrapper so transforms do not fight. If interrupted, measure the currently painted positions before cancelling old animations. Skip the entire measurement pass for reduced motion or a virtualized list with recycled nodes.

## D. Debug by freezing time

At frame zero, check for a flash of the final state. At halfway, check clipped shadows, overlapping labels and duplicate pointer targets. At rest, check for a leftover transform creating an unexpected stacking context. Toggle rapidly, dismiss with Escape and change motion preference halfway. Verify the last intent wins and focus lands exactly once.
