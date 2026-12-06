# Tech Manual Assistant — RAG chatbot for field technicians (n8n + Gemini)

Upload equipment manuals (PDF) through a form; technicians then ask questions in a chat and get short, step-by-step answers **taken only from the manuals**, with safety warnings and the source manual. Questions the manuals don't cover get an explicit "not found" instead of a guess.

## Architecture

```
INGEST   Form (PDF upload) → Default Data Loader (PDF) → Recursive text splitter (1000 / 150 overlap)
                           → Gemini embeddings (3072-dim) → Qdrant collection "manuals"

CHAT     Hosted web chat → AI Agent (system prompt: answer only from tool, cite source, refuse if missing)
                         ├─ Gemini chat model (temperature 0.2, retry on fail)
                         ├─ Conversation memory (window)
                         └─ Tool: manuals_search → Qdrant, top 5 chunks (cosine), Gemini embeddings

TELEGRAM Schedule (10 s) → getUpdates with stored offset (long polling, workflow static data)
         → one item per private text message → AI Agent (same tool + store, memory per technician chat_id)
         → reply on Telegram
```

### Telegram interface for technicians in the field
n8n runs self-hosted without a public HTTPS address, so Telegram cannot push webhooks to it. Instead the workflow
**long-polls** `getUpdates` every 10 seconds and keeps the last `update_id` in workflow static data, so each message
is answered exactly once. Every technician gets separate conversation memory (keyed by Telegram `chat_id`). The technician bot is a dedicated bot
(separate from the job-alert bot in Project 01), and its token lives in one node only: replies reuse the same URL with `sendMessage`.

**Debugging note:** the first Telegram version lived in a separate workflow and always answered "not found".
Cause: in this n8n version the in-memory vector store is scoped per workflow, so that workflow searched an empty store.
Fix: ingestion, web chat and Telegram now live in one workflow and share the same store.

### Grounding: quote + section on every answer
Each answer ends with the manual name, the **section number** and a **word-for-word quote** from the retrieved text, so the technician can verify it:

```
1. Move the red lead to the V / Ohm / Hz terminal.
Source: VoltPro DM-300 User Manual, section 5
Quote: If the display shows 'LEAd', a lead is in a current terminal while a voltage function is selected.
```

## Why this is more than "upload a PDF to a chatbot"

- **Shared and always on:** the whole team asks the same assistant; nobody re-uploads documents.
- **Grounded answers:** the agent must call the search tool, answer only from retrieved passages, cite the manual and say so when the answer isn't there.
- **Scales past one document:** retrieval sends only the 5 most relevant chunks to the model, so the library can grow far beyond a chat window.
- **Private:** n8n is self-hosted; documents stay on the machine.

## Evaluation — automated, 26 questions

`evaluation.workflow.json` is a separate n8n workflow: one HTTP call (`/webhook/run-eval`) sends 26 questions to the assistant,
scores every answer in code and returns a report. It runs after every change.

- **22 answer questions** — every expected fact must appear (e.g. `F2` + `11 A` for error E02, `6.3` + `32` for the mA fuse size), including a Hebrew question and a trick question (1500 V DC → must state the 1000 V limit).
- **4 refusal questions** — WiFi, a Bluetooth app, a non-existent error code (E07), the price → must answer "couldn't find".
- **Citation check** — answers must include source, section and a quote.
- **API errors are counted separately** from wrong answers.

Test document: [`sample-docs/VoltPro-DM300-Multimeter-Manual.pdf`](sample-docs/) — a 4-page manual written for this demo (fictional device).

| Run | Score | Answers | Refusals | API errors | What changed |
|-----|-------|---------|----------|-----------|--------------|
| 1 | 20 / 26 | 18 / 22 | 2 / 4 | 5 | baseline, 1 question every 6 s |
| 2 | **25 / 26** | **21 / 22** | **4 / 4** | **0** | 1 question every 20 s (free-tier quota); prompt: copy exact values, never mix procedures |

**What the runs showed**
- Run 1: five of six failures were `429 Too Many Requests` from the Gemini free tier, not wrong answers. Only one real error: the 10 A fuse answer gave the rating but not the size (10 x 38 mm).
- Run 2: the size is now included. One remaining miss (#13, "How do I disable auto power off?") — the fact sits inside a table row of error codes, and retrieval did not surface it. Next fix: index table rows as separate chunks.
- Citations: 19 / 22 answers had source + section + quote; two cited a page instead of a section, one was the miss above.

### Issue found and fixed earlier
The first manual test hit `429 Too Many Requests` on `gemini-flash-latest`. Fix: switched the chat model to `gemini-flash-lite-latest` (higher free quota) and kept retry-on-fail.

## Limitations and next steps

- ~~In-memory vector store is cleared when n8n restarts~~ → **done:** moved to Qdrant (Docker, persistent volume). Ingesting the 4-page manual created 10 chunks.
- Auto-ingest: new PDFs dropped into a Google Drive folder are indexed automatically.
- Index table rows as separate chunks (fixes the one remaining evaluation miss).

## Run it yourself

1. Self-host n8n (Docker) and run Qdrant:
   `docker run -d --name qdrant -p 6333:6333 -v qdrant_data:/qdrant/storage qdrant/qdrant`
   then import `tech-manual-assistant.workflow.json` and create a Qdrant credential (`http://host.docker.internal:6333`).
2. Create a **Google Gemini (PaLM) API** credential and select it on the three Gemini nodes.
3. Publish, open `/form/tech-manual-upload` and upload a PDF.
4. Chat at `/webhook/tech-manual-chat/chat`.
5. Telegram: create a bot with BotFather, put its token in the `Telegram getUpdates` URL (replace `YOUR_BOT_TOKEN`), publish, and message the bot.
