---
name: data-onboarding
description: Upload aggregated CSV data into your ADT sandbox (preview first, then import after explicit confirmation) or delete uploaded sandbox data. Use when the user wants to try ADT on their own metrics, asks for the CSV format, or wants to remove their uploaded data.
---

# Data onboarding (aggregated CSV upload)

The ADT public sandbox accepts **aggregated data only** (maximum **5 MB** per file, stored on the file route, retained for 30 days after last use unless deleted earlier). Anything that looks user-level or personally identifiable (`user_id`, `email`, `customer_id`, `device_id`, `ip_address`, `unit_id`, etc.) is refused automatically.

## Supported CSV formats

### 1. Daily metrics (`table_kind="daily_metrics"`, default)
Required columns:
- `metric_id`: lowercase metric name (e.g. `weekly_active_users`, `mrr`)
- `date`: ISO date `YYYY-MM-DD`
- `value`: numeric value (or empty when `denominator` is 0)

Optional columns: `numerator`, `denominator`, plus aggregate segment columns (e.g. `plan`, `channel`, `region`).

Example:
```csv
metric_id,date,value,plan
weekly_active_users,2026-11-01,1240,team
weekly_active_users,2026-11-01,310,enterprise
```

### 2. Per-arm experiment summaries (`table_kind="experiment_summaries"`)
Required columns: `experiment_id`, `arm`, `date` (`YYYY-MM-DD`), `metric_id`, `units` (integer >= 1), `sum`, `sum_sq` (must satisfy `sum_sq * units >= sum^2`).

### 3. Releases / launches (`table_kind="releases"`)
Required columns: `source_app`, `release_version`, `first_received_at`.

## Two-step upload flow (preview → confirm)
1. Call `sandbox_upload_preview(csv_text=..., table_kind=...)`.
2. Show the person the preview summary: row count, bytes, metrics detected, date range, and `data_label: visitor_uploaded_data`.
3. Ask the person to confirm importing these aggregated rows.
4. Only after they reply yes, call `sandbox_upload_confirm` with the returned `preview_token` and their exact quoted confirmation.
5. Never invent or guess data. If the preview is refused, explain the exact column or validation reason so they can fix the CSV.

## Deleting uploaded data
When the person asks to delete their data or reset their sandbox, ask for explicit confirmation containing the word "delete", then call `sandbox_delete(person_confirmation=...)`.
