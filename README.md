# Dariush AI Agent

Autonomous AI agent deployed on Telegram — powered by **Claude Code** running in isolated Docker sandboxes with full browser automation capabilities.

## Architecture

```
┌──────────────┐     ┌──────────────────────────────────┐
│   Telegram    │────▶│     OpenClaw Gateway              │
│   Users       │◀────│     (host network, port 18790)    │
└──────────────┘     └──────────┬───────────────────────┘
                                │ spawns per session
                     ┌──────────┴──────────┐
                     │   Sandbox Agent      │   Sandbox Browser
                     │   (2GB RAM, 2 CPU)   │   (Chromium + noVNC)
                     │   Code execution     │   Web automation
                     └──────────┬──────────┘
                                │
                     ┌──────────┴──────────┐
                     │   Corporate Network  │
                     │   CRM 2GIS (10.251.x)│
                     └─────────────────────┘
```

## Key Features

- **Sandboxed Execution** — each session runs in an isolated Docker container with resource limits (2GB RAM / 2 CPU)
- **Browser Automation** — separate Chromium container with Xvfb + noVNC for real-time observation
- **Corporate Network Access** — connects to internal CRM systems via custom DNS and SSL certificates
- **Session Management** — per-channel-peer sessions with 24h auto-reset
- **Full Tool Access** — code execution, file operations, web browsing, all sandboxed

## Tech Stack

- **Framework**: OpenClaw (Claude Code as a Service)
- **LLM**: Claude Sonnet 4.6 (fallback: Haiku 4.5)
- **API**: Anthropic (direct, not OpenRouter)
- **Infrastructure**: Docker, host networking, GPU server
- **Browser**: Chromium + Xvfb + noVNC (~500MB per session)
- **Security**: Per-session container isolation, resource limits, corporate CA certificates

## Deployment

```bash
cd ~/dariush-bot/openclaw/
./deploy.sh
```

### Containers

| Container | Purpose |
|-----------|---------|
| `dariush-openclaw` | Main gateway (port 18790, host network) |
| `openclaw-sbx-agent-*` | Sandbox agent (per session) — executes code/commands |
| `openclaw-sbx-browser-agent-*` | Sandbox browser (per session) — Chromium + noVNC |

## Configuration

| Parameter | Value |
|-----------|-------|
| Model | Claude Sonnet 4.6 (fallback: Haiku 4.5) |
| Telegram | DM open, groups by allowlist |
| Mention triggers | `@dariush`, `дариуш` |
| Sessions | per-channel-peer, reset after 24h idle |
| Permissions | All tools allowed (`"allow": ["*"]`) |

## Security Model

The agent has `"allow": ["*"]` — it can execute any code. Isolation protects:
- Each session = separate Docker container
- Resource limits prevent GPU machine resource exhaustion
- Workspace is shared (rw) but sessions are isolated
- Corporate CA certificates installed for self-signed SSL internal sites

## License

MIT
