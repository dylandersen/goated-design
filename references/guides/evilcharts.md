# EvilCharts • Encode the decision

[Compare rooms](../examples/evilcharts.html) · [Series configuration](https://evilcharts.com/docs/chart-config.md) · [Tooltips](https://evilcharts.com/docs/recharts/ui/tooltip.md) · [Heatmap](https://evilcharts.com/docs/recharts/heatmap-chart/static.md)

EvilCharts separates series metadata from data points. Keep the series key stable across color modes, legends and tooltips. Check the installed chart provider before adapting a recipe. The local study uses native HTML so the comparison can be examined without a chart package.

## A. Start with a sentence the chart should answer

| Question | Encoding | Keep visible |
| --- | --- | --- |
| Which studio has the most time? | Ranked horizontal bars | Room and free hours |
| Where is utilization highest? | Proportions against a shared 100% | Both numerator and denominator |
| Are bookings accelerating? | Weekly line with equal time intervals | Incomplete final period |
| Which days repeatedly sell out? | Calendar heatmap | Week start, timezone, legend |
| Did we beat plan? | Actual bars with target marks | Signed difference |
| How did requests split? | Flow diagram if totals reconcile | Incoming, outgoing and unassigned counts |

When only the latest value and change matter, print them. A chart earns its space when someone can see an additional pattern.

## B. Build a data contract

North has 6 free hours out of 12. East has 4 out of 5. A six-hour shoot needs North, assuming contiguous slots. A room with the largest fraction free is East. A chart of totals cannot establish contiguity. Link to the actual schedule before booking.

```js
function availability({ free, open }) {
  if (free == null || open == null) return { state: "unknown" }
  if (![free, open].every(Number.isFinite) || free < 0 || open < free)
    return { state: "invalid" }
  if (open === 0) return { state: "closed" }
  return { state: "known", hours: free, share: free / open }
}
```

Compute aggregate availability as sum(free) / sum(open) over known rows. In this example that is 10/17, about 59%, while averaging percentages gives 65%. Disclose exclusions. Sort on unrounded values and round at display time. Use the same formatter in tooltip and table.

## C. Draw honest scales

Use a zero baseline for length. For a diverging bar with domain [−8,12] and width 300, zero sits at 120 px. A value of −4 extends left to 60 px. Calculate left as min(x(value),x(0)) and width as the absolute difference. Include zero even if all values are positive. Handle a zero-only dataset explicitly. For a line chart an annotated narrow domain can show small differences. Break the path at missing days and label estimates.

For a calendar, normalize timestamps into the reporting timezone before bucketing. Fill the date spine with unknowns. Set zero only for confirmed days without events. Use fixed thresholds across months. Distinguish missing and zero with a pattern or symbol and a text equivalent. Test leap day and a daylight-saving boundary.

## D. Connect interaction and accessibility

Maintain a registry for each key with label, unit, formatter and theme colors. A legend toggle should expose its pressed state. Indicate whether totals update. Build a shared tooltip from the selected date key, including unknown series. Support keyboard and tap inspection. Keep a table with exact values and a short takeaway adjacent. At narrow widths shorten tick labels before removing data. Use line styles or markers as a second cue.

**Fixtures** include a single point, duplicate dates, negative delta, all zeros, a long translated label, unknown values and a filtered subset. Test the same selection in both themes. See [BoardUI](boardui.md) for synchronizing the table.
