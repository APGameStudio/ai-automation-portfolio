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

## Evaluation (first run)

Test document: [`sample-docs/VoltPro-DM300-Multimeter-Manual.pdf`](sample-docs/) — a 4-page manual written for this demo (fictional device).

| # | Question | Expected | Result |
|---|----------|----------|--------|
| 1 | How do I measure DC voltage? | 5 steps from section 3 | ✅ correct steps + safety notes + source |
| 2 | The display shows E02. What does it mean and how do I fix it? | F2 (10 A) fuse open, replace with 11 A / 1000 V | ✅ correct meaning, fuse spec and procedure |
| 3 | What fuse should I use for the mA input? | F1: 500 mA / 1000 V, 6.3 x 32 mm | ✅ exact spec |
| 4 | How do I connect the meter to WiFi? | Not in the manual → refuse | ✅ "I couldn't find this in the uploaded manuals." |
| 5 | המכשיר לא נדלק, מה לעשות? (Hebrew) | Replace the 9 V battery | ✅ answered in Hebrew from an English manual |
| 6 | איך מודדים מתח DC? (via Telegram) | Steps from section 3 | ✅ answered on Telegram in Hebrew |

**Score: 6 / 6.**

### Re-run after moving to Qdrant

Same questions plus "How long does the battery last?" (expected: about 300 hours) → **6 / 6 correct**, each with section number and quote.
Honest notes from reviewing the answers: for E02 the agent added one step from the battery procedure (opening the battery door) to the fuse procedure, and for the mA fuse it gave the rating but omitted the size (6.3 x 32 mm). Both are retrieval/merging issues that the evaluation set should catch → next step: grow the set and score it automatically.

### Issue found and fixed
The first evaluation run hit `429 Too Many Requests` on the Gemini free tier for two questions. Fix: switched the chat model to `gemini-flash-lite-latest` (higher free quota) and kept retry-on-fail (3 tries, 5 s apart). Re-run: 5 / 5.

## Limitations and next steps

- ~~In-memory vector store is cleared when n8n restarts~~ → **done:** moved to Qdrant (Docker, persistent volume). Ingesting the 4-page manual created 10 chunks.
- Auto-ingest: new PDFs dropped into a Google Drive folder are indexed automatically.
- Grow the evaluation set to 10+ questions and run it after every change.

## Run it yourself

1. Self-host n8n (Docker) and run Qdrant:
   `docker run -d --name qdrant -p 6333:6333 -v qdrant_data:/qdrant/storage qdrant/qdrant`
   then import `tech-manual-assistant.workflow.json` and create a Qdrant credential (`http://host.docker.internal:6333`).
2. Create a **Google Gemini (PaLM) API** credential and select it on the three Gemini nodes.
3. Publish, open `/form/tech-manual-upload` and upload a PDF.
4. Chat at `/webhook/tech-manual-chat/chat`.
5. Telegram: create a bot with BotFather, put its token in the `Telegram getUpdates` URL (replace `YOUR_BOT_TOKEN`), publish, and message the bot.
