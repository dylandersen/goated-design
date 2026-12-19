# Worked projects

Use these as design exercises or as acceptance tests for a real implementation. The records are fictitious. Substitute actual product events and content before shipping.

## 1. From landing page to print proof

**Brief.** A visitor needs to know whether their photograph fits a frame. The current page opens with a glowing background, three marketing claims and an auto-playing gallery. The customer cannot see a crop until checkout.

**Study sequence.** [Composition](guides/awesmos.md) → [gallery](guides/originkit.md) → [material](guides/paper.md). Run [crop](examples/awesmos.html) and [light](examples/paper.html) side by side.

### Build the static version

Use the heading “Will it fit?” and one visible photograph. Give the same photograph a clear name in the picker and proof. Lead with a landscape original and a portrait frame so clipping is obvious. A sentence under the proof should identify which edges will be lost. Keep “Use this crop” beside the frame selection. Explain print bleed separately. The trim preview needs the printer's actual specification.

| Container | Arrangement | Reason |
| --- | --- | --- |
| 1040 px | 596 px stage, 40 px gap, 404 px settings | Allows direct manipulation while reading the effect |
| 720 px | Title, stage capped at 480 px, horizontal choices, action | Leaves enough room for the image without shrinking labels |
| 320 px | One column, native select, full-width action | Makes the controls usable with localized labels |

These widths are fixtures. Choose real breakpoints at the first content collision. A 1040 px viewport with a side rail may have only 720 px available to this component.

### Implement one crop model

Store normalized focal coordinates per image. Calculate the source rectangle once for preview and export. Avoid persisting viewport pixel offsets.

```js
function crop(width, height, ratio, x = 0.5, y = 0.5) {
  if (![width, height, ratio].every(n => Number.isFinite(n) && n > 0))
    throw new RangeError("Expected positive image dimensions and aspect ratio")
  if (![x, y].every(Number.isFinite)) throw new RangeError("Invalid focus")
  const w = Math.min(width, height * ratio)
  const h = Math.min(height, width / ratio)
  const clamp = (n, max) => Math.max(0, Math.min(n, max))
  return { x: clamp(x * width - w / 2, width - w),
           y: clamp(y * height - h / 2, height - h), w, h }
}
```

For 1800 × 1200 at 3:4 the source rectangle is 900 × 1200. Centering starts at x = 450. Moving focus to the far right starts at x = 900. Correct orientation before measuring. Keep the source asset intact. Confirm the same source rectangle after switching frames twice.

### Layer in detail

Use an inactive thumbnail strip if visitors need to change images. Keep the original and cropped preview unfiltered. Apply paper grain only to the surrounding background. When the selected photo fails to load, name it and offer another choice. Disable confirmation until the currently selected photo decodes. Throttle visual updates during drag and commit a single history entry at the end.

**Acceptance trial.** Select the last image while the first is loading. Change the frame, drag to the right and use Back. Verify the right image and focal point return. With motion disabled, the active thumbnail and crop boundaries should remain clear.

## 2. Batch rename with an approval checkpoint

**Brief.** An assistant proposes renaming photographs. Users need to know which names will change, which files failed and whether clicking again is safe.

**Study sequence.** [Agent state](guides/orbui.md) → [motion](guides/transitions.md) → [controls](guides/hover.md). Try the [rename simulation](examples/orbui.html) and [reversible panel](examples/transitions.html).

### Define a reproducible run

| File ID | Existing name | Proposed name | Status before approval |
| --- | --- | --- | --- |
| f1 | IMG_0312.jpg | Summit.jpg | Ready |
| f2 | IMG_0313.jpg | Ridge.jpg | Ready |
| f3 | IMG_0314.jpg | Summit.jpg | Conflict with f1 |

Mark both sides of the duplicate. Permit only the independent row while the collision exists, or require resolution of the whole batch if the backend is atomic. Match the destination filesystem's naming rules. Show the containing folder once above the table and the full path on demand. On narrow screens stack old and new names. Keep extensions visible and expose the complete names to keyboard users.

### Simulate the event stream

1. Scan run A starts. The status region says “Reading 3 files”. A single stop action appears.
2. Cancel A and start B. Deliver the final event for A after B begins. The current progress and rows must remain unchanged.
3. B produces the proposal above. Fix f3 to Ridge-west.jpg. Bind the approval to the new revision. Reject any stale approval against the old revision.
4. Approve the three changes. Disable resubmission while the response is pending. Show “Applying 3 changes”. Keep the diff accessible.
5. Simulate a dropped response after the first two changes. Show “Checking which changes were saved”. Fetch the current result with the same operation ID. Do not infer failure from the missing response.
6. The result confirms two successes and one permission failure. Display “2 renamed · 1 needs attention”. Keep the failed row expanded. Retry only after the permission issue is resolved and the revised target is checked.

### Choose what moves

Reserve a status line before work starts. Swap status text in place. Expand the conflict detail within its row. Leave the main approval control at a stable position outside the scrolling list. A pointer preview may highlight a row, but the selected set must survive pointer exit. Collapse completed history only when it does not contain focus. On reduced motion jump to the final geometry.

**Acceptance trial.** Complete the sequence with a keyboard. Read only the status announcements and button names. They should identify the scope of the write, the unresolved problem and the available recovery. Treat closing a panel, stopping observation and cancelling a remote job as three separate actions.

## 3. Turn a capacity chart into a booking tool

**Brief.** A manager needs a continuous four-hour slot. The dashboard currently shows total availability per room. The totals alone can mislead.

**Study sequence.** [Chart choice](guides/evilcharts.md) → [queue and filters](guides/boardui.md) → [time controls](guides/bencho.md). Compare [rankings](examples/evilcharts.html), [queue](examples/boardui.html) and [time input](examples/bencho.html).

### Work from intervals

| Room | Free windows | Total | Longest | Fits four hours |
| --- | --- | --- | --- | --- |
| North | 09–12, 14–17 | 6 h | 3 h | No |
| East | 10–14 | 4 h | 4 h | Yes |
| West | None confirmed free | 0 h | 0 h | No |
| South | Schedule unavailable | Unknown | Unknown | Unknown |

A total-hours chart ranks North first. Change the primary measure to longest available slot for this workflow. Put a four-hour marker on a shared scale. Label the qualifying row “East · 10:00–14:00”. Keep total hours available in the table. An unknown room must never become a selectable slot.

```js
function windows(intervals, minutes) {
  if (intervals == null) return null
  if (!Number.isFinite(minutes) || minutes <= 0) throw new RangeError("Duration")
  const merged = []
  for (const [a, b] of [...intervals].sort(([a], [b]) => a - b)) {
    if (!Number.isFinite(a) || !Number.isFinite(b) || a >= b)
      throw new RangeError("Invalid interval")
    const last = merged.at(-1)
    if (last && a <= last[1]) last[1] = Math.max(last[1], b)
    else merged.push([a, b])
  }
  return merged.filter(([a, b]) => b - a >= minutes)
}
```

Use half-open intervals in absolute minutes. Normalize to one room, operating day and timezone before merging. Subtract setup, maintenance and cleanup buffers first. Adjacent intervals may merge only when no handoff is required. Format the output in the booking timezone.

### Connect the views

Use a duration control with a visible unit and a precise numeric input. Dragging previews qualifying rows locally. Commit the query on release. Keep the selected room visible if it stops qualifying and explain why its booking action is unavailable. On selection, show the free window, occupied periods and latest refresh. Revalidate availability on the server before confirmation.

**Acceptance trial.** At three hours North and East qualify. At four only East qualifies. At five show no confirmed matches and one unknown. Change the day while a refresh is in flight. Ignore stale responses. Simulate another person taking East's slot during confirmation. Keep the chosen date and duration, announce the conflict and show refreshed options.
