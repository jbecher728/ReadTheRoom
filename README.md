# ReadTheRoom
An honest, AI-powered breakdown of any chat, plus exactly what to say next. 1) Upload your chat. 2) Get the honest read. 3) Know your next move.

ReadTheRoom turns screenshots of any chat into an honest, no-paywall report: who's carrying the conversation, who reaches out first, how the energy has shifted, and a clear verdict to escalate, hold steady, or walk away, with ready-to-send replies. Bring your own Claude, ChatGPT, Grok or Gemini key. Your chats stay private.

## What it does
- **Starts with what's going on**: Dating, Friends, Family, Work or Other tabs. Dating asks where you are ("already talking" or "haven't texted yet") and which mess you're fixing (dry chat, left on read, the "haha" loop, asking them out, the ghost, the 2am text…).
- **Three ways to share a chat**, per app (WhatsApp, iMessage, Text messages, Instagram, Messenger, Hinge, Tinder, Bumble, Snapchat, Telegram, Discord): screenshots, a screen recording (turned into frames on your device, about as many as you'd screenshot), or an export file read entirely on your device with no AI (WhatsApp TXT/ZIP, Instagram/Messenger JSON from Meta, Telegram JSON). Each has iPhone/Android step-by-step guides.
- **Openers from a dating profile**: for someone you haven't texted yet, screenshot their profile and get openers written from what's on it. Looks are never rated.
- **Who's who**: rename nicknames to real first names and tap which one is you.
- **Reads screenshots** of a chat. Each screenshot is transcribed by your AI, then ReadTheRoom stitches them into one continuous thread:
  - matches overlapping messages between screenshots (fuzzy text matching, sender, per-message times, and date separators like "Tuesday, Oct 20"),
  - removes the repeated messages and keeps the fullest copy of any message cut off at the screen edge,
  - skips duplicate screenshots,
  - works out the right order even if you upload them newest-first or shuffled, using the overlaps and the dates,
  - marks any spot where two screenshots don't connect, so you know messages may be missing.
- **Lets you check the transcript**: rename the contact, swap sides, delete misread lines.
- **Stats** (computed locally): day-by-day heatmap, message counts, share of voice, who starts conversations, unanswered conversations, record day, streak, longest silence, effort (words/message, questions, reply times), longest messages, first/last messages, top words and emojis.
- **Full report**, never locked: a specific title, the core dynamic, 4–6 themed sections quoting real messages, Hall of Fame moments, green/yellow/red signals, a timeline of how things shifted, and "what nobody loves you enough to tell you".
- **What are they after?** (every chat except family): estimates how likely it is they have real romantic interest, are mainly after something physical, or see it as friendship (or just professional, for work chats), with evidence from the chat and an honest way to find out for sure. In group chats (except family groups), a **Sparks in the group** card flags any member showing real romantic or flirty interest in you.
- **Group chats**: a breakdown of every participant (their role, how they engage with you, how close they seem to you, a real quote), your place in the group (core, regular, on the edge or outside looking in) with how to move closer, plus "who answers you first" stats. Practice chat lets you pick which group member to rehearse with.
- **Your next move**: a verdict (escalate / hold steady / walk away, or lean in / keep as is / step back for non-romantic chats) with confidence, plus ready-to-copy messages for every path, do's and don'ts, and how to read their reply.
- **Ask about this chat**: follow-up questions and message rewrites.
- **Dating playbook** (romantic chats): write your own principles, from a course, coach or your own rules, and each report adds a section that checks the chat against them (following it / partly / not yet), with a next step for each. Starter notes are included.
- **Free course: Read The Room 101**: 9 short, original lessons (reading interest, matching effort, texting to real plans, handling flakes, confident invites, saying what you want, walking away, reading people in person, moving on), with examples, a "try this" for each, and progress tracking. Romantic reports recommend the 2–3 lessons that fit your situation.
- **Course test**: 18 scenario questions drawn from the lessons, with instant explanations, a score, a by-lesson breakdown and a "How to get to 100%" list showing what to change and which lesson to review. Best score is saved.
- **Practice chat**: rehearse a conversation with an AI that imitates the other person's texting style and likely interest, based on the uploaded chat. After each reply it notes how they probably took your message, and "Suggest replies" offers three honest options. Clearly labelled as a best guess: the real person may answer very differently.
- **New metrics**: where they left it, date range, conversations started (counts), pattern flags (texts in a row, dry replies, the "haha" loop, late-night texting, vague plans, left on read, slow replies) and a habits table.
- **Text this next**: the top recommended message, ready to copy, at the top of every report.
- **Download a PDF** of any report: every section, the verdict, all three paths with their ready-to-send messages, do's and don'ts, your follow-up Q&A, and the stats.
- **History**: chats and reports are saved in your browser; re-run for a fresh report or add a newer recording later.

## Supported AI providers (bring your own key)
| Provider | Cost | Reads screenshots | Default model | Get a key |
|---|---|---|---|---|
| OpenRouter | free models + paid | yes | `openrouter/free` | openrouter.ai/keys |
| Mistral | free mode | yes | `mistral-small-latest` | console.mistral.ai/api-keys |
| Gemini (Google) | free tier | yes | `gemini-flash-latest` | aistudio.google.com/apikey |
| Cloudflare Workers AI | free daily allowance | yes | `@cf/meta/llama-4-scout-17b-16e-instruct` | dash.cloudflare.com (token + Account ID) |
| Groq | free tier | no (export files only) | `openai/gpt-oss-120b` | console.groq.com/keys |
| Ollama | free, on your own computer | yes (vision models) | `qwen2.5vl` | ollama.com/download |
| Claude (Anthropic) | paid | yes | `claude-sonnet-5-5` | console.anthropic.com |
| ChatGPT (OpenAI) | paid | yes | `gpt-6.1-sol` | platform.openai.com |
| Grok (xAI) | paid | yes | `grok-4.7` | console.x.ai |
| Other OpenAI-compatible | varies | depends | your choice | e.g. Together, SambaNova |

**Backup AI:** set a second provider in settings. ReadTheRoom switches to it automatically when the main one is busy, out of free requests, or can't read images.

Tap **Load** in settings to list the models your key can use. Free tiers may use what you send for training, so check each provider's policy.

## Run it
It's one file, `index.html`, with no build step and no server.

- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root. Your app will be at `https://jbecher728.github.io/ReadTheRoom/`.
- **Locally:** open `index.html` in Chrome or Edge.

## Privacy
- No servers, accounts, cookies, analytics or tracking. See the in-app **Privacy & Terms** page.
- Screenshots, frames and transcripts go only to the AI provider you pick, straight from your browser. Export files and recordings are opened on your device.
- Your API key and saved chats live in your browser's local storage. Use Backup to keep a copy.

## Tips for a good read
- Scroll about half a screen between screenshots so each one overlaps the last by a few messages.
- Make sure date separators show up as you go, so the timeline and stats work.
- Select all the screenshots at once. Order doesn't matter.
- Add context the chat doesn't show (dates you've been on, how you met) on the last step.
