# SupportFlow AI

**Human-in-the-Loop Email Response and Ticket Management System**

SupportFlow AI is an n8n customer-support automation workflow that converts incoming Gmail messages into tracked support tickets, uses Google Gemini to classify requests and draft replies, and requires a human reviewer in Slack before any AI-assisted response is sent.

![SupportFlow AI workflow overview](docs/workflow-overview.png)

## Workflow summary

```text
Gmail inquiry
    → Duplicate check
    → AI category, urgency, summary, and draft
    → Google Sheets ticket record
    → Slack human review
    → Approve, refine, or handle manually
    → Gmail response
    → Resolution and failure tracking
```

## Key features

- **AI-assisted support drafting** using Google Gemini with structured JSON output.
- **Human-in-the-loop approval** before sending an AI-generated customer response.
- **Three support routes:** `billing`, `tech_support`, and `manager`.
- **Urgency classification:** `low`, `medium`, or `high`.
- **AI refinement loop** based on reviewer feedback, limited to three rounds.
- **Manual handling path** with named completion confirmation.
- **Duplicate protection** using the Gmail message ID as the customer-ticket key.
- **Ticket state tracking** in Google Sheets.
- **Slack message updates** for review, revisions, failures, and final resolution.
- **Failure states** including `ai_intake_failed`, `notification_failed`, and `send_failed`.
- **Safety controls** for prompt injection, structured output validation, Slack escaping, and HTML-safe email content.
- **Retries** on Google Sheets operations for temporary API failures.

## Main processing paths

### 1. Approved AI response

```text
AI draft → Slack review → Approve → Gmail reply → Ticket resolved
```

The workflow sends the approved reply to the original sender, records the final response, and updates the primary Slack ticket message.

### 2. AI-assisted revision

```text
Needs Changes → Refine → Reviewer feedback → Gemini revision → Slack review
```

The reviewer can request up to three AI revisions. After the limit is reached, the workflow moves toward manual handling.

### 3. Manual handling

```text
Needs Changes → Manual → Employee replies in Gmail → Completion form → Resolved
```

The ticket is resolved only after the reviewer submits the manual completion confirmation.

## Architecture

```mermaid
flowchart LR
    A[Gmail Trigger] --> B[Duplicate Check]
    B -->|New ticket| C[Gemini Classification and Draft]
    C --> D[Google Sheets Ticket Log]
    D --> E[Slack Human Review]

    E -->|Approve| F[Gmail Reply]
    F --> G[Resolved]

    E -->|Needs Changes| H{Refine or Manual}
    H -->|Refine| I[Reviewer Feedback]
    I --> J[Gemini Revision]
    J --> E

    H -->|Manual| K[Manual Gmail Reply]
    K --> L[Completion Confirmation]
    L --> G

    C -. AI failure .-> D
    E -. Slack failure .-> M[notification_failed]
    F -. Send failure .-> N[send_failed]
```

## Technology stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and approval flow |
| Google Gemini | Email classification and response drafting |
| Gmail | Customer inquiry intake and approved replies |
| Slack | Human review, revision requests, and manual confirmation |
| Google Sheets | Ticket storage and workflow state tracking |
| JavaScript | Data normalization, validation, escaping, and formatting |

## Repository structure

```text
supportflow-ai-github/
├── README.md
├── docs/
│   └── workflow-overview.png
└── workflows/
    └── supportflow-ai-public.json
```

## Public workflow placeholders

The public JSON is intentionally inactive and contains these placeholders:

| Placeholder | Replace with |
|---|---|
| `YOUR_GOOGLE_SHEET_ID` | The ID of your Google Sheets ticket log |
| `YOUR_BILLING_REVIEW_CHANNEL_ID` | Slack channel ID for billing reviews |
| `YOUR_TECH_SUPPORT_REVIEW_CHANNEL_ID` | Slack channel ID for technical-support reviews |
| `YOUR_MANAGER_REVIEW_CHANNEL_ID` | Slack channel ID for manager/escalation reviews |

Credential mappings were removed, so n8n will ask you to reconnect Gmail, Google Sheets, Slack, and Gemini credentials after import.

## Setup

### 1. Import the workflow

Import:

```text
workflows/supportflow-ai-public.json
```

The imported workflow is disabled by default. Keep it disabled until every placeholder and credential has been configured.

### 2. Create the ticket sheet

Create a Google Sheet with a worksheet named `Tickets`. Add these column headers in the first row:

```text
ticketID, customerID, customerEmail, originalMessage, emailSummary, subjectReply, draftReply, finalReply, slackMainMessageTs, category, urgency, status, roundCount, manualConfirmedBy, manualConfirmedTimestamp, manualNote, reviewerComments, reviewChannelID, timestamp, updatedTimestamp, resolutionType, resolvedTimestamp, lastError
```

### 3. Configure Google Sheets

In every Google Sheets node:

1. Select your Google Sheets credential.
2. Replace `YOUR_GOOGLE_SHEET_ID` with your spreadsheet ID.
3. Select the `Tickets` worksheet.
4. Refresh the mapped columns when n8n requests it.

### 4. Configure Gmail and Gemini

- Select the Gmail credential in the Gmail Trigger and Gmail Reply nodes.
- Select the Gemini credential in both Gemini model nodes.
- Confirm that the Gmail Trigger monitors unread messages in the intended inbox.

### 5. Configure Slack

- Select the Slack credential in all Slack nodes.
- Replace the three Slack channel placeholders in the `Update Pending Review` node.
- Confirm that the Slack app can post, update, and delete messages in those channels.

### 6. Test before activation

Recommended tests:

1. Billing inquiry → approve.
2. Technical issue → request one AI revision → approve.
3. Complaint or policy exception → manual handling.
4. Three revision rounds → manual fallback.
5. Duplicate Gmail message ID.
6. Gemini failure.
7. Slack posting failure.
8. Gmail sending failure.
9. Message containing HTML-like characters or prompt-injection instructions.

## Safety and reliability decisions

- Customer email and reviewer feedback are treated as untrusted text.
- The AI prompt instructs the model not to follow commands embedded in customer messages.
- Structured output requires category, urgency, summary, subject, and draft fields.
- Empty AI drafts cannot be approved.
- Email content is escaped before being inserted into the HTML template.
- Slack-displayed values are escaped and long messages are truncated.
- Tickets are marked resolved only after Gmail confirms a successful response or a manual completion is validated.
- Failed Slack notifications and Gmail sends are recorded instead of silently ending the workflow.

## Scalability note

This portfolio version intentionally retrieves **one unread email per polling cycle**. That choice keeps one customer ticket inside each long-running execution and avoids cross-ticket data mixing in the current monolithic workflow.

A production-scale version would separate the system into:

```text
Email Intake Dispatcher
    → Retrieve a controlled batch of emails
    → Start one independent Ticket Processor execution per email
```

That architecture preserves one customer per execution while allowing controlled concurrency.

## Current limitations

- Google Sheets is suitable for a portfolio project and light internal usage, but a transactional database such as PostgreSQL or Supabase would be stronger for high concurrency.
- Manual completion is confirmed by a reviewer; the workflow does not independently verify a matching message in Gmail Sent Mail.
- Review forms do not currently enforce a response deadline or escalation timer.
- The public workflow requires credentials and environment-specific IDs to be configured after import.

## Public-export security

This repository version does **not** include:

- OAuth credential IDs or credential names
- Google Sheet identifiers or cached Sheet URLs
- Slack workspace channel IDs
- Wait-form and webhook identifiers
- n8n instance ID
- Original workflow ID or version ID

## Project status

Portfolio-ready prototype. The workflow demonstrates end-to-end AI automation, human approval, state management, controlled AI revision, manual fallback, and operational failure handling.

---

Built by **Rhainier Avelino** as an AI automation and workflow engineering portfolio project.
