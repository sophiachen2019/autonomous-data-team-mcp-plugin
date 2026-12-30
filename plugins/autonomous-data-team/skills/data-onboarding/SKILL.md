---
name: data-onboarding
description: Upload aggregated CSV data into your ADT sandbox (preview first, then import after explicit confirmation) or delete uploaded sandbox data. Use when the user wants to try ADT on their own metrics, asks for the CSV format, or wants to remove their uploaded data. Use this skill, not a specialist plugin's (forecasting, experimentation, causal), for a sandbox: it is an ADT loop project.
---

# Data onboarding (aggregated CSV upload)

## Stay inside ADT

A sandbox is an ADT loop project. Reach Forecasting, Experimentation and Causal only through ADT: `workflow_run` with
the workflow that wraps them, and `run_get` to read what they returned. If a specialist's own MCP tools are also
connected (servers named `forecasting`, `experimentation`, `causal`), do not call them for the sandbox, not even to
read: ADT pins the data, has Data Quality judge trust and records provenance, and a direct call does none of that.


The ADT public sandbox accepts **aggregated data only** (maximum **5 MB** per file and **10 MB** of daily metrics per sandbox, retained for 30 days after last use unless deleted earlier). Anything that looks user-level or personally identifiable (`user_id`, `email`, `customer_id`, `device_id`, `ip_address`, `unit_id`, etc.) is refused automatically.

## What an upload does

Daily metrics become the sandbox's data, read the way a partner's weekly deliveries are:

- **The north star** is the metric the loop plans and reports on: `north_star`, else the file's first metric. The
  others are its drivers in the weekly report.
- **Complete weeks only** (Monday to Sunday): at least 12. The replay opens after half of them (at least 8, at most
  52) as history, with the plan; each `sandbox_advance_week` then delivers one more week and runs that week's loop.
- **A week sums its days**, unless a metric's rows say `aggregation=last` (a balance such as weekly active users,
  read on the week's last day).
- **The demo company leaves the sandbox**: its runs, decisions and clock are cleared. Deleting the sandbox brings
  it back on the next sign-in.
- Experiment summaries and releases are checked and stored, but the loop does not read them yet: say so.

## Supported CSV formats

### 1. Daily metrics (`table_kind="daily_metrics"`, default)
Required columns:
- `metric_id`: a plain name (letters, digits, `_ . -`, starting with a letter; e.g. `signups`, `weekly_active_users`)
- `date`: ISO date `YYYY-MM-DD`
- `value`: numeric value

Optional: `aggregation`, `sum` (default) or `last`, the same on every row of a metric. One row per metric and day:
segment columns are not read yet, so total them before uploading.

Example:
```csv
metric_id,date,value,aggregation
signups,2026-01-05,41,sum
weekly_active_users,2026-01-05,1240,last
```

### 2. Per-arm experiment summaries (`table_kind="experiment_summaries"`)
Required columns: `experiment_id`, `arm`, `date` (`YYYY-MM-DD`), `metric_id`, `units` (integer >= 1), `sum`, `sum_sq` (must satisfy `sum_sq * units >= sum^2`). Stored, not read by the loop yet.

### 3. Releases / launches (`table_kind="releases"`)
Required columns: `source_app`, `release_version`, `first_received_at`. Stored, not read by the loop yet.

## Two-step upload flow (preview → confirm)
1. Call `sandbox_upload_preview(csv_text=..., table_kind=..., north_star=...)`. It writes nothing.
2. Show the person the preview: rows, metrics, date range, `data_label: visitor_uploaded_data`, and `after_import`
   (north star, weeks of history, weeks to step through, how each metric's week is read). Say that importing
   replaces the demo company.
3. Ask the person to confirm importing these aggregated rows.
4. Only after they reply yes in their own words, call `sandbox_upload_confirm` with the same `csv_text` and
   `north_star`, the returned `preview_token`, and `person_confirmation` quoting their reply (five words or more).
   Never write it for them.
5. Never invent or guess data. If the preview is refused, explain the exact column or validation reason so they can fix the CSV.
6. Then `sandbox_advance_week` opens the replay on their data: the plan falls due on the first week.

## Deleting uploaded data
When the person asks to delete their data or reset their sandbox, call `sandbox_delete()` without confirmation first: it shows what would be deleted and returns a `confirmation_token`, deleting nothing. Show that to the person. Only if they answer yes in their own words, call `sandbox_delete(confirmation={"token": ..., "person_said": "<their reply, quoted>"})`. Never write the reply for them.
