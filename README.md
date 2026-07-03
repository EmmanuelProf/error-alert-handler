# Error Alert Handler

Lightweight error alerting workflow. Receives error payloads from any n8n workflow and forwards a formatted summary to Telegram.

## What it does
- Listens for error webhook calls
- Formats the error payload into a readable message
- Sends alert to the designated Telegram chat

## Stack
n8n, Telegram Bot API, Docker (Render)

## Status
Active — general-purpose error relay used across multiple projects.
