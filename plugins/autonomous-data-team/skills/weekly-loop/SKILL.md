---
name: weekly-loop
description: Run and follow an ADT loop project's weekly loop with the ADT MCP tools: read the latest weekly report, what is waiting for a person's approval, open actions and what to look at next. Use when someone asks how the week went, what the loop says, what needs a decision this week, or where a project stands against its target. Use this skill, not a specialist plugin's (forecasting, experimentation, causal), whenever the question is about a metric, launch or test in an ADT loop project.
---

# The weekly loop

The loop is: review the week → investigate a move → propose a decision → a person approves → the decision carries into
next week's review. You read and draft; a person decides, in the workspace's Approvals or here through
`gate_decide` (preview it, show the person, and confirm only with their own quoted yes). Never approve on your own.

## Rates as percentages

Show a rate (conversion, activation, retention) as a percentage and its change in percentage points, unless the user
asks for raw values. Counts and amounts stay as they are.

## Stay inside ADT

On an ADT loop project, reach Forecasting, Experimentation and Causal only through ADT: `workflow_run`
with the workflow that wraps them (`forecast`, `experiment_live`, `prove`, `geo_design`, `geo_readout`) and `run_get`
to read what they returned. If a specialist's own MCP tools are also connected (servers named `forecasting`,
`experimentation`, `causal`), do not call them for this project, not even to read. ADT pins the data
snapshot, has Data Quality judge trust and records provenance in the loop record; a direct call does none of that, so
its numbers cannot be cited here. If what the user needs has no ADT workflow, say so and ask before leaving the loop;
label anything that comes from outside it as outside the loop.

## 1. Read the week

Call `loop_brief(project_id)`. If the user did not name a project, ask. Give the headline and its bullets, the
period against its target (the project reviews weekly, biweekly or monthly), and the launches read before and after
their dates. For the segment tables and the drivers' trends behind it, call `drilldown(project_id)` (the
**drill-down** skill). The brief is descriptive: never
turn its differences into an effect or a forecast.

## 2. Draft the review's summary

ADT writes no prose itself: a review's executive summary is yours to draft. When the latest review has none
(`loop_brief` shows only its template headline, or the person asks), offer to draft it. If they agree:

1. Call `review_narrative_brief(project_id)` (or with `report_week` for an earlier review). If it says `drafted`, the
   summary exists and is never rewritten: show it instead.
2. Write one headline sentence and at most three short paragraphs of at most three sentences, from its `claims` only,
   following its `rules`: plain sentences a good analyst would write; numbers copied from the claims you cite; no
   cause (these are measurements); each sentence's `citations` are the claim IDs it uses.
3. Call `review_narrative_submit(project_id, run_id, headline, paragraphs, drafted_by, brief_digest)` with
   `drafted_by` naming your client ("Claude Code" or "Codex").
4. Show the person what was stored and every sentence in `rejected` with its reason. If the headline was rejected,
   nothing was stored: fix that sentence and submit again.

The summary is labelled with your client's name and "every number checked against the data". It changes no
decision, so it needs no approval.

## 3. What waits on a person

Call `gate_list()` for pending gates of this project and `action_list(project_id)` for open actions. List each with
who decides and what it needs. Do not decide any of them. In a public sandbox, `whoami` and `sandbox_advance_week`
return `web_view`: when something waits, add that link and say it can be decided there, in Approvals, or here.

## 4. Route the next question

- The week moved outside its usual range, or someone asks why: the **investigate** skill.
- "Are we on track for the target?": the **on-track** skill.
- "Does this change work?" (an A/B test): the **does-it-work** skill.
- "Did that launch or campaign cause it?": the **did-it-cause** skill.
- A quarter or month to review: the **review** skill. The weekly targets themselves: the **target-path** skill.

If a specialist is not ready on this project, ADT says why. Report that reason; do not work around it.
