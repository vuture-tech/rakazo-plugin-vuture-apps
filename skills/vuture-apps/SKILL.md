---
name: vuture-apps
description: Use vuture.tech workspace apps through Dispatch. Use when the user asks about Knowledge Vault, Content, available apps, or anything that lives behind apps.agents.vuture.tech.
---

1. If Dispatch is not connected, ask the user to install **vuture.tech apps** from Integrations (or **From GitHub**) and complete **Connect OAuth** under Manage MCP servers.
2. Prefer `list_apps` (or the Dispatch tool that lists workspace apps) before guessing which app owns a task.
3. Route work with `ask_app` / `open_app` (or equivalent Dispatch tools) instead of calling per-app MCP URLs directly.
4. Answers and data are scoped to whoever signed in; never assume another colleague's vault or org data is visible.