---
name: investigate
description: Check, read, or investigate an ADT loop project's weekly metric movement in its latest report (or any report week the user names), using the ADT MCP tools. Covers initial report checks (whether a move is unusual or normal, observed values for a named week, data quality/trust checks, change-log checks, and prior decision/memory lookups), diagnosis-only requests, and full investigations that write a deep dive, file it in the Library, and propose a decision with actions and owners for a person to approve. Use when the user asks about a weekly report, checks whether a movement is unusual, asks for a specific report week's numbers, asks about data quality or change logs, asks what prior decisions are approved, asks why a metric dropped or rose, pastes an "Investigate in Claude Code" prompt from the workspace, or asks for a root-cause analysis of a report. Use this skill, not a specialist plugin's (forecasting, experimentation, causal), whenever the question is about a metric, launch or test in an ADT loop project.
---

# Investigate a report's move

You are investigating one move in one metric for one ADT project. Your output is a **draft**: a deep dive, filed in
the Library, and a proposed decision with actions. A person decides. Never approve a gate, never mark an action done,
never tell the user something is decided.

## Stay inside ADT

On an ADT loop project, reach Forecasting, Experimentation and Causal only through ADT: `workflow_run`
with the workflow that wraps them (`forecast`, `experiment_live`, `prove`, `geo_design`, `geo_readout`) and `run_get`
to read what they returned. If a specialist's own MCP tools are also connected (servers named `forecasting`,
`experimentation`, `causal`), do not call them for this project, not even to read. ADT pins the data
snapshot, has Data Quality judge trust and records provenance in the loop record; a direct call does none of that, so
its numbers cannot be cited here. If what the user needs has no ADT workflow, say so and ask before leaving the loop;
label anything that comes from outside it as outside the loop.

## Rates as percentages

Show a rate (conversion, activation, retention) as a percentage and its change in percentage points, unless the user
asks for raw values. Counts and amounts stay as they are.

## 0. Get the context

Call `investigation_context(project_id)`. If the user did not name a project, ask, or use the one in the pasted
prompt. The bundle gives the report run, its window and numbers, its `classification` (is the move outside the
metric's usual range?), Data Quality's issues, the project's breakdowns, its `owners`, the method and the rules.
If the user names a different week, call `investigation_context(project_id, report_week="YYYY-MM-DD")` with the starting date of that report window. Use that report's window and snapshot, never substitute the latest report.

If `available` is false, state the returned reason and stop. Do not infer a metric movement from an absent report.

If the user names a run, report or document and its lookup finds nothing, say it is not available in this project, and
stop. Do not guess whether it exists elsewhere, describe what it might hold, or substitute another run or report.

**Scope to what the user asked.** For an initial check, data-quality status, observed values for a named week, or prior-decision lookup, answer directly from the relevant read-only ADT tool (`investigation_context`, `change_log`, `run_get`, or `memory_retrieve_context`) and stop without running deeper workflows or drafting a decision. For a diagnosis-only request, run steps 1 to 7 and skip steps 8 and 9 (no filing, no decision).

Then call `drilldown(project_id, period_start=<the report's first day>, trend_periods=52)` for the segment tables (against the period
before, a year earlier and the target where the plan tracked the segment) and the drivers' trends. Start the
decomposition from those rows rather than building tables of your own (the **drill-down** skill).

If `classification.status` is `within_range`, say that first: the move is inside what the metric usually does.
Investigate only if the user still wants to, and say how that frames the result.

## 1 to 7. Follow the method, in order

The bundle's `method` lists the steps and the tools. Keep notes of every tool result you rely on (run IDs, analysis
IDs, snapshot IDs). Rules for each step:

1. **trust**: read the report run's trust verdict (`run_get(run_id, full=true)` with the report's run ID; the default is a summary) and the change log's `data`
   entries. If a collection gap, late data, duplicate delivery or definition change can explain the move, that is the
   finding. Name the gap, say the size of the real move is unknown until the data is whole, propose fixing or
   waiting for the data, and stop. Do not estimate how much of the move the gap explains (no scaling by days or share
   missing), and do not judge what would be left over: numbers known to be incomplete cannot support that arithmetic.
2. **memory**: `memory_retrieve_context` for the metric and the window. Earlier decisions and learnings are context,
   never proof.
3. **where**: `workflow_run` with `segments_live`, the report window against the week before, for each breakdown in
   the bundle. Pass the report window's exact start and end dates, and the 7 days immediately before them, from the
   bundle; if the segment run's total or prior does not match the report's, fix the windows and re-run before citing
   any segment. Report each segment's change with its sample size. The segment that carries most of the change is
   where to look; a segment that moved as much as the rest is not.
4. **step**: `workflow_run` with `funnel_live` over the same windows, if the project has a funnel. If the step reads
   rest on a few dozen journeys or fewer, say the funnel is consistent with (or against) the cause but too thin to
   rest on.
5. **changes**: `change_log` for the window and the week before it. Every release, launch, campaign or data issue in
   it is a **candidate**.
6. **alternatives**: for each candidate, ask whether it reached the segment that moved, at the time it moved. Rule
   out what does not fit, with the reason. Keep, and name, what the evidence cannot separate (two changes on one day
   to one segment).
7. **size**: say how much of the move each remaining cause explains, as a range, with the arithmetic. The evidence
   grade is `observational` unless there is a comparison group the change did not reach (then
   `quasi_experimental`) or a randomized test. Never write that something is proven.

## 8. Write the deep dive

Use [deep_dive_template.md](deep_dive_template.md). Keep every section. Every number cites where it came from. Use full ISO dates for the report and changes, and cite real current run or artifact IDs that you actually read. For a sized effect, label the signed range and the arithmetic supporting it.
Show what happened with charts: paste the chart specs `drilldown` returned (`charts`: the metric's trend over the
last year, its months year over year (Jan–Dec, a line per year, to tell a season from a break), and a bar chart per
breakdown) into fenced `chart` blocks where the template places them, and mark each dated change from
`change_log` on the trend (`"marks": [{"x": "<period label>", "label": "<change>"}]`). A chart holds data only, never
numbers of your own; the Library draws it and lists its numbers beneath. If the
project's data is synthetic, say so in the first line. Save it as Markdown or HTML, then file it:

`library_register(project_id, title, files=[path], idempotency_key=..., summary=..., related_metrics=[metric],
evidence_refs=[{"run_id": <report run>}, ...])`.

## 9. Propose the decision and the actions

Start the Decide workflow with the decision in its context:

```
workflow_run(workflow_id="decide", metric_id=<metric>, question=<one line>, context={
  "project_id": <project>, "report_run_id": <report run>,
  "decision": {"choice": ..., "options": [...], "rationale": ..., "owner": <the person deciding>,
               "cited_artifacts": [{"artifact_id": <deep dive>, "version_id": ...}, {"run_id": <report run>}],
               "report_run_id": <report run>,
               "actions": [{"title": ..., "owner_team": <a team from owners>, "owner": <its lead>,
                            "due": "YYYY-MM-DD", "acceptance": {"check": <what shows it worked>,
                            "metric": <a daily metric or null>, "segment": {...} or null, "at_least": <n>,
                            "days": 5, "weekdays_only": true}}],
               "incident_window": {"start": "YYYY-MM-DD", "end": "YYYY-MM-DD", "reason": ...}}})
```

Give an `incident_window` when the finding is an incident (a breakage, an outage), not a change in demand: from the
day it started to the day the fix is expected to hold. Once approved, those dates leave the metric's usual range and
Prove holds any claim that measures them. Prefer a daily metric for an acceptance check, so a fix shows within days.

Owners come from the bundle's `owners`: match the change or area to what a team `owns`. If nobody owns it, leave the
action's owner empty and say so. Actions are requests to teams; the person who approves the decision assigns them.

## 10. Tell the user

In a few lines: the finding, its grade, what was ruled out, the deep dive's Library link or ID, and that a decision
with N actions is waiting for them. They can approve it in the workspace's Approvals, or here: preview it with
`gate_decide`, show them the preview, and confirm only with their own reply quoted. Nothing is decided until they do.
