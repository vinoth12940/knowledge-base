---
type: summary
source: X/Twitter post by @karpathy
created: 2026-04-05
wiki_links: [concepts/llm-knowledge-bases.md, concepts/obsidian-llm-workflow.md]
tags: [knowledge-management, LLM, obsidian, personal-wiki, workflow]
---

# Summary: Karpathy's LLM Knowledge Base Approach

## One-Line Summary
Andrej Karpathy describes using LLMs to build and maintain personal knowledge bases stored as markdown wikis in Obsidian, replacing complex RAG with well-organized file structures at small-medium scale.

## Key Data Points
- Personal wiki: ~100 articles, ~400K words
- No fancy RAG needed at this scale
- LLM auto-maintains index files and brief summaries
- Obsidian Web Clipper for article ingestion
- Custom vibe-coded search engine for the wiki
- Future: synthetic data generation + finetuning

## Interesting Angles
- LLMs as knowledge compilers, not just chatbots
- Outputs feed back as inputs — knowledge compounds
- "Linting" concept — LLM health checks on its own wiki
- The repo IS the knowledge base — no external database needed
- Room for a new product here (currently hacky scripts)

## Connections to Existing Knowledge
- Related to our Hermes skills system (reusable knowledge)
- Similar to how our cron briefings work (push-based info consumption)
- Obsidian vault approach aligns with our markdown-first workflow

## Quotes / Excerpts
- "A large fraction of my recent token throughput is going less into manipulating code, and more into manipulating knowledge"
- "I thought I had to reach for fancy RAG, but the LLM has been pretty good about auto-maintaining index files"
- "my own explorations and queries always add up in the knowledge base"

## File Notes
Source: X/Twitter thread. High-level overview, no code. Good starting reference for our own implementation.
