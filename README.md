# PlyoMetricAI: Gemini CLI extension

Ask about your vertical jump: measured jumps, your trend and PR, your training plan and log.

Ask Gemini CLI about your own [PlyoMetricAI](https://mcp.adelyons.com/plyometricai) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/plyometricai
```

## Connect

1. In the PlyoMetricAI app, open **Settings → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth plyometricai`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `list_jumps`, `jump_trend`, `personal_best`, `plan_progress`, `training_log`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/plyometricai/mcp`.
Step-by-step setup: https://mcp.adelyons.com/plyometricai#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
