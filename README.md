# 🎫 Customer Support Ticket Router
### Built with n8n · Slack · Google Sheets · Jira · Gmail

An automated support ticket routing system that receives incoming tickets via webhook and intelligently routes them to the correct team and tool based on ticket category — with zero manual intervention.

---

## 📌 What This Does

When a customer submits a support ticket, this workflow:

1. **Receives** the ticket via a POST webhook
2. **Reads** the `category` field from the JSON payload
3. **Routes** it to the correct destination automatically
4. **Delivers** it in the format each team actually uses

No one manually forwards tickets. No tickets get lost. Every category has a guaranteed destination — including an unmatched fallback.

---

## 🔀 Routing Logic

| Category | Destination | Why |
|----------|-------------|-----|
| `billing` | Slack `#kamran` | Billing team monitors Slack |
| `shipping` | Google Sheets | Logistics team tracks in a spreadsheet |
| `technical` | Jira (new issue) | Dev team works in Jira |
| `refund` | Gmail (email) | Finance team works via email |
| anything else | Slack `#general` | Fallback — needs manual review |

---

## 🏗️ Workflow Architecture

```
[POST /webhook]
      │
      ▼
[Webhook Node]
  Receives JSON payload with ticket data
      │
      ▼
[Switch Node — mode: Rules]
  Reads: $json.body.category
      │
      ├── "billing"   ──► [Slack Node]
      │                    Channel: #kamran
      │                    Message: ticket details formatted
      │
      ├── "shipping"  ──► [Google Sheets Node]
      │                    Operation: Append Row
      │                    Columns: ticket_id, from, subject,
      │                             category, priority
      │
      ├── "technical" ──► [Jira Node]
      │                    Project: Support
      │                    Issue Type: Problem
      │                    Summary: subject field
      │
      ├── "refund"    ──► [Gmail Node]
      │                    To: finance@team.com
      │                    Subject: ticket subject
      │                    Body: full ticket details
      │
      └── [Fallback]  ──► [Slack Node]
                           Channel: #general
                           Message: unrouted ticket alert
```

---

## 📦 Input Payload Format

Send a POST request to the webhook URL with this JSON body:

```json
{
  "ticket_id": "T-1001",
  "from": "customer@gmail.com",
  "subject": "My order hasn't arrived",
  "category": "shipping",
  "priority": "high"
}
```

### Field Reference

| Field | Type | Required | Example |
|-------|------|----------|---------|
| `ticket_id` | string | ✅ | `"T-1001"` |
| `from` | string | ✅ | `"customer@gmail.com"` |
| `subject` | string | ✅ | `"Order not arrived"` |
| `category` | string | ✅ | `"billing"` / `"shipping"` / `"technical"` / `"refund"` |
| `priority` | string | ✅ | `"low"` / `"high"` / `"urgent"` |

---

## 🧪 Test Payloads

Run all 5 to verify every branch fires correctly.

**Test 1 — Billing → Slack**
```json
{
  "ticket_id": "T-1001",
  "from": "ali@gmail.com",
  "subject": "Double charged on my card",
  "category": "billing",
  "priority": "high"
}
```

**Test 2 — Shipping → Google Sheets**
```json
{
  "ticket_id": "T-1002",
  "from": "sara@gmail.com",
  "subject": "My order hasn't arrived",
  "category": "shipping",
  "priority": "high"
}
```

**Test 3 — Technical → Jira**
```json
{
  "ticket_id": "T-1003",
  "from": "dev@gmail.com",
  "subject": "Login page is broken",
  "category": "technical",
  "priority": "urgent"
}
```

**Test 4 — Refund → Gmail**
```json
{
  "ticket_id": "T-1004",
  "from": "customer@gmail.com",
  "subject": "I want a refund for order #554",
  "category": "refund",
  "priority": "high"
}
```

**Test 5 — Fallback → Slack #general**
```json
{
  "ticket_id": "T-1099",
  "from": "anon@gmail.com",
  "subject": "Random question about your service",
  "category": "other",
  "priority": "low"
}
```

---

## 🔧 Node Configuration Details

### Webhook Node
- Method: `POST`
- Path: auto-generated UUID
- Response mode: `Immediately`
- Auth: None (add HMAC for production)

### Switch Node
- Mode: `Rules`
- Field evaluated: `{{ $json.body.category }}`
- Case sensitive: `true`
- Type validation: `strict`
- Fallback output: `enabled` (Output 4)

### Slack Node (Billing)
- Resource: Message
- Operation: Send
- Channel: `#kamran` (by name)
- Message template uses expressions for all fields

### Google Sheets Node (Shipping)
- Operation: Append Row
- Mapping mode: Manual
- Columns mapped: `ticket_id`, `from`, `subject`, `category`, `priority`

### Jira Node (Technical)
- Resource: Issue
- Operation: Create
- Project: Support (`SUP`)
- Issue Type: `[System] Problem`
- Summary: `{{ $json.body.subject }}`

### Gmail Node (Refund)
- Operation: Send
- To: hardcoded finance email
- Subject: `{{ $json.body.subject }}`
- Body: full ticket details as plain text

### Slack Node (Fallback)
- Channel: `#general`
- Flags unmatched tickets for manual review

---

## 🔑 Credentials Required

| Service | Auth Type | Where to get it |
|---------|-----------|-----------------|
| Slack | API Token (Bot) | api.slack.com/apps → Bot Token |
| Google Sheets | OAuth 2.0 | Google Cloud Console → Sheets API |
| Jira | API Token | id.atlassian.com/manage-profile/security |
| Gmail | OAuth 2.0 | Google Cloud Console → Gmail API |

---

## 🚀 How to Import and Run

1. Clone this repo or download `ticket-router.json`
2. Open n8n → **Import Workflow** → upload the JSON
3. Set up credentials for Slack, Google Sheets, Jira, Gmail in n8n Settings
4. Update the Google Sheet URL in the Sheets node to your own sheet
5. Update the Jira project key if different from `SUP`
6. Click **Execute Workflow**
7. Send any test payload via Postman to the webhook URL
8. Watch the correct branch light up green

---

## 💡 Key Concepts Demonstrated

- **Webhook as entry point** — passive HTTP listener that accepts external POST data
- **Switch node routing** — multi-branch conditional logic based on field value
- **Fallback output** — safety net for unmatched conditions, prevents silent failures
- **Expression syntax** — `{{ $json.body.fieldName }}` to extract nested webhook data
- **Multi-tool integration** — single workflow touches 4 different external services
- **API Token auth** — Slack, Jira (static credentials)
- **OAuth 2.0 auth** — Google Sheets, Gmail (delegated permission flow)

---

## 📁 Repository Contents

```
/
├── README.md              ← This file
└── ticket-router.json     ← n8n workflow export (importable)
```

---
---

## 👤 Author

**Kamran** — AI Workflow Automation Engineer in training  
Building production n8n workflows · Lahore, Pakistan  
[GitHub](https://github.com/) · [LinkedIn](https://linkedin.com/)
