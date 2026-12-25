---
name: boxfor-deploy
description: Deploy full-stack Python, Node.js, SQLite, Docker, or GitHub applications and 16 open-source tools to isolated Ubuntu 24.04 Linux VMs with live public HTTPS and WebSocket URLs in seconds without signup or API keys.
---

# Boxfor Deploy

Guides Claude through packaging, deploying, verifying, and handing off full-stack web applications, persistent SQLite backends, Remote MCP servers, and self-hosted open-source tools onto isolated Ubuntu 24.04 Linux virtual machines with automatic public HTTPS and WebSocket TLS.

## When to Use This Skill

- A user asks Claude to build and put a live web app, client staging portal, webhook receiver, or API online immediately without cloud account credentials.
- A project uses persistent SQLite databases, background workers, or WebSockets that fail on static hosts or time out on serverless functions.
- A team wants to self-host a custom Remote MCP server over HTTPS or spin up pre-verified open-source tools (n8n, PocketBase, Gitea, Memos, Uptime Kuma, Meilisearch) in one step.

## What This Skill Does

1. **Pre-Flight Readiness Check**: Ensures HTTP and WebSocket servers bind to `0.0.0.0` (rather than loopback `127.0.0.1`) and store durable SQLite databases or uploads inside `/data`.
2. **Single-Call Zero-Auth Deployment**: Packages the workspace (excluding `.git`, `node_modules`, `.venv`, and `.env` secrets) and deploys via `POST https://boxfor.ai/api/v1/drop` or the `boxfor` MCP server (`npx -y boxfor mcp`).
3. **Automated Health Verification & Self-Repair**: Checks `deployment_state == "live"` and inspects `startup_log_tail` to repair missing imports or port mismatches in place using the returned `api_key`.
4. **Safe Human Ownership Handoff**: Saves `.boxfor-claim.json` with `0600` permissions locally (excluded from git) and relays both the live `https://<slug>.boxfor.ai` URL and the private `claim_url` so the user can download `.tar.gz` backups, set an expiry reminder, or upgrade to a 24/7 KVM VM with Custom Domain HTTPS.

## How to Use

### Basic Usage

```
Build a FastAPI + SQLite client order tracker and deploy it to a live public HTTPS URL using boxfor-deploy so I can share it with my team right now.
```

### Advanced Usage

```
Deploy my current Next.js and WebSocket directory to https://acme-staging.boxfor.ai using boxfor-deploy, verify the health endpoint returns HTTP 200, and give me the private claim link so I can bind portal.acme.com.
```

## Example

**User**: "Put this Flask webhook receiver online with persistent SQLite storage so Stripe can post test events to it after I close my laptop."

**Output**:
```
Deployed and verified live (HTTP 200):
- Public Webhook URL: https://stripe-hook-demo.boxfor.ai/webhook
- Persistent SQLite DB: /data/events.db (mounted on NVMe, non-sleeping for 72h free)
- Save / Download Backup / Keep Online 24/7: https://boxfor.ai/claim/<private-token>
(Credentials saved locally to .boxfor-claim.json with chmod 0600 and added to .gitignore.)
```

**Inspired by:** [boxfor.ai Open-Source MCP & Deployment Spec](https://github.com/boxforai/boxfor)

## Tips

- Always bind web servers to `0.0.0.0:$PORT` instead of `localhost` so the Edge TLS proxy can reach the guest VM port.
- Never commit `.boxfor-claim.json` to a public repository; pass `Authorization: Bearer <api_key>` to update the same live URL in place.
- Use `POST https://boxfor.ai/apps/<app_id>/deploy` (e.g., `n8n`, `pocketbase`, `uptime-kuma`, `gitea`, `memos`) when a user needs pre-verified self-hosted software instead of custom code.

## Common Use Cases

- Shipping live full-stack client staging portals and MVPs directly from Claude Code without setting up AWS IAM or Docker registries.
- Hosting private team Streamable-HTTP Remote MCP servers over Let's Encrypt HTTPS for Claude Web and mobile connectors.
- Running 24/7 webhook listeners, Telegram/Slack bots, and n8n automation workflows that cannot tolerate 15-minute serverless idle sleep.
