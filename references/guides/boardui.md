# BoardUI • Connect the dashboard to the work

[Filter a booking queue](../examples/boardui.html) · [Data table](https://www.boardui.com/components/data-table) · [Data grid](https://www.boardui.com/components/data-grid) · [Foundations](https://www.boardui.com/components/color)

BoardUI groups foundations, components and full layouts. Start by tracing one decision across the whole screen. A visually consistent table can still fail if its count, filters and details refer to different datasets.

## A. Sketch a working day

A studio manager opens “Today” with 24 bookings, 3 unassigned and 1 conflict. The conflict may be one of the unassigned bookings. Never add the counts without checking overlap. Lead with “Resolve 1 conflict” and put time scope in the same header. Follow with the queue sorted by start time and a smaller capacity view. Reserve a side panel for one selected booking.

At a wide width, give the queue enough space for time, job, room, status and action. Test the longest localized values. When that minimum plus the sidebar no longer fits, move capacity below. On a phone use time and job on the first line and room and status on the second. Keep the action reachable without swiping. Avoid duplicate desktop and mobile controls mounted at once.

## B. Keep one query

```js
function changeQuery(previous, patch) {
  const next = { ...previous, ...patch }
  const reset = ["day", "room", "search", "sort"].some(k => previous[k] !== next[k])
  if (reset) next.page = 1
  if (previous.day !== next.day) next.selectedId = null
  return next
}
```

Parse URL parameters against allowed keys. Represent an absent filter consistently. Share the same normalized query between chart, count and rows. Exclude pagination when requesting aggregates. Tag requests with their query and ignore late results. Distinguish the room filter from the focused row. Back should restore the prior filter, sort, page and scroll position. If the original row vanished, focus the next surviving row or table heading.

## C. Choose table or grid

Use a native table for reading and sorting. Put a button inside sortable column headers and aria-sort on the active header. Use a row header for the booking identity. Keep numbers aligned to the end with tabular digits. Prefer a link on the name over a clickable row containing other buttons. An editable spreadsheet needs cell navigation, selection and edit modes. Use an existing tested grid for that contract.

A header checkbox normally addresses the visible page. Make “Select all 243 matching” explicit. Store selection by ID. For a server-wide selection bind exclusions to a query snapshot. When that query changes, clear or explicitly reconcile selection. After a partial bulk failure keep failed IDs selected and report successes separately.

## D. Name the empty state

| Situation | Preserve | Offer |
| --- | --- | --- |
| First load | Column geometry and headings | Reserved placeholders |
| Empty account | Explanation of a booking | Create booking |
| Filtered to zero | Active filters | Clear filters |
| Background refresh | Previous rows with timestamp | Refresh status |
| Refresh failed | Last good data for same scope | Retry |
| Access removed | No protected stale rows | Safe way back |
| Last row on last page removed | Query and sort | Previous valid page |

## E. Theme by role

Map page, raised surface, text, muted text, divider, selected and danger to existing semantic tokens. Check selected plus hover, selected plus focus and disabled plus selected together. Status needs words as well as color. Use logical padding and inline-end placement. Test RTL with a mixed-direction booking code isolated in bdi. See [EvilCharts](evilcharts.md) for comparison rules.
