# AGENTS.md — Tools — Dev tooling, CI, and MCP operations

This file applies to `Tools/**`.

---

## 1) DevSuite (optional)

DevSuite is not required for this project. Do not set it up unless explicitly requested.
See: `17_DevSuite_Spezifikation.md` for reference only.

---

## 2) CI helpers

Batchmode testing/building is preferred in CI.
- Keep CI steps deterministic (pin Unity version; no interactive prompts).
- Never commit large build artifacts; upload in CI or store externally.

Scripts in this folder are expected to be:
- cross-platform when feasible (PowerShell + Bash variants)
- safe by default (no deleting user files outside the repo)

---

## 3) MCP (Model Context Protocol) quick ops

MCP lets agents interact with local/remote tools (filesystem, browser automation, etc.).
**Use MCP only with explicit user intent and human approval for destructive actions.**

### Recommended CLI: `mcp` (MCP Tools)
Common usage patterns:
```bash
# interactive shell to a filesystem server rooted at the repo
mcp shell npx -y @modelcontextprotocol/server-filesystem .

# list tools exposed by a server
mcp tools npx -y @modelcontextprotocol/server-filesystem .

# call a tool with JSON params (example)
mcp call read_file --params '{"path":"AGENTS.md"}' npx -y @modelcontextprotocol/server-filesystem .
```

### Typical MCP server config (JSON)
Many MCP clients use a config shaped like:
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."]
    }
  }
}
```

See deeper guidance: `Docs/AI/MCP_OPERATIONS.md`.
