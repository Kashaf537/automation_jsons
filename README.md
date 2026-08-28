# AI Automation Workflows — n8n

This project contains two automated AI workflows built with **n8n**, using Gmail, Google Sheets, Slack, and an LLM to automate email classification and content processing.

## Automations

### Automation #1 — Email Triage & Routing

**Purpose:**
Automatically process incoming emails using an LLM, classify and summarize them, and route high-priority messages for immediate attention.

**Workflow:**

```text
Gmail Trigger
     ↓
Extract Email Data
     ↓
Structured LLM
     ↓
Validate JSON
     ↓
Priority Routing
   ↙        ↘
High        Normal
 ↓            ↓
Slack       Sheet/Label
 ↓
Run Logging
```

**Structured output example:**

```json
{
  "category": "technical_support",
  "priority": "high",
  "sentiment": "negative",
  "needs_human": true,
  "summary": "Production server outage requires immediate attention."
}
```

**Key behavior:**

* Automatically triggers when a new Gmail arrives.
* Uses structured JSON prompting developed in Week 02.
* Classifies and summarizes incoming messages.
* Routes `priority = high` messages to Slack.
* Handles invalid output and processing failures.
* Uses retries/fallback where configured.
* Logs workflow runs and errors.

---

### Automation #2 — AI Content/Data Pipeline

**Purpose:**
Automatically transform new content submitted through Google Sheets into an AI-generated summary, tags, and draft.

**Workflow:**

```text
Google Sheets Trigger
        ↓
Input Validation
        ↓
AI Agent / LLM
        ↓
Output Validation
        ↓
Update Same Row
        ↓
Run Logging
```

**Input columns:**

```text
id | title | content
```

**Generated columns:**

```text
summary | tags | draft
```

**Workflow-control columns:**

```text
status | error
```

A successful record is marked:

```text
status = SUCCESS
```

A failed validation/processing record can be marked:

```text
status = FAILED
```

---

## Error Handling

Both automations are designed to prevent silent failures.

The project uses:

* Error branches
* Validation checks
* Retry logic where applicable
* Fallback handling
* A separate Error Handler workflow
* Execution/run logging

The Error Handler uses n8n's **Error Trigger** to capture workflow-level failures.

Example log structure:

```text
workflow | row_id | status | message
```

For debugging, an `execution_id` can also be stored as an additional field.

---

## Automatic Triggering

The workflows must be **published** to run automatically.

### Automation #1

```text
New Gmail
   ↓
Gmail Trigger
   ↓
Workflow executes automatically
```

### Automation #2

```text
New Google Sheets row
   ↓
Google Sheets Trigger
   ↓
Workflow executes automatically
```

`Execute Workflow` is used for development/testing only and is not required for normal operation.

---

## Testing

### Automation #1

Send a new email such as:

**Subject:** `URGENT: Production Server Down`

The workflow should classify it as high priority and send a Slack notification.

Expected result:

```text
Gmail → LLM → priority: high → Slack → Log
```

### Automation #2

Add a new row to the input Google Sheet:

```text
id: TEST-002
title: AI-Powered E-Commerce
content: Our online store receives hundreds of customer questions every day...
```

The workflow should generate:

```text
summary
tags
draft
```

and update the same row with:

```text
status = SUCCESS
```

---

## Cost

The main variable cost is LLM API usage. Cost depends on:

* Selected LLM model
* Number of processed emails/rows
* Input and output token usage
* Number of retries

Gmail, Google Sheets, Slack, and n8n costs depend on the plans being used.

For small-scale testing, API usage should remain low.

---

## Troubleshooting

| Problem                       | Solution                                                        |
| ----------------------------- | --------------------------------------------------------------- |
| Gmail doesn't trigger         | Publish workflow and verify Gmail credentials/trigger settings  |
| Google Sheet doesn't trigger  | Publish workflow and verify spreadsheet, sheet, and credentials |
| AI fails                      | Check API key, model, prompt, and API availability              |
| Invalid JSON                  | Check structured output schema and Week-02 prompt               |
| High priority doesn't notify  | Check `priority == high` routing condition                      |
| Slack doesn't receive message | Check Slack credentials, channel, and message mapping           |
| Sheet isn't updated           | Check row matching and Google Sheets credentials                |
| Error Handler doesn't run     | Confirm Error Workflow is selected and published                |
| Status is empty               | Explicitly map `SUCCESS`/`FAILED` in the appropriate branch     |
| Failure isn't logged          | Check the success/error logging paths                           |

---

## Project Requirements Covered

This project demonstrates:

* ✅ Automatic event-driven workflows
* ✅ Gmail integration
* ✅ Google Sheets integration
* ✅ Slack integration
* ✅ LLM classification and summarization
* ✅ Structured JSON LLM output
* ✅ Conditional routing
* ✅ Error handling
* ✅ Retry/fallback mechanisms
* ✅ Execution logging
* ✅ Real-data testing

## Conclusion

These workflows demonstrate how LLMs can be integrated with n8n to create reliable, event-driven business automations. Automation #1 focuses on intelligent email triage and routing, while Automation #2 focuses on AI-powered content transformation and structured data processing.
