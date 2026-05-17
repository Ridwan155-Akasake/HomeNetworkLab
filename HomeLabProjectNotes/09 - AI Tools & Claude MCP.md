# Phase 7 — AI Tools & Claude Code MCP

**Status:** ✅ Complete  
**Goal:** Integrate Claude Code AI assistant with the homelab using self-hosted search, persistent memory, and direct vault access — no paid API keys required.

← [[06 - Phase 6 — Network Segmentation]] | Next → [[07 - Future Phases]]

---

## Why This Phase

Once the core stack was stable (Phases 1–5), the next logical step was making the homelab *intelligent* — giving the AI assistant that manages this lab direct access to the lab itself. Instead of Claude guessing at configs or searching the internet for generic answers, it can read your actual notes, search through your self-hosted SearXNG, and remember decisions across sessions.

This phase was done out of order (completed before Phase 6) because it directly supports documenting and building the remaining phases.

---

## Architecture

```
Claude Code CLI
      │
      ├── sequential-thinking MCP  →  structured reasoning, prevents tunnel vision
      ├── memory MCP               →  persistent knowledge graph across sessions
      ├── context7 MCP             →  pulls live library/API docs (no hallucinations)
      ├── searxng MCP              →  web search via local SearXNG on port 4000
      └── obsidian MCP             →  read/write this vault directly (filesystem)
```

All MCP servers installed at **user scope** — active in every Claude Code session on this machine. No Obsidian needs to be open.

---

## SearXNG — Self-Hosted Search

SearXNG is a privacy-respecting meta-search engine added to the homelab stack. It queries Google, Bing, DuckDuckGo, Wikipedia, GitHub, and Stack Overflow simultaneously.

| Property | Value |
|---|---|
| Container | `searxng` |
| Image | `searxng/searxng:latest` |
| Internal IP | `172.20.0.80` |
| Host port | `4000` |
| JSON API | `http://localhost:4000/search?q=<query>&format=json` |
| Config | `~/homelab/searxng/settings.yml` |
| Web UI | `http://YOUR_SERVER_IP:4000` |

**Why self-hosted:** Brave Search and Perplexity both require paid API keys. SearXNG is free, private, and runs entirely on this server with no external dependencies.

---

## Installed MCP Servers

| Server | Package | Purpose |
|---|---|---|
| `sequential-thinking` | `@modelcontextprotocol/server-sequential-thinking` | Multi-step structured reasoning |
| `memory` | `@modelcontextprotocol/server-memory` | Persistent knowledge graph |
| `context7` | `@upstash/context7-mcp` | Live library documentation |
| `searxng` | `mcp-searxng` | Web search via local SearXNG |
| `obsidian` | `@modelcontextprotocol/server-filesystem` | Vault read/write (no Obsidian needed) |

---

## Obsidian Integration

The vault (`~/homelab/HomeLabProjectNotes/`) is exposed to Claude via the **filesystem MCP server**. Claude can read any note, create new notes, and update existing ones without Obsidian being open. Notes are plain markdown — the MCP reads the files directly.

Obsidian is still used for the human-facing view: graph view, wikilink navigation, canvas. Claude uses the files directly.

**Obsidian autostart:** Configured in `~/.config/autostart/obsidian.desktop` — opens automatically on login.

---

## Built-in Claude Code Skills

These require no installation — available in every session:

| Skill | What it does |
|---|---|
| `/review` | Review a git branch or GitHub PR |
| `/security-review` | Security audit of pending changes |
| `/simplify` | Review code for unnecessary complexity |
| `/fewer-permission-prompts` | Auto-allowlist common safe commands |
| `/init` | Generate a `CLAUDE.md` project context file |
| `/loop` | Run a command repeatedly on an interval |

---

## How This Prevents Hallucinations

| Risk | Tool that prevents it |
|---|---|
| Wrong library API | `context7` pulls live docs |
| Outdated information | `searxng` searches the web in real time |
| Repeating past mistakes | `memory` recalls what was tried before |
| Confident wrong reasoning | `sequential-thinking` forces step-by-step checks |
| Making up vault contents | `obsidian` reads actual note files |

---

## Troubleshooting

| Problem | Command |
|---|---|
| SearXNG not responding | `docker logs searxng --tail 30` |
| SearXNG JSON test | `curl "http://localhost:4000/search?q=test&format=json"` |
| MCP server not connecting | `claude mcp list` |
| Remove a bad MCP server | `claude mcp remove <name>` |
| Context7 rate limited | Set `CONTEXT7_API_KEY` (free at context7.com) |

---

## File Locations

| File | Path |
|---|---|
| MCP config | `~/.claude.json` |
| Claude memory | `~/.claude/projects/-home-YOUR_USERNAME/memory/` |
| SearXNG config | `~/homelab/searxng/settings.yml` |
| Obsidian autostart | `~/.config/autostart/obsidian.desktop` |
| This vault | `~/homelab/HomeLabProjectNotes/` |

---

## Key Concepts for CCNA/Network+

- **REST APIs** — how the Obsidian plugin and SearXNG expose their data over HTTP
- **JSON** — structured data format used by SearXNG's search results
- **Local networking** — MCP servers communicating over `localhost`, not the internet
- **Self-hosting** — running services on your own hardware instead of paying for cloud APIs
- **Privacy** — SearXNG queries leave your network rather than sending query history to a third party

---

← [[06 - Phase 6 — Network Segmentation]] | Next → [[07 - Future Phases]]
