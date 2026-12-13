# Engineering notes

Write ups from building Nula Labs, kept as they were written at the time.

| Note | What it covers |
|---|---|
| [ANTHROPIC_SCHEMA_FIX.md](./ANTHROPIC_SCHEMA_FIX.md) | Why Anthropic rejected calls to tools with no parameters, and the schema change that fixed it |
| [MCP_BIOCONTEXT_INTEGRATION.md](./MCP_BIOCONTEXT_INTEGRATION.md) | How the client connects to the MCP Hub and how the hub routes calls to BioContextAI servers |
| [MCP_UNIFIED_APPROACH.md](./MCP_UNIFIED_APPROACH.md) | Normalizing tool call messages that arrive in different shapes from STDIO and HTTP servers |
| [SYSTEM_PROMPT_TOOL_FIX.md](./SYSTEM_PROMPT_TOOL_FIX.md) | Tracing tool calls to tools that did not exist back to outdated names in the system prompt |

Server counts and ports in these notes reflect the setup on the day each note was written. The current numbers are in [`mcp-hub/README.md`](../mcp-hub/README.md).

The images and demos used in the main README are in [`media/`](./media).
