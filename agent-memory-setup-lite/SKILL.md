---
name: agent-memory-setup-lite
description: Give an AI assistant persistent memory that survives sessions. Use when memory does not persist, when connecting Mem0, or when deciding what belongs in native memory vs an external store.
---

# Agent Memory Setup (Lite)

The core principle: one fact, one home. Duplicated facts drift.

1. **Native memory** is the source of truth for facts about the user.
2. **External memory** (e.g. Mem0) is for searchable facts and
   cross-tool sharing — not a replacement for native memory.
3. **Local files** are for operating manuals and mistake logs.

Two pitfalls that waste everyone's first afternoon:

- A login password is not an API key. Mem0 keys start with `m0-`.
- Prefer the hosted MCP route (`https://mcp.mem0.ai/mcp/`, bearer
  auth). The REST API needs a custom `Authorization: Token <key>`
  header that many credential systems cannot deliver, so calls
  return 401 even with a correct key.

Always verify end to end: write one test memory, search it back,
confirm the event succeeded. "Connected" is not "working."

Full version with the complete setup playbook, verification
checklist, and troubleshooting tree:
https://xiaoniuskills.gumroad.com/l/agent-memory-setup
