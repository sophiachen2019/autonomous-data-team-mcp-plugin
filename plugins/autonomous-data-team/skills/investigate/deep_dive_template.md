# <Metric> <moved down/up> in the week of <date>: <one-line finding>

<If synthetic: "Synthetic data: the demo company is a simulation."> Project <project_id> · report run <run_id> ·
snapshot <snapshot_id> · written <date> by <agent> for <person>. A draft for a decision; nothing here is decided.

## Finding

Two or three sentences: what moved, where, when, and the most likely cause, with its evidence grade.

```chart
<The metric's trend from drilldown(...)["charts"][0], with "marks" for each dated change from change_log:
[{"x": "<period label>", "label": "<change>"}]>
```

```chart
<The metric's months year over year (Jan–Dec, a line per year) from drilldown(...)["charts"]: is this a season?>
```

## Is the number real?

The trust verdict and any data issues in the window, and why they do or do not explain the move.

## Where it moved

| Segment | Week before | Report week | Change | Sample |
|---|---|---|---|---|

Which segment carries the change, and which moved no more than usual. Cite the segments run.

```chart
<The breakdown that carries the move: its bars spec from drilldown(...)["charts"]>
```

## At which step

The funnel step that changed, if any, with its sample size, or why the funnel cannot say.

## What changed

| Date | Change | Kind | Reached | Fits where and when it moved? |
|---|---|---|---|---|

## Ruled out

Each candidate that does not fit, and why. Name what the evidence cannot separate.

## Size and confidence

How much of the move each remaining cause explains, as a range, with the arithmetic. Evidence grade
(observational, quasi-experimental, randomized) and why.

## Actions proposed

| Action | Owner (team, lead) | Due | Acceptance check |
|---|---|---|---|

## What would change our mind

The observation that would make this finding wrong, and how we would see it.

## Sources

Every run, analysis, snapshot and artifact cited above, by ID.
