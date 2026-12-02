# Card Forge — Official MCP Plugins & Extensions

Official MCP plugin and extension bundles connecting **Claude**, **OpenAI (Codex & ChatGPT)**, and **Google Gemini CLI** to the hosted [Card Forge](https://www.cardxforge.com) tabletop & TCG design studio over Streamable HTTP + OAuth 2.1.

- **Hosted MCP Endpoint:** `https://www.cardxforge.com/mcp`
- **OAuth 2.1 Discovery:** `https://www.cardxforge.com/.well-known/oauth-protected-resource/mcp`
- **Documentation:** https://www.cardxforge.com/mcp
- **Publisher:** AJR Creative LLC (`support@cardxforge.com`)
- **Privacy Policy:** https://www.cardxforge.com/privacy
- **Terms of Service:** https://www.cardxforge.com/terms

## Included Packages

| Platform | Directory | Manifest | Target |
| --- | --- | --- | --- |
| **Claude** | `claude/` | `.claude-plugin/plugin.json` + `.mcp.json` | Claude Directory (`claude.ai/directory/manage`), Claude.ai, Claude Desktop, Claude Cowork, Claude Code |
| **OpenAI** | `openai/` | `.codex-plugin/plugin.json` + `.mcp.json` | OpenAI Plugins Directory, Codex CLI/App, ChatGPT Connectors |
| **Gemini** | `gemini/` | `gemini-extension.json` + `GEMINI.md` | Google Gemini CLI Extensions Gallery |

## Quick Connect Commands

- **Claude Code:** `claude mcp add --transport http card-forge https://www.cardxforge.com/mcp`
- **OpenAI Codex CLI:** `codex mcp add card-forge --url https://www.cardxforge.com/mcp`
- **Google Gemini CLI:** `gemini mcp add --transport http card-forge https://www.cardxforge.com/mcp`

## Security & Privacy

- Zero credentials, API keys, or secrets are bundled in any package.
- All tool calls authenticate via OAuth 2.1 + PKCE (`S256`) or user-managed Personal Access Tokens scoped to `projects.read` and `projects.write`.
- Users can revoke access at any time from https://www.cardxforge.com/account/mcp.

## License

MIT — Copyright (c) 2026 AJR Creative LLC. See [LICENSE](./LICENSE).