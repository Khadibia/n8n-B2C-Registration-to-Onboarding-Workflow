# n88n — B2C onboarding automation

This repo includes a **self-hosted n8n** workflow for B2C customer onboarding: capture signups, AI-assisted qualification, HTML emails, reminder ladder for incomplete onboarding, and a webhook when someone finishes.

**Canonical export:** [`B2C Registration to Onboarding Workflow.json`](B2C%20Registration%20to%20Onboarding%20Workflow.json) (**26 nodes**)

**GitHub (import bundle + full setup):** [n8n-B2C-Registration-to-Onboarding-Workflow](https://github.com/Khadibia/n8n-B2C-Registration-to-Onboarding-Workflow)

---

## What `B2C Registration to Onboarding Workflow.json` does

The workflow closes the gap between **“they signed up”** and **“they actually onboarded”**—where teams often lose leads because qualification is inconsistent and follow-up stops after day one.

| Stage | What happens |
|-------|----------------|
| **Signup** | Public form → row in n8n **Data Table** |
| **Screening** | **Hugging Face** Llama (HTTP, few-shot JSON) → `accept` or `decline` |
| **Accepted** | HTML welcome email + internal ops notification; `onboarding_status` = `pending` |
| **Declined** | HTML decline email; row updated |
| **Waiting** | Daily job increments `status_days` from `createdAt` and sends escalating HTML reminders |
| **Expired** | After the day ladder, slot marked `expired` + final email |
| **Completed** | External app hits **webhook** → `onboarding_status` = `completed` (reminders stop) |

There is **no payment step**. Success is **onboarding completed**, signaled by the webhook.

**Stack highlights**

- **Self-hosted n8n** (not n8n Cloud–locked to this export)
- **Set → HTTP Request → Code** instead of a paid OpenAI/Anthropic agent node
- Default model route: `meta-llama/Meta-Llama-3-8B-Instruct:novita` on [Hugging Face Inference](https://router.huggingface.co)
- **Gmail** nodes send HTML emails

---

## Flow overview

```
SIGNUP & SCREENING
  On form submission → Create Customer Record → Build HF Request → HTTP Request1
    → Parse Screening Result → Approval Decision
      ├─ accept → Update Customer Accepted → Send Approval Mail → Notify Team - Accepted
      └─ decline → Update Customer Declined → Send Disapproval Mail

ONBOARDING COMPLETE (webhook)
  Webhook (POST onboarding-complete) → If (event = onboarding.completed)
    → Mark Onboarding Complete1

DAILY REMINDERS (schedule)
  Schedule Trigger → Get all records → Compute and Update Days Since Accepted
    → One Day Unboarded → Send Reminder 1
    → 2 Days Unboarded → Send Reminder 2
    → 3 Days Unboarded → Send Reminder 3
    → 4th Day Unboarded → Mark Onboarding Expired1 → Notify Applicant
```

---

## Nodes (26)

### Signup & AI screening

| Node | Type | Purpose |
|------|------|---------|
| **On form submission** | Form trigger | Collects First/Last name, Email, phone, plan, primary goal |
| **Create Customer Record** | Data Table | Inserts applicant; initial `status` = `pending` |
| **Build HF Request** | Set | Builds `model`, `system_message`, and screening `prompt` (few-shot + form fields) |
| **HTTP Request1** | HTTP Request | POST to Hugging Face chat completions; uses **Header Auth** credential |
| **Parse Screening Result** | Code | Reads `choices[0].message.content`, parses JSON → `decision`, `confidence`, `reason_code`, `screening_summary` |
| **Approval Decision** | IF | Branches on `decision === accept` |
| **Update Customer Accepted** | Data Table | `status` = `accepted`, `onboarding_status` = `pending`, `status_days` = 0 |
| **Send Approval Mail** | Gmail | HTML: accepted, 7-day onboarding window + CTA link |
| **Notify Team - Accepted** | Gmail | HTML internal summary for ops |
| **Update Customer Declined** | Data Table | Marks decline + screening metadata |
| **Send Disapproval Mail** | Gmail | HTML polite rejection |

### Onboarding completion webhook

| Node | Type | Purpose |
|------|------|---------|
| **Webhook** | Webhook | `POST` path `onboarding-complete` |
| **If** | IF | Continues only when `body.event` is `onboarding.completed` |
| **Mark Onboarding Complete1** | Data Table | Sets `onboarding_status` = `completed` (match on **Email**) |

Example body your app should send:

```json
{
  "event": "onboarding.completed",
  "email": "customer@example.com"
}
```

### Daily reminders

| Node | Type | Purpose |
|------|------|---------|
| **Schedule Trigger - 8am every morening** | Schedule | Runs the reminder branch daily |
| **Get all records** | Data Table | Rows where `status` = `accepted` and `onboarding_status` = `pending` |
| **Compute and Update Days Since Accepted** | Data Table | Writes `status_days` from `createdAt`: `floor(days) + 1` |
| **One Day Unboarded** | IF | `status_days` == 1 → **Send Reminder 1** |
| **Send Reminder 1** | Gmail | HTML ~2 days left |
| **2 Days Unboarded** | IF | `status_days` == 2 → **Send Reminder 2** |
| **Send Reminder 2** | Gmail | HTML one day left |
| **3 Days Unboarded** | IF | `status_days` == 3 → **Send Reminder 3** |
| **Send Reminder 3** | Gmail | HTML final reminder |
| **4th Day Unboarded** | IF | `status_days` > 3 → expire path |
| **Mark Onboarding Expired1** | Data Table | `onboarding_status` = `expired` |
| **Notify Applicant** | Gmail | HTML slot released |


---

## Data Table columns (expected)

Create a table in n8n and wire it in **every** Data Table node (replace the placeholder table ID from the export).

| Column | Type | Notes |
|--------|------|--------|
| `First_Name` | string | |
| `Last_Name` | string | |
| `Email` | string | Webhook + emails |
| `Phone` | number/string | |
| `Plan` | string | Plan interest |
| `What_are_you_trying_to_achiev` | string | Primary goal |
| `status` | string | `pending` → `accepted` |
| `onboarding_status` | string | `pending` → `completed` / `expired` |
| `status_days` | number | Updated by schedule branch |
| `createdAt` | datetime | Set on insert by n8n |

**Filter tip:** On update nodes, **Column** must be the field name (e.g. `id`), **Value** is the expression (e.g. `{{ $('Create Customer Record').item.json.id }}`). Do not put expressions in the Column dropdown.

---

## Quick setup (n8n)

1. Import [`B2C Registration to Onboarding Workflow.json`](B2C%20Registration%20to%20Onboarding%20Workflow.json).
2. Create the Data Table and re-select it on all Data Table nodes.
3. Add **Header Auth** credential: `Authorization` = `Bearer hf_...`.
4. Reconnect **Gmail** on all email nodes.
5. Replace `https://example.com/onboarding` and `support@example.com` in HTML bodies.
6. Activate workflow; test form → screening → accept/decline paths.
7. Test webhook: `POST` to your n8n webhook URL with `onboarding.completed`.
8. Enable schedule for reminders.

---
