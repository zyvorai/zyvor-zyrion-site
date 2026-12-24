# Ask Zyra

## Purpose

Ask questions about your VMs, health, storage and incidents in plain language and get an answer grounded in your cluster. The page is the full-screen version of the Ask Zyra panel and uses the same engine.

## When to use it

- Ask "which VMs are unhealthy?" or "why is this VM not starting?" without hunting through pages
- Get a starting point for an incident before opening the detailed views
- Ask over your own repositories when the knowledge index is enabled (answers cite their sources)

## How to get there

- Route: `/ask-zyra`
- Also: the Ask Zyra icon at the top right, or `⌘⇧A`
- Link a question: `/ask-zyra?q=<your question>` opens the page and sends it
- Related: `/ai-center`, Settings → AI providers

## Operate from the console (UX)

1. Open `/ask-zyra` and type a question in the box at the bottom of the conversation.
2. Read the answer and any sources listed under it.
3. The header shows which AI engine is answering. When no model is configured, Zyra says it is using the heuristic engine only, and answers are more generic. Configure a provider under Settings → AI providers, or point Zyrion at Forge.
4. Private repository snippets stay out of remote models unless an administrator allows it (`ZYRION_KNOWLEDGE_ALLOW_LLM`).

Answers are advice, not actions: Ask Zyra does not change the cluster.
