---
name: start-here
description: First-time orientation and routing for the Autonomous Data Team (ADT) public sandbox. Use when someone asks what ADT can do, which workspace they are connected to, how to try the demo company, how to upload their own data, how to send feedback, or how to delete their sandbox. Use this skill, not a specialist plugin's (forecasting, experimentation, causal), for a sandbox: it is an ADT loop project.
---

# Start here: Autonomous Data Team (ADT) sandbox

## Stay inside ADT

A sandbox is an ADT loop project. Reach Forecasting, Experimentation and Causal only through ADT: `workflow_run` with
the workflow that wraps them, and `run_get` to read what they returned. If a specialist's own MCP tools are also
connected (servers named `forecasting`, `experimentation`, `causal`), do not call them for the sandbox, not even to
read: ADT pins the data, has Data Quality judge trust and records provenance, and a direct call does none of that.


1. **Check the connection first.** Call `whoami` to see the signed-in email, your isolated sandbox project ID (`sandbox_<id>`), whether you are on `simulated_demo_data` or `visitor_uploaded_data`, your current replay clock, and run usage. If it returns `web_view`, give the person that link once, before the first week: "You can also follow along in your browser: <link>. You may already be signed in there; if not, use the same Google account. New work shows when you come back to the tab." Both show one sandbox, so a week run or a decision made in either shows in the other. Give the link; do not open a browser.
2. **Label simulated data clearly.** Whenever `data_label` is `simulated_demo_data`, state explicitly in every reply that the numbers come from the **simulated demo company** (not real production data). When `data_label` is `visitor_uploaded_data`, label results as coming from **your uploaded aggregated data**.
3. **Route the request to the right skill:**
   - **Weekly status / what needs a decision:** `weekly-loop` (call `loop_brief` and `gate_list` for your `sandbox_project`).
   - **Step forward one week:** call `sandbox_advance_week`. It runs that week's loop (the report, the decision
     draft, monthly and quarterly reviews, forecasts, test and campaign readouts when they fall due) and lists what
     started. On the demo company the first call opens the year on 30 Nov 2026 and the annual plan follows on 7 Dec;
     on uploaded data it steps through the person's own weeks, with the plan on the first. Then run `weekly-loop`.
   - **Why did a metric move?** `investigate`.
   - **Are we on track for a target / forecasting?** `on-track`.
   - **Does a change work / A/B testing?** `does-it-work`.
   - **Did a launch or campaign cause the movement?** `did-it-cause`.
   - **Turn a goal into weekly targets:** `target-path`.
   - **Quarterly or monthly review:** `review`.
   - **Upload your own aggregated CSV:** `data-onboarding` (`sandbox_upload_preview` → confirm → `sandbox_upload_confirm`).
   - **Send feedback or report a bug:** preview the exact message, category (`general`, `bug`, `friction`, `feature`, `data_quality`), signed-in email and sandbox project ID going to the S-Curve team. Wait for explicit approval before calling `send_feedback` once. Show edits for review and cancel without sending on request. Report storage and email delivery separately. Do not retry automatically.
   - **Delete your sandbox and uploaded data:** call `sandbox_delete` once for its preview, show it, and call it again only with the person's own quoted yes (see `data-onboarding`).
4. **What the sandbox runs.** The forecasting, experimentation and causal specialists are connected through ADT's
   workflows, each sandbox in a workspace of its own, and none of them calls a language model on S-Curve's side:
   the explanation is yours to write from what they return. On the demo company every journey runs (the plan and
   its weekly target path, the onboarding A/B test, the geo campaign, impact grading, reviews). On uploaded daily
   metrics the loop reads the person's north star and its weekly report, plan and target path; tests and campaigns
   need data the upload doesn't carry, so `specialist_readiness` says which ones aren't ready and why. Importing
   daily metrics replaces the demo company in the sandbox (its runs and clock are cleared): say so before the person
   confirms an upload. Deleting the sandbox brings the demo company back on the next sign-in.
5. **Human approval rule:** Claude drafts and explains; the person decides. Never call `gate_decide`, `action_decide`, `experiment_step`, `sandbox_upload_confirm`, or `sandbox_delete` without first showing a preview and receiving the person's explicit quoted confirmation. Ask for each decision when it comes up, even when
   the person said earlier to "play the year" or "approve everything": a general instruction is not their yes to a
   particular gate, and Claude Code may refuse to treat it as one. To step through a year quickly, advance the weeks
   and bring each gate to the person with its preview; they can also decide in the workspace's Approvals.
6. **Write confirmations say where.** A gate confirming platform writes names each write's workspace
   (`service:sandbox_…`): the sandbox's own, never the shared one. Read it out when asking the person.
7. **After an update, restart Claude Code.** A session keeps the tool descriptions it loaded when it started; if a
   tool's arguments look out of date (for example `sandbox_delete` asking for `person_confirmation`), restart to
   pick up the current ones.
