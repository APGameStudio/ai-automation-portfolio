# Tech Manual Assistant — RAG chatbot for field technicians (n8n + Gemini)

Upload equipment manuals (PDF) through a form; technicians then ask questions in a chat and get short, step-by-step answers **taken only from the manuals**, with safety warnings and the source manual. Questions the manuals don't cover get an explicit "not found" instead of a guess.

## Architecture

```
INGEST   Form (PDF upload) → Default Data Loader (PDF) → Recursive text splitter (1000 / 150 overlap)
                           → Gemini embeddings → Vector store (key: "manuals")

CHAT     Hosted chat → AI Agent (system prompt: answer only from tool, cite source, refuse if missing)
                         ├─ Gemini chat model (temperature 0.2, retry on fail)
                         ├─ Conversation memory (window)
                         └─ Tool: manuals_search → same vector store, top 5 chunks, Gemini embeddings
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

**Score: 5 / 5.**

### Issue found and fixed
The first evaluation run hit `429 Too Many Requests` on the Gemini free tier for two questions. Fix: switched the chat model to `gemini-flash-lite-latest` (higher free quota) and kept retry-on-fail (3 tries, 5 s apart). Re-run: 5 / 5.

## Limitations and next steps

- The in-memory vector store is cleared when n8n restarts → next: Qdrant in Docker for persistence.
- Telegram interface for technicians in the field.
- Auto-ingest: new PDFs dropped into a Google Drive folder are indexed automatically.
- Grow the evaluation set to 10+ questions and run it after every change.

## Run it yourself

1. Self-host n8n (Docker) and import `tech-manual-assistant.workflow.json`.
2. Create a **Google Gemini (PaLM) API** credential and select it on the three Gemini nodes.
3. Publish, open `/form/tech-manual-upload` and upload a PDF.
4. Chat at `/webhook/tech-manual-chat/chat`.
