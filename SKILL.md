---
name: weekly_wxcce_review
description: Use when the user wants a weekly Webex Contact Center Enterprise P1/P2 review created from a report sheet, Webex incident spaces, and ServiceNow data, including requests like $weekly_wxcce_review, Weekly WxCCE P1/P2 review, build the leadership summary tab, map incidents into an Excel template, classify true P1/P2 incidents, or cross-reference TAC SR, BEMS, and SNOW cases with preference to Webex spaces.
---

# Weekly WxCCE P1/P2 Review

Create a leadership-oriented weekly P1/P2 review for WxCCE incidents by
mapping incident data from the report sheet into the user-provided template and
verifying each row against Webex spaces and ServiceNow. Prefer Webex spaces over
ServiceNow when the sources differ.

## Start Here

1. Read [references/workflow.md](references/workflow.md).
2. Locate the sample sheet `WxCCE Sample.xlsx` under `~/Desktop/AI` before
   starting extraction or mapping.
3. Ask the user only for the report sheet when it has not yet been provided.
4. Confirm the target week only if it is missing or ambiguous in the provided
   inputs.

## Inputs Required

- Incident report sheet
- Sample sheet `WxCCE Sample.xlsx` from `~/Desktop/AI`
- Access to relevant Webex spaces
- Access to ServiceNow cases

## Operating Rules

- Prefer Webex spaces, especially `WxDIO Calling and CCE Notifications`, over
  ServiceNow updates for customer impact, mitigation, duration, and leadership
  summary content.
- Inspect the relevant Webex space for attached RCA or RFO PDF files before
  drafting the leadership summary. Treat visible attachment cards, previews, or
  titles such as `Root Cause Analysis` and `Reason for Outage` as candidate PDF
  evidence. If a PDF is available, open it and use its content, especially the
  Executive Summary when present, as the preferred source for leadership
  summary language.
- Do not include hostnames, IP addresses, or usernames in the output.
- Exclude actions performed by or instructed to the `PRIME` or `IC` bot, except
  direct `PRIME` bot `/ai add` entries that must be captured as key actions.
- Keep the report in past tense when the incident happened in the past.
- Keep the `Short Description – Include Impact Summary` field unchanged from the
  source report sheet.
- Do not omit any P1/P2 rows from the report. If a case is not a true P1/P2,
  keep it in the output and explain that classification in the designated notes
  columns.
- Present the final result as a clean table aligned exactly to the sample sheet
  headers from `~/Desktop/AI/WxCCE Sample.xlsx` so it can be pasted into Excel.

## Output Expectations

- One row per reviewed incident
- Exact header order from the sample sheet
- Leadership-oriented summary text with the exact problem, actual customer
  impact, and the explicit fix or mitigation step taken, check for RCA or RFO attachement
  and update the summary accordingly.
- Explicit classification for `True P1/P2`, `Primary Incident?`, `Implicated
  Component`, `RC Type for MBER`, `Customer Prod Impact`, `Contract SLA`, and
  `RCA Needed`

## Bundled Resources

- Workflow and field rules: [references/workflow.md](references/workflow.md)
