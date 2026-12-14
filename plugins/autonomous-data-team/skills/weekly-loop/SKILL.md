---
name: weekly-loop
description: Run and follow an ADT loop project's weekly loop with the ADT MCP tools: read the latest weekly report, what is waiting for a person's approval, open actions and what to look at next. Use when someone asks how the week went, what the loop says, what needs a decision this week, or where a project stands against its target. Use this skill, not a specialist plugin's (forecasting, experimentation, causal), whenever the question is about a metric, launch or test in an ADT loop project.
---

# The weekly loop

The loop is: review the week → investigate a move → propose a decision → a person approves → the decision carries into
next week's review. You read and draft; a person decides, in the workspace's Approvals or here through
`gate_decide` (preview it, show the person, and confirm only with their own quoted yes). Never approve on your own.

## Stay inside ADT

On an ADT loop project, reach Forecasting, Experimentation and Causal only through ADT: `workflow_run`
with the workflow that wraps them (`forecast`, `experiment_live`, `prove`, `geo_design`, `geo_readout`) and `run_get`
to read what they returned. If a specialist's own MCP tools are also connected (servers named `forecasting`,
`experimentation`, `causal`), do not call them for this project, not even to read. ADT pins the data
snapshot, has Data Quality judge trust and records provenance in the loop record; a direct call does none of that, so
its numbers cannot be cited here. If what the user needs has no ADT workflow, say so and ask before leaving the loop;
label anything that comes from outside it as outside the loop.

## 1. Read the week

Call `loop_brief(project_id)`. If the user did not name a project, ask. Give the headline and its three bullets,
the week against its target, and the launches read before and after their dates. The brief is descriptive: never
turn its differences into an effect or a forecast.

## 2. What waits on a person

Call `gate_list()` for pending gates of this project and `action_list(project_id)` for open actions. List each with
who decides and what it needs. Do not decide any of them.

## 3. Route the next question

- The week moved outside its usual range, or someone asks why: the **investigate** skill.
- "Are we on track for the target?": the **on-track** skill.
- "Does this change work?" (an A/B test): the **does-it-work** skill.
- "Did that launch or campaign cause it?": the **did-it-cause** skill.
- A quarter or month to review: the **review** skill. The weekly targets themselves: the **target-path** skill.

If a specialist is not ready on this project, ADT says why. Report that reason; do not work around it.
