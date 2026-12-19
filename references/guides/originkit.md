# Originkit • Choreograph a set

[Try a print carousel](../examples/originkit.html) · [Coverflow Gallery](https://www.originkit.dev/components/coverflowgallery) · [Flip Gallery](https://www.originkit.dev/components/flip-gallery) · [3D Stagger Flip](https://www.originkit.dev/components/3d-stagger-flip)

The gallery controls expose dimensions, tilt, gap and inactive opacity. Flip controls separate image fit from rotation. Text effects introduce order, direction and trigger. Decide what people must compare before tuning any of them.

## A. Size a coverflow

Use this when one work is primary and the neighbors help someone choose. If the task is comparing five thumbnails equally, use a grid. Start with a 320 px wide print in a 760 px viewport. Set the side center displacement to 230 px. At 0.8 scale each side print is 256 px wide. Its outside edge reaches 358 px from center, leaving 22 px inside the viewport before perspective. Inspect actual projected corners. Reserve height for shadows.

For a finite set compute distance from the selected index. For a circular set choose the shortest signed path.

```js
function offset(i, selected, count) {
  if (count < 2) return 0
  const forward = ((i - selected) % count + count) % count
  return forward > count / 2 ? forward - count : forward
}
```

With four items the opposite item is equally far in both directions. Hide distant items before wrapping. For two items, avoid duplicating one neighbor into two focusable controls. For one, remove navigation. Keep the selected ID through sort and filter. If it disappears, select the nearest surviving work and announce the change.

## B. Keep the gesture optional

Give previous and next controls persistent positions. Update the caption immediately and keep it outside transformed artwork. Use pointer capture for horizontal drags after deciding the dominant axis. Allow vertical page scrolling. A short slow drag should settle back. On pointercancel clear displacement. Guard against a click firing on the image after a swipe. Support arrow keys when focus is inside the gallery and avoid intercepting text input. In reduced motion, select directly and show a border.

Decode the active asset first, then one neighbor in each direction. Preserve the box and caption on decode failure. Avoid automatic cycling in task interfaces. If required for a showcase, provide a stop control, pause on focus and avoid resuming after manual navigation without consent.

## C. Pair two faces

For a print postcard, the front shows the image and the back lists dimensions and paper. Keep the flip button outside the rotating card. Preserve both faces in the same grid area. Apply backface visibility to both layers and a half turn to the reverse. Mark the inactive side inert and hidden from assistive technology. Move focus before hiding a focused link. Offer a plain disclosure for reduced motion. Long descriptions need room to grow. Never clip the reverse side to a fixed front height.

## D. Stagger a headline

For a three-word exhibition title, reveal from the reading edge with 45 ms between words and a 220 ms duration. The last word finishes at 310 ms. For 18 words cap the delay at four increments. Avoid splitting complex scripts into code units. Prefer word boundaries or Intl.Segmenter. Keep a complete accessible phrase and hide duplicate decorative fragments. If rotation changes line breaks, animate a nested span within its final layout.

**Check** rapid navigation, a missing middle image, pointer cancellation, 200% zoom, a direction change and focus leaving the carousel. Confirm the last selected image, accessible name and caption still agree.
