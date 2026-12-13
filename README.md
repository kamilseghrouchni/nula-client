<div align="center">
  <img src="./docs/media/banner.png" alt="Nula Labs" width="640">

  <p><b>An AI lab notebook for biologists, built on the Model Context Protocol.</b></p>

  <p>
    <img src="https://img.shields.io/badge/status-prototype%20%C2%B7%20not%20maintained-lightgrey?style=flat-square" alt="Status: prototype, not maintained"/>
    <img src="https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js" alt="Next.js 16"/>
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
    <img src="https://img.shields.io/badge/MCP-client%20%2B%20gateway-6D33A6?style=flat-square" alt="MCP client and gateway"/>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT license"/></a>
  </p>
</div>

Nula Labs lets a scientist ask a research question in plain language and get an answer grounded in real tool calls. The agent finds the right tools across many MCP servers, runs them, plots the results, and keeps a record of every step so the analysis can be checked and reused.

<div align="center">
  <img src="./docs/media/demo-longevity.gif" alt="Demo: asking for the most promising druggable pathways in longevity research" width="820">
  <p><sub>"What are the hottest druggable pathways for longevity?" The agent discovers tools across the BioContextAI servers, queries longevity databases such as OpenGenes through code, writes the answer, and saves the charts to the lab notebook.</sub></p>
</div>

## Why I built it

Nula Labs is the prototype that came out of Nula Biosciences, a side project I ran in 2025 to find a real problem in translational research before writing any code. I mapped six scientist profiles, ranked them by pain, budget and speed of adoption, and reached out to 20 to 30 translational scientists, automating part of that outreach along the way.

My starting hypothesis was that translational scientists sit on biomarker and assay data they cannot explore on their own. The interviews added a sharper pain: the time spent cleaning and aligning data before any analysis can start. And when I looked for an MCP server that could run biomarker study analytics, I found none. Nula Labs was my bet on that gap: give a generalist model well chosen scientific tools, and wrap the work in a notebook that a scientist can audit.

## What it does

| | |
|---|---|
| **Many MCP servers, one chat** | Connects to MCP servers over HTTP, SSE and STDIO at the same time, namespaces their tools by server, and keeps working when one server is down. |
| **Code mode** | The model gets a single `execute_code` tool instead of hundreds of tool schemas. It writes JavaScript that calls `search_tools()` to find what it needs and then calls those tools, inside a Node VM. |
| **Tools, resources and prompts** | Uses all three MCP primitives, and shows resource reads and prompt fetches in the chat next to tool calls. |
| **Lab notebook** | Every chart is a small Recharts component run in a sandbox that only allows React and Recharts. Charts are kept in a gallery and download as PNG or SVG. |
| **Workflow view** | Builds a graph of the analysis from the conversation, with a phase and a one line insight for each step. |
| **Plans** | The agent can propose a step by step analysis plan that runs with one click (or Cmd+Enter). |
| **Long sessions** | Anthropic prompt caching on the system prompt and history, automatic summarization of older turns past about 30k tokens, and a session context that tells the model which datasets are loaded and which tools already ran. |

<table>
  <tr>
    <td><img src="./docs/media/workflow.jpg" alt="Workflow view" width="100%"></td>
    <td><img src="./docs/media/notebook.jpg" alt="Lab notebook view" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><sub>Workflow view</sub></td>
    <td align="center"><sub>Lab notebook</sub></td>
  </tr>
</table>

<details>
<summary><b>Second demo: EEG sleep stage analysis on a remote MCP server</b></summary>
<br>
<div align="center">
  <img src="./docs/media/demo-sleep-eeg.gif" alt="Demo: sleep stage analysis through the SleepyRat MCP server" width="720">
</div>

The same client pointed at SleepyRat, a remote MCP server for sleep data. The agent lists projects and files, pulls sleep stage statistics for a demo recording, and plots the stage distribution and hourly ratios.
</details>

## How it works

```
 Browser  (Next.js 16, React 19)
   chat · workflow graph · lab notebook · plans
        │  streamed UI messages
        ▼
 /api/chat  (Vercel AI SDK, Claude)
   system prompt + session context
   prompt caching, summarization
   execute_code ──────► Node VM
                          │  search_tools(), tool calls
                          ▼
                    mcp-use client
          ┌───────────────┼────────────────┐
          ▼               ▼                ▼
   MCP Hub (SSE)     remote HTTP       local STDIO
   FastMCP gateway   servers           servers
   over BioContextAI
   registry servers
```

The **MCP Hub** in [`mcp-hub/`](./mcp-hub) is a Docker image that downloads the [BioContextAI registry](https://biocontext.ai/registry), installs every server that ships an install config, and mounts each one behind a single FastMCP gateway on port 9000. The server table in [`mcp-hub/README.md`](./mcp-hub/README.md) lists 23 servers and about 230 tools, covering STRING, UniProt, Reactome, PDBe, PubChem, ClinicalTrials.gov, Ensembl VEP, PubMed and more.

## Engineering notes

Most of the work went into making a model behave well against a large, uneven tool surface. The problems worth writing down:

1. **Empty tool schemas.** Anthropic rejected calls to tools that take no parameters when their schema carried `additionalProperties: false`. Dropping the field for empty schemas fixed it. [Write up](./docs/ANTHROPIC_SCHEMA_FIX.md)
2. **Schemas lost in the gateway.** The first gateway rewrote parameter names and broke calls to backend servers. Mounting each backend as a FastMCP proxy kept the original schemas intact. [Code](./mcp-hub/gateway.py), [hub design](./docs/MCP_BIOCONTEXT_INTEGRATION.md)
3. **Transports disagree.** STDIO and HTTP servers came back through the AI SDK in different message shapes. A small normalizer gives the UI one shape for every tool call. [Write up](./docs/MCP_UNIFIED_APPROACH.md)
4. **Invented tools.** The model sometimes called tools that did not exist: first because the system prompt still named outdated tools ([write up](./docs/SYSTEM_PROMPT_TOOL_FIX.md)), later because hundreds of tools were in play. The lasting fix was code mode plus a strict rule: discover with `search_tools()` before calling anything, and follow a recovery protocol instead of retrying the same failing call. [Prompt](./src/lib/prompts/system.ts)

## Quick start

Requirements: Docker, Node.js 20 or newer, and an [Anthropic API key](https://console.anthropic.com).

```bash
git clone https://github.com/kamilseghrouchni/nula-client.git
cd nula-client

# 1. Build and run the MCP Hub (the first run installs all servers, about 5 to 10 minutes)
docker build -t mcp-hub ./mcp-hub
docker run -p 9000:9000 mcp-hub

# 2. In a second terminal, point the client at the hub
cat > mcp-config.json <<'EOF'
{
  "mcpServers": {
    "biocontext-hub": { "transport": "sse", "url": "http://localhost:9000/sse" }
  }
}
EOF
cp .env.example .env   # then set ANTHROPIC_API_KEY

# 3. Run the app
npm install
npm run dev            # http://localhost:3000
```

To add your own servers, see [`mcp-config.example.json`](./mcp-config.example.json). It shows HTTP, STDIO with `npx`, and STDIO with `uv`.

## Status

Nula Labs is a finished prototype. I built it between November and early December 2025 and I am not maintaining it. Known limits:

* Anthropic models only.
* No authentication. It is meant to run on your own machine with your own key.
* Workflow phases come from keyword rules, so a step is sometimes labelled with the wrong phase (you can see one in the workflow screenshot above).

If I picked it up again, I would start by scoring the agent on a public benchmark for biological data analysis such as [BixBench](https://github.com/Future-House/BixBench), and then test whether a small model tuned on a few specific tools beats a large generalist on those tasks.

## Credits

Built by [Kamil Seghrouchni](https://github.com/kamilseghrouchni) on top of [BioContextAI](https://biocontext.ai) ([Nature Biotechnology, 2025](https://doi.org/10.1038/s41587-025-02900-9)), [mcp-use](https://github.com/mcp-use/mcp-use), [FastMCP](https://github.com/jlowin/fastmcp), the [Vercel AI SDK](https://ai-sdk.dev) and [Anthropic Claude](https://www.anthropic.com).

Released under the [MIT License](./LICENSE).
