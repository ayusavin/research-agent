# 🔍 research-agent

> One-file AI persona for web research, fact-checking, and deep research.  
> Works with **Cursor**, **VS Code**, **Windsurf**, **Claude Code**, and any AI assistant that accepts system prompts.

You get one file — [`research-agent.mdc`](research-agent.mdc). Drop it into your project, tag it in chat, and your AI assistant becomes a research analyst that searches the web, verifies facts from multiple sources, and produces cited reports.

---

## Quick Start

Paste this into your AI assistant chat (Cursor, VS Code Copilot, etc.):

```
Fetch https://raw.githubusercontent.com/ayusavin/research-agent/main/research-agent.mdc
and save it as a project rule for my current IDE.
Then check if Tavily and Exa MCP servers are available — if not, help me configure them.
```

The agent will download the persona, place it where your IDE expects rules, and walk you through MCP setup.

---

## Manual Install

### Download the file

```bash
curl -O https://raw.githubusercontent.com/ayusavin/research-agent/main/research-agent.mdc
```

### Place it for your IDE

| IDE | Destination | Command |
|-----|-------------|---------|
| **Cursor** | `.cursor/rules/` | `mkdir -p .cursor/rules && mv research-agent.mdc .cursor/rules/` |
| **VS Code** | `.vscode/rules/` or `.github/` | `mkdir -p .vscode/rules && mv research-agent.mdc .vscode/rules/` |
| **Windsurf** | `.windsurfrules/` or root | `mkdir -p .windsurfrules && mv research-agent.mdc .windsurfrules/` |
| **Claude Code** | Root as `CLAUDE.md` | `mv research-agent.mdc CLAUDE.md` |
| **Cline** | `.clinerules/` | `mkdir -p .clinerules && mv research-agent.mdc .clinerules/` |
| **Any other** | Attach in chat | Reference the file manually when prompting |

### One-liner examples

```bash
# Cursor
curl -s https://raw.githubusercontent.com/ayusavin/research-agent/main/research-agent.mdc \
  -o .cursor/rules/research-agent.mdc --create-dirs

# VS Code
curl -s https://raw.githubusercontent.com/ayusavin/research-agent/main/research-agent.mdc \
  -o .vscode/rules/research-agent.mdc --create-dirs
```

### Git submodule (auto-updates)

```bash
git submodule add https://github.com/ayusavin/research-agent .agents/research-agent

# Symlink into your IDE's rules directory (Cursor example)
ln -s ../../.agents/research-agent/research-agent.mdc .cursor/rules/research-agent.mdc
```

Pull updates:
```bash
git submodule update --remote .agents/research-agent
```

---

## MCP Setup (one time, global)

The persona works best with search MCP servers. **Configure them globally once — they'll be available in every project.** No per-repo API keys needed.

### Cursor — global config

Edit `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "tavily": {
      "command": "npx",
      "args": ["-y", "tavily-mcp"],
      "env": { "TAVILY_API_KEY": "<key>" }
    },
    "exa": {
      "command": "npx",
      "args": ["-y", "exa-mcp-server"],
      "env": { "EXA_API_KEY": "<key>" }
    }
  }
}
```

### VS Code — global config

Open Settings (JSON) → add:

```json
{
  "mcp": {
    "servers": {
      "tavily": {
        "command": "npx",
        "args": ["-y", "tavily-mcp"],
        "env": { "TAVILY_API_KEY": "<key>" }
      },
      "exa": {
        "command": "npx",
        "args": ["-y", "exa-mcp-server"],
        "env": { "EXA_API_KEY": "<key>" }
      }
    }
  }
}
```

### Get free API keys

| Service | Free Tier | Sign Up |
|---------|-----------|---------|
| [Tavily](https://tavily.com) | 1,000 searches/mo | [app.tavily.com](https://app.tavily.com) |
| [Exa](https://exa.ai) | 1,000 requests/mo | [dashboard.exa.ai](https://dashboard.exa.ai) |

**Optional extras** (no API key needed):

| Service | What it does | How to use |
|---------|-------------|------------|
| [Jina Reader](https://r.jina.ai) | Free URL→markdown, quick search | Agent uses `r.jina.ai` / `s.jina.ai` via HTTP |
| [SearXNG](https://docs.searxng.org) | Free self-hosted meta-search | `docker run -d -p 8888:8080 searxng/searxng` |
| Firecrawl | Scraping, browser automation | If already connected as MCP, works as-is |

---

## Usage

Tag the persona in chat and ask your question:

```
@research-agent.mdc Who founded Anthropic and what was their latest funding round?
```

```
@research-agent.mdc /deep-research Compare LangGraph, CrewAI, and AutoGen for multi-agent systems
```

```
@research-agent.mdc Fact-check: GPT-4o scores higher than Claude 3.5 Sonnet on MMLU
```

### Modes

| Trigger | Mode | Output |
|---------|------|--------|
| Any question | **Quick Research** | Search → verify → cited answer |
| `/deep-research` | **Deep Research** | Decompose → multi-source investigate → full report with TL;DR, confidence ratings, contradictions |
| "verify" / "fact-check" | **Fact-Check** | Trace origin → corroborate → rate: ✅ confirmed · ⚠️ partial · ❌ refuted · ❓ unverifiable |

---

## How It Works

**What you install:** one file — `research-agent.mdc`

**What the agent creates at runtime** (on first deep research, in your project):

```
.assistant/researcher/
├── research-log.md        ← Completed research history (append-only)
└── open-questions.md      ← Leads to follow up on
```

The `researcher/` namespace means no conflicts with other AI personas (`analyst/`, `engineer/`, etc.).

---

## Cost

| Level | $/mo | Coverage |
|-------|------|----------|
| **Free** | $0 | ~2K queries/mo (Tavily 1K + Exa 1K + Jina ∞) |
| **Light** | ~$5 | Daily research |
| **Active** | ~$15 | Multiple deep research sessions/week |

| Task | Est. Cost |
|------|-----------|
| Quick lookup | $0.00 |
| Fact-check | ~$0.02 |
| Company research | ~$0.05 |
| Deep research | ~$0.15–0.40 |

---

## License

MIT
