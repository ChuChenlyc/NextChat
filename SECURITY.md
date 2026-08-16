# Security Policy

## Supported Versions

We release updates regularly. Please ensure you are running the latest version before reporting a vulnerability.

| Version | Supported          |
| ------- | ------------------ |
| Latest  | :white_check_mark: |
| Older   | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, use GitHub's private vulnerability reporting:

1. Go to the **Security** tab of this repository
2. Click **Report a vulnerability**
3. Fill in the details and submit

We will acknowledge receipt within 72 hours and provide a status update within 7 days.

## Scope

This project is a client-side AI chat application (Next.js + Tauri). Security-relevant areas include:

- **API key handling**: User-provided keys (OpenAI, Google, Anthropic, etc.) are stored locally in the browser (IndexedDB via `idb-keyval`) and sent only to the configured API endpoints
- **Local data storage**: Conversations, prompts, and settings persist in the browser; no server-side database by default
- **MCP (Model Context Protocol)**: When `ENABLE_MCP=true`, the app loads `app/mcp/mcp_config.json` and communicates with local MCP servers
- **Docker deployment**: The Dockerfile accepts `OPENAI_API_KEY`, `GOOGLE_API_KEY`, `CODE`, `PROXY_URL`, `ENABLE_MCP` as environment variables; ensure these are set securely in your orchestration
- **Proxy support**: Optional `PROXY_URL` with `proxychains-ng` for outbound requests

## Out of Scope

- Upstream LLM provider APIs (OpenAI, Google, Anthropic, etc.)
- User's own infrastructure (reverse proxies, VPNs, self-hosted models via LocalAI/RWKV-Runner)
- Browser or OS level vulnerabilities

## Disclosure Timeline

- Day 0: Private report received
- Day 3: Acknowledgment
- Day 7: Initial assessment
- Day 30: Target fix for critical issues
- Day 90: Public disclosure coordination (if fix available)

We credit reporters in release notes unless anonymity is requested.
