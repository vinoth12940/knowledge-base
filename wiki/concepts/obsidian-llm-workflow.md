---
type: concept
created: 2026-04-05
sources: [summaries/karpathy-llm-knowledge-bases.md]
related: [concepts/llm-knowledge-bases.md]
tags: [obsidian, workflow, LLM, tools]
---

# Obsidian + LLM Workflow

## Definition
Using Obsidian as the frontend/viewer for an LLM-maintained knowledge base, where the LLM writes and organizes all wiki content and the human primarily browses and queries.

## Key Points
- Obsidian as IDE: view raw data, compiled wiki, visualizations
- LLM writes ALL wiki content — human rarely edits directly
- Graph view for exploring connections between concepts
- Marp plugin for slide presentations
- Local image storage (LLM can reference them)
- Web Clipper extension for quick article ingestion

## Why Obsidian
- Pure markdown — LLM can read/write natively
- Local files — no cloud dependency, git-trackable
- Graph view — visualizes connections LLM creates
- Plugin ecosystem — Marp slides, search, rendering
- Cross-platform — works on Mac Mini (migration target)

## Our Setup
- Vault location: ~/knowledge-base/
- Attachment folder: raw/images/
- New files default to: wiki/
- Hermes agent as the LLM compiler

## Sources
- [[summaries/karpathy-llm-knowledge-bases.md|Karpathy's original thread]]

## Open Questions
- Which Obsidian plugins add the most value for LLM workflows?
- Should we version the wiki in git?
- Sync strategy when moving to Mac Mini?
