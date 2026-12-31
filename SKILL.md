---
name: connector-setup
description: "Find and add a connector (MCP integration) for a job the agent cannot do with its current tools: browse the add-on catalogue, recommend what fits, request authorisation, and check the connection. Use when the owner says 'connect X', 'add a connector for Y', 'can you reach my Zoho / Slack / Drive', or when a task needs a service that is not connected."
---

# Connector setup

A connector is an MCP integration (Gmail, Google Sheets, Zoho Bigin, HubSpot, Slack, Canva …). The agent can only call one after the owner has enabled and authorised it.

## The procedure

1. **Check what is already connected.** Read the integrations list in the runtime context. A service marked "not authorized" needs authorisation; one not listed at all needs to be found.
2. **Search the add-on catalogue** with `browse_addons` (kind `mcp`), using the job's words — e.g. "project management", "team chat", "document store".
3. **Recommend only what fits.** Call `recommend_addons` with the ids from that same search (best first, one short reason addressed to the owner, up to three). The owner enables it; the agent cannot.
4. **After the owner enables it**, authorise it with `request_authorization(integration="<slug>")`. If the reply gives an `auth_url`, show it as a markdown link — never paste the raw URL or the tool's JSON.
5. **Verify the connection** before promising anything: do one small read (a list, a search) and check it returns real data. "Connected" in the context is not proof that a call works.
6. **Then do the job.** Keep the owner's data in their own account; never copy credentials anywhere.

## When nothing fits

Say so plainly — "there is nothing available for this in the catalogue" — and name the manual route: the owner posts or exports it himself, or the data comes from a sheet the agent can already read. Never suggest a paid tool unless the owner asked for one, and never invent a connector that does not exist.

## Rules

- A connector writes to the owner's accounts. Sending, posting, deleting or paying needs the owner's explicit yes for that exact action.
- Prefer the service the owner already uses (Zoho Bigin, Google Workspace, Canva) over adding a second tool for the same job.
- If a search finds nothing, try one different wording, then stop and report.
