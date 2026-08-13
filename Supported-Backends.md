# Supported Backends

qwen-audio-agent connects to coding agents through ACP stdio. Verified backends:

| Backend | Adapter |
|---|---|
| Claude Code | claude-code-acp |
| Codex CLI | codex-acp |
| OpenCode | opencode-acp |
| OpenClaw | built-in gateway |
| Qoder | built-in |
| Hermes | built-in |
| Kimi CLI | built-in |
| CodeBuddy | built-in |
| qwen-code | built-in |
| DeepSeek Harness (experimental) | dsh + dsh-acp-demo adapter |

Any ACP-capable agent can be added. Run `qwenaudio config` to pick your backend.
