---
name: groq-chat-audio
description: Build Groq-powered chat, text-to-speech, and speech-to-text flows in web apps or small services. Use when adding Groq chat completions, browser audio transcription, assistant voice playback, or related env/config wiring.
---

# Groq Chat Audio

Use this skill when a project needs Groq chat plus optional TTS or STT.

## What This Skill Covers

- text chat via Groq
- browser-friendly TTS requests
- browser-friendly STT uploads
- env var wiring
- basic routing and error handling

## Default Pattern

1. Create a small API helper module dedicated to Groq.
2. Keep chat, speech, and transcription as separate functions.
3. In frontend-only prototypes, use `fetch` directly.
4. In production, move Groq calls behind a backend proxy.

## Recommended Module Shape

Create a module with:

- `createGroqChatCompletion(...)`
- `createGroqSpeech(...)`
- `transcribeGroqAudio(...)`
- `getGroqApiKey()` or backend auth equivalent

Keep request/response types near the helper functions.

## Chat Pattern

Use:

- endpoint: `/openai/v1/chat/completions`
- typed messages: `system | user | assistant`
- explicit `model`
- modest `temperature`

Return only the trimmed assistant content. Raise explicit errors for:

- missing API key
- HTTP failures
- empty assistant output

## TTS Pattern

Use:

- endpoint: `/openai/v1/audio/speech`
- request body with `model`, `voice`, `input`, `response_format`

Before sending text, normalize whitespace and optionally prepend short delivery cues in parentheses, for example:

`(speak casually) Hello there`

Keep those cues short. Treat them as style hints, not full prompt engineering.

Return a `Blob` in browser apps.

## STT Pattern

Use:

- endpoint: `/openai/v1/audio/transcriptions`
- `FormData`
- `file`, `model`, `language`, `temperature`, `response_format`

In browser apps:

1. capture audio with `MediaRecorder`
2. upload chunks or final blobs
3. merge transcript text in UI state

## UI Guidance

- show independent loading states for chat, TTS, and STT
- store the last speech/transcription error separately from chat errors
- allow replaying generated audio per assistant message
- do not block text chat while audio work is happening

## Security Guidance

- frontend-only API keys are acceptable only for prototypes
- for real deployments, proxy Groq requests through a backend
- never commit live keys to `.env.example`

## Good Defaults

- keep the Groq helper isolated under `src/lib/` or `lib/`
- use env vars such as:
  - `VITE_GROQ_API_KEY`
  - `VITE_GROQ_MODEL`
  - `VITE_GROQ_SPEECH_MODEL`
  - `VITE_GROQ_SPEECH_VOICE`
  - `VITE_GROQ_TRANSCRIPTION_MODEL`

## When Extending

If the app also needs tool routing or Google Workspace connectors, pair this skill with:

- `groq-google-workspace-connectors`
- `github-groq-router`
