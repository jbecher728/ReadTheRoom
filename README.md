# ReadTheRoom
An honest, AI-powered breakdown of any chat, plus exactly what to say next. 1) Upload your chat. 2) Get the honest read. 3) Know your next move.

ReadTheRoom turns screenshots or a screen recording of any chat into an honest, no-paywall report: who's carrying the conversation, who reaches out first, how the energy has shifted, and a clear verdict to escalate, hold steady, or walk away, with ready-to-send replies. Bring your own Claude, ChatGPT, Grok or Gemini key. Your chats stay private.

## What it does
- **Reads a screen recording** of a chat: pulls keyframes in the browser by tracking the scroll, then has your AI transcribe them and stitches the overlapping frames back into one ordered transcript. Scrolling up or down both work.
- **Also takes screenshots** or a WhatsApp “Export chat” `.txt` (no AI needed to read the export).
- **Lets you check the transcript**: rename the contact, swap sides, delete misread lines.
- **Stats** (computed locally): day-by-day heatmap, message counts, share of voice, who starts conversations, unanswered conversations, record day, streak, longest silence, effort (words/message, questions, reply times), longest messages, first/last messages, top words and emojis.
- **Full report**, never locked: a specific title, the core dynamic, 4–6 themed sections quoting real messages, Hall of Fame moments, green/yellow/red signals, a timeline of how things shifted, and "what nobody loves you enough to tell you".
- **Your next move**: a verdict (escalate / hold steady / walk away, or lean in / keep as is / step back for non-romantic chats) with confidence, plus ready-to-copy messages for every path, do's and don'ts, and how to read their reply.
- **Ask about this chat**: follow-up questions and message rewrites.
- **History**: chats and reports are saved in your browser; re-run for a fresh report or add a newer recording later.

## Supported AI providers (bring your own key)
| Provider | Default model | Get a key |
|---|---|---|
| Claude (Anthropic) | `claude-sonnet-5-5` | console.anthropic.com |
| ChatGPT (OpenAI) | `gpt-6.1-sol` | platform.openai.com |
| Grok (xAI) | `grok-4.7` | console.x.ai |
| Gemini (Google) | `gemini-flash-latest` | aistudio.google.com |
| OpenRouter | any vision model | openrouter.ai/keys |
| Any OpenAI-compatible API | your choice | e.g. Groq, Together, local Ollama |

Tap **Load** in settings to list the models your key can use. Recordings and screenshots need a model that can read images.

## Run it
It's one file, `index.html`, with no build step and no server.

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root. Your app will be at `https://jbecher728.github.io/ReadTheRoom/`.
- **Locally:** open `index.html` in Chrome or Edge.

## Privacy
- Videos are processed in your browser. Only still frames and the transcript go to the AI provider you pick, straight from your browser.
- Your API key and saved chats live in your browser's local storage. Nothing is sent anywhere else.
- Untick "Remember my key" in settings to keep the key only for the current session.

## Tips for a good read
- Record yourself scrolling slowly and steadily through the chat. 20–90 seconds is ideal.
- Make sure the date separators are visible as you scroll, so the timeline and stats work.
- Add context the chat doesn't show (dates you've been on, how you met) on the last step.
