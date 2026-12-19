# Awesmos • Show the product at work

[Try a print configurator](../examples/awesmos.html) · [Process Timeline](https://awesmos.com/blocks/process-timeline/) · [Feature Bento](https://awesmos.com/blocks/feature-bento/) · [FAQ Media](https://awesmos.com/blocks/faq-media/)

The timeline relates one selected step to a changing picture. The bento distributes several tasks across small demonstrations. The FAQ pairs a question with media. Decide whether visitors are learning an order, comparing capabilities or resolving a doubt. The same six feature claims can require three different layouts.

## A. Turn a claim into a control

“Beautiful custom prints” leaves the customer guessing about cropping. Lead with “See what fits in the frame.” Let visitors choose square, landscape or portrait while a preview shows exactly which edges disappear. Keep a single image source. Set the preview box to the selected aspect ratio and crop with object-fit. Put the focal point in source coordinates. A centered crop of a 1800 × 1200 image to a square retains x = 300…1500. A face at x = 1700 disappears. Offer repositioning if the real service supports it.

Reserve the largest preview stage across choices. A changing silhouette is useful feedback. Pushing the next button below the pointer is a defect. In a wide container allocate roughly three fifths to the stage. At the width where a three-word option wraps awkwardly, move the stage below the title. Keep controls in DOM order. Use a fieldset for mutually exclusive options and summarize the chosen dimensions next to the next action.

## B. Explain a sequence

For a transcript editor show Import, Correct, Export. Use the same 12-second clip in every step. Preserve its filename, waveform and selected sentence. Change the artifact at each step from source audio to editable words to timed captions. For a walkthrough visitors can explore freely, use links to visible sections or a radio group with one preview. Reserve a progress bar for actual progress. If there is no JavaScript, an ordered list with screenshots should still explain the process.

On step change keep the old frame until the new one decodes. An old download must never overwrite a more recent choice.

```js
let request = 0
async function swapPreview(stage, url, description) {
  const id = ++request
  const image = new Image()
  image.alt = description
  image.src = url
  try {
    await image.decode()
    if (id === request) stage.replaceChildren(image)
  } catch {
    if (id === request) stage.textContent = description
  }
}
```

Scope the counter to one stage. Load the first meaningful image directly in HTML. Do not fetch six videos before visitors see the first frame.

## C. Break up a feature wall

For a publishing tool, put one full-size annotated proof in the wide cell. Beside it put a reviewer count and a sample comment anchored to the same paragraph. Below, show the resulting change. Remove cells that restate a heading. If each cell has its own button, decide whether these are really navigation destinations. On a phone the proof, comment and revision must read in that order.

## D. Address a doubt close to the action

Beside “Order a proof”, answer “Will this trim the border?” with a trim diagram and a sentence that also works without the diagram. Use native details and summary. Keep shipping dates visible outside the disclosure when they affect every order. If opening another answer replaces the illustration, label the currently displayed example. Never switch it on hover while someone reads.

**Review** with images blocked, text doubled and the first example selected. Can someone describe the product, the consequence of their choice and the next action? If the result depends on a particular scroll position, flatten the sequence. See [Originkit](originkit.md) for gallery geometry.
