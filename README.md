# vuture.tech apps (Rakazo plugin)

Rakazo plugin for the **Dispatch** MCP gateway at `https://apps.agents.vuture.tech/dispatch/mcp`. No secrets in git.

## Install

1. **Integrations → + → From GitHub** → `https://github.com/vuture-tech/rakazo-plugin-vuture-apps`
2. **Preview → Connect**
3. **Authentication (required on agents-01 today):** open `https://apps.agents.vuture.tech/dispatch/mcp/connect`, generate a **static token**, paste it under **Manage MCP servers → dispatch → Advanced → Access token**.
4. Optional: **Add skills** / **Use in this bot** for your agents.

**Connect OAuth** in Rakazo is not working yet against this Dispatch build (Rakazo v0.16.0 rejects Dispatch OAuth discovery metadata). Use the token path above until vuture-apps ships a metadata fix.

## Operators

Full rollout, marketplace submit, and troubleshooting: [vuture-tech/vuture_tech_ai `bot/rakazo/deploy/marketplace-vuture-apps.md`](https://github.com/vuture-tech/vuture_tech_ai/blob/main/bot/rakazo/deploy/marketplace-vuture-apps.md).