# mstore-ima — Codex Plugin for IMA Notes & Knowledge Base

A **Codex plugin** that turns Codex into an IMA workspace: a unified `mstore-ima` skill covering both **notes** (search, browse, create, append, insert images) and **knowledge base** (upload files, add web pages, search, browse, read originals). All IMA OpenAPI calls are routed through the bundled `ima_api.cjs` script against the official endpoint `https://ima.qq.com`.

## Basic Information

| Item | Value |
|---|---|
| Identifier (`name`) | `mstore-ima` |
| Type | Codex plugin (skill + MCP) |
| Manifest | `plugin.json` (portable Agent Plugins entry point; OpenAI settings under `extensions.com.openai`), with `.codex-plugin/plugin.json` as compatibility fallback |
| MCP declaration | `mcp.json` (portable, `mskit-mcp-ima` → `http://localhost/mcp`), with `.mcp.json` as compatibility fallback |
| SessionStart hook | `hooks/hooks.json` → `hooks/scripts/session-context.js` injects IMA workflow and credential rules |
| Host | OpenAI Codex (plugins / custom agents) |
| Version | 1.1.11 |
| Author | Ms&Kit <muyomuku@outlook.com> |
| License | MIT |

## Directory Structure

```
mstore-ima/
├── plugin.json                       # portable manifest (identity + OpenAI settings)
├── mcp.json                          # portable MCP declaration (mskit-mcp-ima)
├── .codex-plugin/plugin.json         # compatibility fallback manifest
├── .mcp.json                         # compatibility fallback MCP declaration
├── hooks/
│   ├── hooks.json                    # SessionStart hook definition
│   ├── references/session-context.md # injected IMA context
│   └── scripts/session-context.js    # prints context to stdout
├── skills/
│   └── mstore-ima/
│       ├── SKILL.md                  # entry: routing, credentials, API template
│       ├── ima_api.cjs               # unified IMA OpenAPI request helper
│       ├── meta.json                 # version + required binaries
│       ├── notes/
│       │   ├── SKILL.md              # notes module
│       │   ├── references/api.md
│       │   └── scripts/note-images.cjs
│       └── knowledge-base/
│           ├── SKILL.md              # knowledge-base module
│           ├── references/api.md
│           └── scripts/
│               ├── cos-upload.cjs
│               └── preflight-check.cjs
├── LICENSE
└── README.md
```

## Credentials (hard rule)

IMA `clientId` / `apiKey` are read **only** from the LQHD workbench MCP `mskit-mcp-ima`, AppData key `ima-settings`, via the `get-app-data` tool. Never from local files (`~/.config/ima/`) and never from environment variables. Credentials are passed to the scripts transiently (options JSON or a session-only env var) and are never written to disk. If the MCP is unavailable or `ima-settings` is missing/empty, stop and ask the user to configure it in the workbench settings — do not fall back to local files.

Credentials are sent only as HTTP headers to `ima.qq.com`. File uploads use short-lived temporary COS credentials returned by the IMA API (`*.myqcloud.com`); the user's Client ID / API Key are never sent to COS.

## Requirements

- OpenAI Codex with plugin support
- `mskit-mcp-ima` MCP reachable at `http://localhost/mcp`
- Node.js >= 18 (runs the bundled `.cjs` scripts)

## Installation

Install from the `chatgpt-plugins-mstore` marketplace:

```bash
codex plugin marketplace upgrade chatgpt-plugins-mstore
codex plugin add mstore-ima@chatgpt-plugins-mstore
```

Verify with `codex plugin list -m chatgpt-plugins-mstore`.

The SessionStart hook is declared in the root `plugin.json` (`extensions.com.openai.hooks`) and in `.codex-plugin/plugin.json`. Plugin hooks are unmanaged: after installation, review and trust them once via `/hooks` before they run.

## Skills

| Skill | Purpose |
|---|---|
| `mstore-ima` | Unified IMA entry: routes to notes / knowledge-base modules, credential check, API template |
| `mstore-ima/notes` | Search notes, browse notebooks, create / append docs, insert images |
| `mstore-ima/knowledge-base` | Upload files, add web pages, search / browse KB, read originals |

## License

MIT
