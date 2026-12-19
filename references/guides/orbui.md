# OrbUI • Model work people can inspect

[Run a simulated edit](../examples/orbui.html) · [Wait states](https://orbui.dev/guides/show-ai-agent-thinking) · [Approval](https://orbui.dev/guides/human-in-the-loop-approval) · [Tool call](https://orbui.dev/components/tool-call)

OrbUI separates small signs of activity, named operations and decisions. Map the interface to events the app already receives. Time can change the level of detail. Only events can change the stated outcome.

## A. Write the event contract first

Imagine a photo editor that reads metadata, proposes a rename and applies the approved change. Store a run ID, a monotonic event cursor, phase, revision, draft and last confirmed result.

| Incoming signal | What stays visible | New information | Possible response |
| --- | --- | --- | --- |
| Accepted | Prompt and attachment | Queued | Cancel when supported |
| Scan started | Same attachment | Reading image metadata | Stop |
| Proposal | Original filename | Old → new name, affected folder | Approve or decline |
| Approval sent | Exact proposal | Waiting for confirmation | Disable duplicate submit |
| Commit acknowledged | Filename history | Final name and location | Open file |
| Connection lost during commit | Last confirmed state | Outcome unknown | Check status by request ID |
| Read failed | Draft and attachment | Which input failed | Retry read |

Reject foreign run IDs before mutating the UI. Discard replayed sequence numbers on an ordered stream. When deltas are required and a number is missing, resynchronize from a snapshot. Never append the rest of a sentence to a different answer. For parallel tools keep a map keyed by call ID. Derive a total only if the full work set is known.

## B. Stream without stealing the scroll

Use a scrollable transcript and a separate small polite status region. Announce milestones such as “Draft ready”. Render untrusted text as text. Sanitize formatted output through the project's existing renderer. For bursts, coalesce updates into one paint.

```js
function streamInto(view, answer, showLatest) {
  let buffer = "", frame = 0
  function flush() {
    frame = 0
    const gap = view.scrollHeight - view.clientHeight - view.scrollTop
    answer.append(document.createTextNode(buffer))
    buffer = ""
    if (gap < 24) view.scrollTop = view.scrollHeight
    else showLatest()
  }
  return {
    append(chunk) {
      buffer += chunk
      if (!frame) frame = requestAnimationFrame(flush)
    },
    dispose() { cancelAnimationFrame(frame); buffer = ""; frame = 0 }
  }
}
```

Measure before adding text. Give images explicit dimensions. “Jump to latest” should resume following without moving focus to the composer. On cancel decide whether to retain incomplete output and label it clearly. Dispose when changing threads.

## C. Review before a write

Bind the decision to the exact proposal revision. Show target, change, scope and consequence in plain language. Use “Rename 4 files” and “Keep current names”. If the proposal changes while visible, invalidate the previous approval. Apply authorization on the server and use an idempotency key for the write. Stopping a local stream does not prove that a remote job stopped. Reconcile a lost acknowledgement before retrying.

## D. Voice and citations

Start a recording timer on the recorder's start event. While permission is pending, keep a text path available. Release late media tracks if the user already left. On denial retain typed input. Tie a waveform to measured amplitude and show a static recording label in reduced motion.

For references, assign a stable source ID when first cited. Deduplicate by canonical document and location. Keep citation numbers stable through reranking. Make the link name meaningful outside the sentence. If a source is unavailable, retain the claim's place and show the missing evidence.

**Replay** cancel → restart → old completion, double approval, disconnect after write, one failed tool among three, scroll up while tokens arrive and revisit a completed thread. Verify no duplicate write, false success or surprise focus jump.
