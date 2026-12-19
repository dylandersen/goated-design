# Bencho • Give input a predictable response

[Try a chapter editor](../examples/bencho.html) · [Scrubber](https://bencho.dev/blocks/scrubber) · [Hold to delete](https://bencho.dev/blocks/hold-delete) · [Voice recording](https://bencho.dev/blocks/goo-record) · [Bench](https://bencho.dev/bench)

Bencho presents interactions as adjustable systems. Separate the control's hit geometry, the visual reaction and the actual commit. Tune one variable at a time using the same input sequence.

## A. Scrub through chapters

For a 90-second recording with chapters at 0, 18, 54 and 76 seconds, a pointer at 60% lands on 54 s. Use a native range input for keyboard controls. Draw ticks in a separate layer with pointer events disabled. Anchor chapter marks to time so resizing changes their positions proportionally. Set aria-valuetext to “54 seconds, Lighting”. Keep elapsed and remaining time widths stable.

```js
function sample(clientX, box, duration, reverse = false) {
  if (box.width <= 0 || !Number.isFinite(duration) || duration <= 0) return null
  const u = Math.min(1, Math.max(0, (clientX - box.left) / box.width))
  return duration * (reverse ? 1 - u : u)
}
function lift(distancePx, radius = 32, peak = 18) {
  const t = Math.max(0, 1 - Math.abs(distancePx) / Math.max(1, radius))
  return peak * t * t
}
```

At the center add 18 px, halfway add 4.5 px, outside add zero. Use distance to the current pointer for hover and distance to the thumb for keyboard. Keep the selected instant distinct from the hover preview. Draw the immediate preview on input. Seek a remote player on commit and ignore stale preview responses. If seeking continuously is essential, coalesce by frame and flush the final value.

## B. Separate intent from commitment

For an archive action with a hold gesture, keep a regular “Review archive” path. Both paths open the same confirmation if the action cannot be undone. Give the user the affected item count. A hold timer should never determine authorization.

| Event | Response |
| --- | --- |
| Primary pointer down | Capture this pointer, record a monotonic start time |
| Move outside allowed area | Cancel even if capture keeps events arriving |
| Frame while held | Paint clamp(elapsed / duration, 0, 1) |
| Release before threshold | Reset logical progress immediately |
| Release after threshold | Commit once through the shared action |
| Escape, blur, pointercancel, capture loss, hidden page | Cancel and discard timer |
| Server failure | Restore action with context and retry |

Filter repeat keystrokes and secondary pointers. Avoid registering a second commit on the synthetic click after release. A decorative rewind can continue after logical cancellation. A new hold always starts at zero. Test holding while the tab becomes hidden.

## C. Record audio

A round mic can expand into a strip containing elapsed time, stop and discard. Reserve room for the strip before permission is requested. Model idle → requesting → recording → processing → preview. Store the captured media separately from the timer. If permission resolves after navigation, stop the tracks. Keep the preview on upload failure. A user who taps stop when the device disconnects should still get one terminal event.

## D. Tune feel with a repeatable comparison

Try radii of 16, 32 and 64 px at the same tick density. On sparse marks a small radius may leave a dead zone. On dense marks a large radius can obscure the selected point. Try 1× and 2× zoom, touch scrolling across the control and a drag that ends outside it. Preserve vertical page scrolling on horizontal custom controls with touch-action: pan-y. Never use sound as the only chapter cue.
