# Client Onboarding & AI Scope Generator (Make.com)

A zero-cost, webhook-triggered automation built in **Make.com** and **Groq (`openai/gpt-oss-120b`)** that converts incoming client project briefs into structured JSON scopes and routes leads by budget tier.

![Make.com Scenario Canvas](./make-client-onboarding-canvas.png)

## How It Works

```text
Custom Webhook (Client Brief Intake)
        │
        ▼
Groq — Create a JSON Chat Completion (openai/gpt-oss-120b)
        │
        ▼
Router (checks Result.priority)
   ├── High Priority ($2,000+)  ──► Webhook Response (200 JSON: fast-track discovery call)
   └── Standard / Discovery     ──► Webhook Response (200 JSON: self-serve discovery form)
```

* **Trigger:** Instant Make.com Custom Webhook accepting `client_name`, `company`, `budget`, `project_type`, and `brief`.
* **AI Scoping:** Groq returns structured JSON containing `priority`, `summary`, `recommended_stack`, `deliverables`, `estimated_weeks`, and `next_step`.
* **Routing:** Branches automatically on `priority == "High"` (budget >= $2,000) vs. standard discovery leads.
* **Cost:** **$0** using the Make.com Free plan (1,000 credits/mo; ~3 credits per run) and Groq's free API tier. No API keys or live webhook URLs are stored in the exported blueprint.

## Sample Request

```bash
curl -s -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "client_name": "Alex Rivera",
    "company": "Rivera Property Group",
    "budget": 2500,
    "project_type": "Lead Automation",
    "brief": "We receive 40 inquiries a day across email and Facebook forms. We need them categorized, scored, and logged into a spreadsheet with instant Slack alerts for hot leads."
  }' | python3 -m json.tool
```

## Sample Response (`high_priority`)

```json
{
  "route": "high_priority",
  "action": "Fast-Track Onboarding & Discovery Call",
  "client": "Alex Rivera",
  "company": "Rivera Property Group",
  "budget_usd": 2500,
  "scope": {
    "priority": "High",
    "summary": "Automate ingestion of email and Facebook form leads, categorize and score them, log to a spreadsheet, and send instant Slack alerts for hot leads.",
    "recommended_stack": ["Zapier", "Google Sheets", "Slack"],
    "deliverables": [
      "Zapier workflow linking email and Facebook leads to Google Sheets",
      "Lead categorization and scoring logic implemented",
      "Real-time Slack alerts for leads above score threshold"
    ],
    "estimated_weeks": 3,
    "next_step": "Schedule a kickoff call to review the email and Facebook form formats and obtain access to Slack and Google accounts"
  }
}
```

## How to Import

1. Open **Make.com** → **Scenarios** → **Create a new scenario**.
2. Click the **`...`** menu in the scenario builder → **Import blueprint**, and select `client-onboarding-ai-scope.blueprint.json`.
3. Create your own **Custom webhook** on Module 1 and connect your own **Groq API key** on Module 3.
4. Click **Save**, run **Run once**, and test with the `curl` command above (try `"budget": 800` to test the `standard_discovery` branch).
