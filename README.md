# LLM Knowledge Base

A personal knowledge base compiled and maintained by an AI agent (Hermes). Inspired by [Andrej Karpathy's LLM knowledge base workflow](https://x.com/karpathy/status/1905599310251778483).

## Architecture

![Architecture Diagram](assets/architecture-diagram.png)

```
┌─────────────┐    Ingest    ┌──────────┐   Compile   ┌──────────────┐
│  DATA       │ ──────────►  │  RAW/    │ ─────────►  │    WIKI      │
│  SOURCES    │              │          │   (LLM)     │              │
│             │              │ papers   │              │ concepts/    │
│ papers      │              │ articles │              │ articles/    │
│ articles    │              │ repos    │              │ summaries/   │
│ repos       │              │ images   │              │ indexes/     │
│ images      │              └──────────┘              └──────┬───────┘
└─────────────┘                                               │
                                                              │  File back
       ┌──────────────────────────────────────────────────────┘
       │
       ▼  Query       ┌──────────┐   Render   ┌──────────────┐
       ┌──────────┐   │  Q&A     │ ─────────►  │   OUTPUTS    │
       │  WIKI    │◄──│  ENGINE  │             │              │
       └──────────┘   └──────────┘             │ slides/      │
       ▲                                       │ charts/      │
       │                                       │ markdown/    │
       │                                       └──────────────┘
  ┌────┴─────────────────────────────────────────────┐
  │                OBSIDIAN (Frontend)                │
  │   Graph view · Search · Preview · Marp slides    │
  └──────────────────────────────────────────────────┘
       ▲
       │
  ┌────┴──────────┐
  │  HERMES AGENT │  ← LLM that compiles, queries, maintains the wiki
  └───────────────┘
```

## How It Works

**The core idea:** Instead of using LLMs only as chatbots, use them as knowledge compilers. The LLM reads raw sources, writes structured wiki pages, and maintains the entire knowledge base — you rarely edit it manually.

### 1. Ingest
Drop source documents into `raw/` — papers, web articles, code repos, images. Use the Obsidian Web Clipper browser extension for quick article capture, or just send URLs to the AI agent.

### 2. Compile
The AI agent reads raw sources and writes the wiki:
- **Summaries** — one-file per source with key data points, quotes, and angles
- **Concepts** — reusable pages with definitions, connections, and open questions
- **Articles** — synthesized pieces combining multiple sources on a topic
- **Indexes** — auto-maintained source index, topic index, and health log

### 3. Query
Ask questions against the wiki. At small-medium scale (~100 articles, ~400K words), no RAG or vector DB needed — the LLM reads relevant files directly via index lookup.

### 4. Output
Get answers rendered as markdown files, slide decks (Marp), or matplotlib charts — all viewable in Obsidian. Outputs can be filed back into the wiki, so every exploration compounds.

### 5. Lint
Periodic health checks find gaps, inconsistencies, missing summaries, and suggest new connections and article candidates.

## Why This Approach

**Problem with most knowledge tools:**
- Notion, Roam, etc. require manual curation — they don't scale with your reading
- RAG/vector DB setups are overkill for personal research (< 1M words)
- Bookmarking tools are read-only — no synthesis, no connections, no Q&A
- Traditional wikis need manual linking and maintenance

**What's different here:**
- The LLM does all the writing and organizing — you just provide sources and ask questions
- Knowledge compounds — every query can enrich the wiki
- Pure markdown — git-trackable, human-readable, LLM-native, no vendor lock-in
- At personal scale, no fancy infrastructure needed — just files and an LLM

## Inspiration & Sources

- [Andrej Karpathy — LLM Knowledge Bases](https://x.com/karpathy/status/1905599310251778483) — Original thread describing this workflow
- [Obsidian](https://obsidian.md/) — Markdown-based knowledge management app
- [Marp](https://marp.app/) — Markdown presentation framework (Obsidian plugin)
- [Hermes Agent](https://github.com/vinoth12940/hermes-agent) — The AI agent that maintains this knowledge base

## Directory Structure

```
knowledge-base/
├── assets/                 # Images, diagrams
│   └── architecture-diagram.png
├── raw/                    # Source documents (human-curated)
│   ├── papers/             # Academic papers (.md)
│   ├── articles/           # Web articles, blog posts (.md)
│   ├── repos/              # Code repos, documentation
│   └── images/             # Downloaded images
├── wiki/                   # LLM-compiled knowledge (AI-maintained)
│   ├── concepts/           # Concept definitions with backlinks
│   ├── articles/           # Synthesized articles from multiple sources
│   ├── summaries/          # Per-source summaries
│   └── indexes/            # Auto-maintained index files
│       ├── source-index.md # All sources with metadata
│       ├── topic-index.md  # Concepts by topic
│       └── health-log.md   # Health check findings
├── output/                 # Rendered outputs
│   ├── slides/             # Marp presentations
│   └── visualizations/     # Charts, diagrams
├── scripts/                # Helper scripts
└── .obsidian/              # Obsidian vault config
```

## Getting Started

1. Open this directory in [Obsidian](https://obsidian.md/)
2. Drop sources into `raw/` (or send URLs to the AI agent)
3. Ask the AI agent to compile the wiki from new sources
4. Query the knowledge base — the agent reads relevant files and answers
5. Generate outputs (slides, charts) and file them back to compound knowledge

## Scaling

| Scale | Words | Articles | Approach |
|-------|-------|----------|----------|
| Small | ~50K | ~10-20 | LLM reads all files directly |
| Medium | ~400K | ~100 | Index files guide LLM to relevant sections |
| Large | ~1M+ | ~500+ | May need search-based retrieval before reading |

At personal scale, you probably never need a vector database.

## License

Personal knowledge base. Sources retain their original licenses.
