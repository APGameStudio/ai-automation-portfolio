# Job Match Agent — AI job scout built with n8n + Gemini

An automation that finds new job listings, scores each one against my CV with an LLM, and sends only the strong matches to Telegram.

![Automatic job scout workflow in n8n](screenshots/workflow-v2-auto.png)

## What it does

**v1 — on demand (`job-match-agent.workflow.json`)**
Form → build prompt → Gemini API → parse JSON → Telegram message with score, matching skills, gaps and a CV tip.

**v2 — fully automatic (`job-scout-auto.workflow.json`)**
Every 6 hours → fetch remote software jobs (Remotive API) → split into items → skip jobs already seen in earlier runs → score up to 10 new jobs with Gemini → keep only 60+ matches → Telegram alert.

**v3 — LinkedIn job alerts for Israel (`linkedin-alerts-scout.workflow.json`)**
New LinkedIn job-alert email (IMAP trigger on Gmail) → one Gemini call extracts every job in the email and scores it → 60+ matches → Telegram alert with the job link and the reason.

```
Schedule → HTTP (Remotive) → Code (split + clean HTML) → Remove Duplicates → Limit
        → Code (prompt) → HTTP (Gemini, batched + retry) → Code (parse + filter) → Telegram
```

## Engineering details

- **Tuned from real results:** the first Remotive search returned marketing and copywriting jobs (scores 0–45), so the query was narrowed to the software-dev category and the threshold set to 60.

- **Structured LLM output:** Gemini is called with `responseMimeType: application/json` and a fixed schema (`score`, `verdict`, `matching_skills`, `gaps`, `cv_tip`), so the result can be parsed and filtered reliably.
- **Reliability:** retry on fail (5 tries, 5 s apart) after hitting real `503 / high demand` errors from the model API; the job fetch also retries.
- **Rate limiting:** requests to the LLM are batched one at a time with a 4 s interval to stay inside the free-tier quota.
- **Deduplication across runs:** n8n Remove Duplicates keeps state between executions, so each job is scored once.
- **Business rules in the prompt:** jobs whose allowed location excludes Israel are scored 0 automatically.
- **Secrets:** API keys live in n8n credentials (Header Auth, Telegram), never in the workflow file.

## Stack

n8n (self-hosted in Docker) · Google Gemini API · Remotive public API · Telegram Bot API · JavaScript (Code nodes)

## Run it yourself

1. `docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n`
2. Import the workflow JSON in n8n.
3. Create a Header Auth credential (`x-goog-api-key` = your Gemini key) and a Telegram credential; set your chat ID.
4. Execute, then publish.

## Screenshots

**v1 — on-demand form**
![Form-based workflow](screenshots/workflow-v1-form.png)

**v3 — LinkedIn job alerts (published, runs on every new alert email)**
![LinkedIn alerts workflow](screenshots/workflow-v3-linkedin.png)

**Telegram alerts** — a real match (68/100) and a job the agent correctly marked as a poor fit (10/100)

<img src="screenshots/telegram-alert.png" width="480" alt="Telegram alerts sent by the agent">

## Example output

```
🟡 68/100 - AI Integration & Automation Specialist @ Voicenter
✅ Match: n8n, LLM APIs, Webhooks, JSON, AI pipelines & automation
⚠️ Gaps: Make, explicit JavaScript/Python
💡 CV tip: Highlight multi-app SaaS workflows built in n8n and the JavaScript used in code nodes.
```

## Next

- Log every scored job to a sheet for weekly stats.
