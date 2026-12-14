---
name: start-here
description: First-time orientation and routing for the Autonomous Data Team (ADT) public sandbox. Use when someone asks what ADT can do, which workspace they are connected to, how to try the demo company, how to upload their own data, how to send feedback, or how to delete their sandbox.
---

# Start here: Autonomous Data Team (ADT) sandbox

1. **Check the connection first.** Call `whoami` to see the signed-in email, your isolated sandbox project ID (`sandbox_<id>`), whether you are on `simulated_demo_data` or `visitor_uploaded_data`, your current replay clock, and daily run usage.
2. **Label simulated data clearly.** Whenever `data_label` is `simulated_demo_data`, state explicitly in every reply that the numbers come from the **simulated demo company** (not real production data). When `data_label` is `visitor_uploaded_data`, label results as coming from **your uploaded aggregated data**.
3. **Route the request to the right skill:**
   - **Weekly status / what needs a decision:** `weekly-loop` (call `loop_brief` and `gate_list` for your `sandbox_project`).
   - **Step forward one week on the demo company:** call `sandbox_advance_week`, then run `weekly-loop`.
   - **Why did a metric move?** `investigate`.
   - **Are we on track for a target / forecasting?** `on-track`.
   - **Does a change work / A/B testing?** `does-it-work`.
   - **Did a launch or campaign cause the movement?** `did-it-cause`.
   - **Turn a goal into weekly targets:** `target-path`.
   - **Quarterly or monthly review:** `review`.
   - **Upload your own aggregated CSV:** `data-onboarding` (`sandbox_upload_preview` → confirm → `sandbox_upload_confirm`).
   - **Send feedback or report a bug:** call `send_feedback` with the person's message and category (`general`, `bug`, `friction`, `feature`, `data_quality`).
   - **Delete your sandbox and uploaded data:** ask the person to confirm in their own words (containing "delete"), then call `sandbox_delete`.
4. **Human approval rule:** Claude drafts and explains; the person decides. Never call `gate_decide`, `action_decide`, `experiment_step`, `sandbox_upload_confirm`, or `sandbox_delete` without first showing a preview and receiving the person's explicit quoted confirmation.
