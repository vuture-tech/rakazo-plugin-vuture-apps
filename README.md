# vuture.tech apps (Rakazo plugin)

One-click install in Rakazo for the **Dispatch** MCP gateway on `apps.agents.vuture.tech`. Each person still signs in with their own account (OAuth); the plugin only ships the URL and an optional skill—no secrets in git.

## Install

1. In Rakazo: **Integrations → + → From GitHub**.
2. Paste `https://github.com/vuture-tech/rakazo-plugin-vuture-apps`.
3. **Preview → Connect**.
4. Under **Manage MCP servers**, open the Dispatch server and click **Connect OAuth** / **Sign in** (Keycloak + Dispatch consent).

## Marketplace on `rakazo.agents.vuture.tech`

An admin approves this repository at `/admin/plugins` so it appears as **vuture.tech apps** in Integrations for everyone on the instance. Each colleague still completes **Connect OAuth** after install.

## Authentication

Dispatch supports MCP OAuth with dynamic client registration. Leave OAuth client ID and secret empty in Rakazo; use **Connect OAuth** after install.

Fallback: bearer token from `https://apps.agents.vuture.tech/dispatch/mcp/connect` → edit the installed server → **Advanced**.