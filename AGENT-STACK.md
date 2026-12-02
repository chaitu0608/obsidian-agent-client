# Agent Client in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [RAIT-09/obsidian-agent-client](https://github.com/RAIT-09/obsidian-agent-client) by RAIT-09 · License: Apache-2.0 (see LICENSE).

**Layer:** Second Brain — An Obsidian wiki that AI agents write and keep tidy for you: you collect sources, they do the bookkeeping.

## What it is

An Obsidian desktop plugin built on the Agent Client Protocol (ACP). It launches the agents you already have installed, lets you mention notes with @, and lets the agent read and edit your vault through Obsidian's own API. Eleven presets plus any ACP agent as a custom entry.

## Its job in a swarm

The cockpit. The agent that ingests, lints and answers runs in a side panel next to the vault you are reading.

## Install

```bash
Obsidian → Settings → Community plugins → Browse → "Agent Client" → Install → Enable
```

## Quick start

```bash
# 1. install and log in to an agent first, for example Claude Code
npm install -g @anthropic-ai/claude-code && claude

# 2. in Obsidian: Settings → Community plugins → Browse → Agent Client
# 3. open the Agent Client panel, pick the agent, then:
@index.md ingest raw/new-article.md following AGENTS.md
```

## Wiring it in, step by step

1. Install and authenticate an agent (Claude Code, Codex, Gemini CLI…).
2. Install Agent Client from Community plugins and enable it.
3. Pick the agent preset or use Auto-detect.
4. Mention notes with @ and give the ingest, query or lint instruction.

## Works well with

- **LLM Wiki (Karpathy)** — An idea file: an AI builds and maintains a personal wiki from everything you save. ([mirror](https://github.com/chaitu0608/llm-wiki))
- **Obsidian Skills** — Official agent skills that teach AI real Obsidian Markdown, Bases, Canvas and the Obsidian CLI. ([mirror](https://github.com/chaitu0608/obsidian-skills))
- **qmd** — On-device search for Markdown: keyword, semantic and hybrid with re-ranking, as a CLI and MCP server. ([mirror](https://github.com/chaitu0608/qmd))

## Check it is connected

This is a library/protocol used inside your app; there is no machine-level check. The dashboard shows the mirror and upstream activity.

## Official documentation

https://rait-09.github.io/obsidian-agent-client/
