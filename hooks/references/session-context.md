# Plugin Context: ImaKit

This session has the **ImaKit** Codex plugin installed. Use its bundled `mstore-ima` skill for any IMA notes or knowledge-base task.

## What the plugin provides

- A single `mstore-ima` skill covering **notes** (search, browse, create, append, insert images) and **knowledge base** (upload files, add web pages, search, browse, read originals).
- All IMA OpenAPI requests go through the `ima_api.cjs` script bundled with the skill, against the official endpoint `https://ima.qq.com`.
- One MCP server: `mskit-mcp-ima` (the LQHD / MSKit workbench), used to read the `ima-settings` AppData record.

## Rules to apply from the start

1. **Read the skill first.** On any notes or knowledge-base request, load `mstore-ima/SKILL.md`, then the matching module (`notes/SKILL.md` or `knowledge-base/SKILL.md`) before acting. Cross-module tasks must read both in the documented order.
2. **Credentials come from the workbench, never from local files or environment variables.** Read IMA Client ID / API Key with the `mskit-mcp-ima` MCP tool `get-app-data`, key `ima-settings`. If the record is missing or incomplete, stop and tell the user to configure it in the workbench — do not ask for secrets in chat and do not invent values.
3. **Credential boundaries.** Send IMA credentials only to `ima.qq.com`. File uploads use short-lived COS credentials returned by `create_media`; never persist or reuse them. Keep the user's Client ID / API Key out of COS requests.
4. **Preserve originals.** Upload binary files byte-for-byte; follow each module's limits on type, size, MIME, signatures and URL sources.
5. **Fail fast.** If a pre-check, upload or write call fails, stop dependent steps and explain using the API's `msg` — do not fall back to raw URLs or unverified files.
6. **PowerShell 5.1** — if the shell is PowerShell, check its version before the first API call; on 5.1 the request body must be a UTF-8 byte array.

## Trigger phrases

"知识库 / 资料库 / 笔记 / 备忘录 / 记事", uploading a file or web page to a knowledge base, searching knowledge base content, creating or appending notes, inserting images into notes, or reading document originals — even when the user does not name IMA explicitly.
