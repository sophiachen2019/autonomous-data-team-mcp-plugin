# Autonomous Data Team (ADT) public sandbox

Run the Autonomous Data Team weekly loop in Claude Code, Codex, or Cursor: review metrics, investigate movements, forecast against targets, design and read out experiments, evaluate launches/campaigns, and approve decisions — on the simulated demo company or on your own aggregated CSVs.

## Before you start

Anyone can install this public plugin (`sophiachen2019/autonomous-data-team-mcp-plugin`). Sign in with any Google account and you get your own isolated sandbox workspace (`sandbox_<id>`).

- **Aggregated data only:** uploaded CSVs are capped at 5 MB and user-level / PII columns are refused.
- **Retention:** idle sandboxes are deleted automatically after 30 days, or immediately on request (`sandbox_delete`).
- **Your own Claude/Codex does the writing:** ADT's server runs workflows, holds the record, and enforces approval gates with zero server-side LLM calls.

## Claude Code

```text
/plugin marketplace add sophiachen2019/autonomous-data-team-mcp-plugin
/plugin install autonomous-data-team@s-curve
/reload-plugins
```

Open `/mcp`, select **autonomous-data-team**, choose **Authenticate**, sign in with your Google account, then click **Finish connecting and open my workspace**. That signs you in to the browser view too.

## Codex

```sh
codex plugin marketplace add https://github.com/sophiachen2019/autonomous-data-team-mcp-plugin.git
codex plugin add autonomous-data-team@s-curve
```

```sh
codex mcp login autonomous-data-team
```

Sign in with Google and click **Finish connecting and open my workspace**, then start a new Codex session. Installing the plugin adds the connection, so there is nothing to put in `config.toml`.

## First check

Ask: *"Which ADT sandbox am I connected to? Walk me through a week of the demo company."*

- Use **`start-here`** to see your sandbox status (`whoami`), advance the demo week (`sandbox_advance_week`), or send feedback (`send_feedback`).
- Use **`data-onboarding`** to preview and import your own aggregated daily metrics CSV (`sandbox_upload_preview` → confirm → `sandbox_upload_confirm`).

## See it in your browser

**[Open the sandbox in your browser](https://adt-mcp-sandbox-154742125932.us-central1.run.app)** and sign in with the same Google account. It is the same sandbox: advance the demo company a week, read its reports and decide what waits in **Approvals**, there or here. Work you do in Claude Code or Codex shows when you come back to the tab.

The browser works without the plugin. It shows the demo company only; to use your own CSVs, stay in the plugin.

## Troubleshooting

If sign-in doesn't complete, check that you chose a Google account with a verified email, then reconnect from `/mcp` (Claude Code) or `codex mcp login autonomous-data-team` (Codex).

## Send feedback

Ask “Preview feedback for the ADT sandbox team.” Review the category and message. The report also includes your signed-in email and sandbox project ID. Confirm to submit once, edit the draft or cancel. A saved report may still be awaiting email delivery.
