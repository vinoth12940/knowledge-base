---
type: concept
created: 2026-04-05
sources: [summaries/karpathy-llm-knowledge-bases.md]
related: [concepts/obsidian-llm-workflow.md]
tags: [knowledge-management, LLM, workflow]
---

# LLM Knowledge Bases

## Definition
Using LLMs as knowledge compilers that ingest raw documents and maintain organized markdown wikis, rather than using LLMs purely as conversational agents.

## Key Points
- Raw data (papers, articles, repos) → LLM-compiles into structured wiki
- Wiki includes summaries, backlinks, concept pages, and index files
- At small-medium scale (~400K words), no RAG/vector DB needed
- LLM self-maintains indexes and summaries
- Outputs (Q&A answers, visualizations) get filed back into the wiki
- "Linting" — periodic LLM health checks for data quality

## Architecture (Karpathy Model)
1. **Ingest**: raw/ directory with source documents
2. **Compile**: LLM writes wiki with summaries, concepts, backlinks
3. **Q&A**: LLM reads relevant wiki files to answer questions
4. **Output**: Markdown, slides (Marp), charts (matplotlib) → viewed in Obsidian
5. **Lint**: Health checks — gaps, inconsistencies, new connections
6. **Explore**: Synthetic data + finetuning to embed knowledge in weights

## Connections
- Obsidian as the IDE/frontend
- Hermes agent as the LLM backend
- Markdown-native storage (git-trackable, human-readable)

## Sources
- [[summaries/karpathy-llm-knowledge-bases.md|Karpathy's original thread]]

## Open Questions
- At what scale does this break down and require RAG?
- Can we automate the ingest step further (RSS feeds, auto-clipping)?
- Best way to handle versioning of wiki pages as knowledge evolves?
