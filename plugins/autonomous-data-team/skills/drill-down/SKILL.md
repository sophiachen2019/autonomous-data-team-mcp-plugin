---
name: drill-down
description: Drill into an ADT loop project's metric with the ADT MCP tools: a segment table (this period, against the period before, the same weeks a year earlier and the target, as absolute and %) for each breakdown, the trend over the periods before, and each driver's trend. Use when someone asks which segment or channel moved, how a metric splits, how a driver has trended, or wants the numbers behind a review. Use this skill, not a specialist plugin's (forecasting, experimentation, causal), whenever the question is about a metric in an ADT loop project.
---

# Drill down into a metric

One read gives every drill-down view a review uses: `drilldown(project_id, metric?, breakdowns?, cadence?,
period_start?, trend_periods?, grain?)`. It is read-only and states a claim for every number it returns.

## 1. Read it

Call `drilldown(project_id)` for the north star over the project's last complete review period at its own cadence
(weekly, biweekly or monthly). Narrow it when asked:

- `metric`: a driver or any metric the project's source defines.
- `breakdowns`: the dimensions to split by (default: the project's breakdowns).
- `cadence` and `period_start`: another period length, or any day inside the period wanted.
- `grain`: how the metric is measured. A metric on the project's scorecard drills at its own grain by default: a
  monthly metric by whole calendar months (its latest closed month, M/M and Y/Y, never a partial month), a 30-day
  metric by the 30 days to the period's end. A scorecard metric also returns its target from the approved path and,
  on request, its growth waterfall.

## 2. Say what it shows

- **The total first:** this period against the target, the period before and the same weeks a year earlier. A level
  metric (weekly active users) is the average of the period's weeks; a count is their sum. The result says which
  (`additive`).
- **Then each table:** name the two or three segments whose change was largest, with the absolute change and the %.
  Rows come ordered that way.
- **"vs target" only where the plan set one.** A segment shows a target only when the plan tracked its breakdown
  (`track_by`, approved with the forecast spec). An untracked segment has none. Say so, and never invent one by
  splitting the total yourself.
- **Then the trends:** the north star and each driver period by period, oldest first.

## 3. Keep it measured

These are totals, differences and averages over whole weeks. A segment's or a driver's move is not a share of the
north star's move and is never a cause. "Did that launch cause it?" is the **did-it-cause** skill. "Why did it move?"
is the **investigate** skill, which starts from this read.

## Rates as percentages

Show a rate (conversion, activation, retention) as a percentage and its change in percentage points, unless the user
asks for raw values. Counts and amounts stay as they are.

## Stay inside ADT

On an ADT loop project, reach Forecasting, Experimentation and Causal only through ADT: `workflow_run`
with the workflow that wraps them and `run_get` to read what they returned. If a specialist's own MCP tools are also
connected (servers named `forecasting`, `experimentation`, `causal`), do not call them for this project, not even to
read. ADT pins the data snapshot and records provenance; numbers from outside cannot be cited in its reports.
