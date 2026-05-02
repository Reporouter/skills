---
name: groq-google-workspace-connectors
description: Connect Groq remote MCP to Gmail, Google Drive, and Google Calendar using Google OAuth tokens. Use when routing chat requests to Google Workspace tools or building connector setup and diagnostics screens.
---

# Groq Google Workspace Connectors

Use this skill when a project needs Groq remote MCP connectors for Gmail, Drive, or Calendar.

## What This Skill Covers

- Google OAuth token acquisition
- Groq Responses API tool calls
- Gmail, Drive, and Calendar connector configuration
- connector diagnostics and readiness states

## Connector IDs

Use these connector IDs:

- `connector_gmail`
- `connector_googledrive`
- `connector_googlecalendar`

## Required Inputs

You need:

- a Groq API key
- a Google access token for the signed-in user
- the correct Google scopes

Typical scopes:

- Gmail: `https://www.googleapis.com/auth/gmail.readonly`
- Drive: `https://www.googleapis.com/auth/drive.readonly`
- Calendar: `https://www.googleapis.com/auth/calendar.events`

## Request Pattern

Use Groq Responses API with a tool payload shaped like:

- `type: "mcp"`
- `connector_id`
- `server_label`
- `authorization`
- `require_approval`

Only attach the connector needed for the current request.

## Frontend Pattern

For prototypes:

1. sign the user in with Google
2. store the access token in session or local state
3. pass the token to a dedicated Groq connector helper

For production:

1. exchange/store tokens server-side
2. call Groq from a backend route
3. keep access tokens out of the browser whenever possible

## Diagnostics Pattern

Track connector status per connector:

- `not_connected`
- `missing_scope`
- `api_disabled`
- `expired_token`
- `unauthorized`
- `ready`
- `unknown_error`

Each diagnostic should include:

- status
- short title
- actionable detail
- last checked timestamp

## UX Guidance

Show a connectors view with one card per connector:

- name
- summary
- scope
- auth status
- last successful check

When chat routes to Google, surface connector errors clearly instead of showing a generic model failure.

## Common Failure Cases

- Google API not enabled in the Cloud project
- OAuth scope missing
- access token expired
- connector called without authorization

Translate those into app-level diagnostics.

## Good Defaults

- use a dedicated connector model env var, for example `VITE_GROQ_CONNECTOR_MODEL`
- keep connector calls in a helper like `createGroqConnectorResponse(...)`
- persist minimal Google session state only if necessary

## Pairing

This skill pairs well with:

- `groq-chat-audio`
- `github-groq-router`
