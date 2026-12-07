# PlyoMetricAI

The `plyometricai` MCP server (https://mcp.adelyons.com/plyometricai/mcp) reads the user's own PlyoMetricAI data, read-only:
Ask about your vertical jump: measured jumps, your trend and PR, your training plan and log.
Use its tools (`list_jumps`, `jump_trend`, `personal_best`, `plan_progress`, `training_log`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the PlyoMetricAI app (Settings → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/plyometricai.
