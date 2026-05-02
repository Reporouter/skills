---
name: github-groq-router
description: Route user requests across GitHub project data, Groq chat, and Groq Google Workspace connectors. Use when building a lightweight intent classifier and dispatcher instead of a full agent framework.
---

# GitHub Groq Router

Use this skill when a project needs one chat surface that can answer from:

- GitHub project and repository data
- Groq general chat
- Gmail, Drive, or Calendar via Groq connectors

## Router Goal

Minimize latency and cost by classifying intent first, then calling only the narrow backend needed.

## Recommended Intents

Use a small fixed set:

- `repo`
- `issue`
- `email`
- `file`
- `event`
- `mixed`
- `general`

## Preferred Architecture

1. classifier step
2. dispatcher step
3. UI rendering step

### 1. Classifier Step

Use a very small model and return strict JSON:

```json
{
  "intent": "issue",
  "confidence": 0.92
}
```

Keep the classifier prompt short and deterministic.

### 2. Dispatcher Step

Route by intent:

- `repo` and `issue`: use GitHub-derived app data first
- `email`: Gmail connector
- `file`: Drive connector
- `event`: Calendar connector
- `general`: standard Groq chat
- `mixed`: broader Groq chat or a coordinator path

Do not attach all tools to every request.

### 3. UI Rendering Step

Render source and intent badges on assistant messages, for example:

- `GitHub`
- `Google`
- `Groq`

If the payload is JSON, render it with a structured JSON viewer rather than dumping raw text.

## Why Avoid Heavy Frameworks First

Prefer this small router before LangChain or similar frameworks when:

- the intents are narrow
- the routing rules are simple
- the data sources are already known

Only move to a larger framework if the flow becomes deeply stateful or multi-agent.

## Suggested Function Set

- `classifyIntent(...)`
- `createGroqChatCompletion(...)`
- `createGroqConnectorResponse(...)`
- `dispatchByIntent(...)`

Keep routing code close to the chat surface so the mapping stays obvious.

## Logging

Track lightweight audit entries for:

- classifier result
- selected backend
- connector failures
- retries

This is enough for most internal dashboards.

## Good Defaults

- use GitHub data already in memory before making extra API calls
- use connector tools only when the user intent needs them
- keep fallback behavior explicit when auth or scopes are missing

## Pairing

This skill assumes or benefits from:

- `github-projects-graphql`
- `groq-chat-audio`
- `groq-google-workspace-connectors`
