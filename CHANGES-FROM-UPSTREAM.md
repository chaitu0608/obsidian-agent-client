# Changes from upstream

This repository is a copy of **[RAIT-09/obsidian-agent-client](https://github.com/RAIT-09/obsidian-agent-client)**, taken at upstream commit [`ba8b2e0cc069`](https://github.com/RAIT-09/obsidian-agent-client/commit/ba8b2e0cc069f0f3187f94ab9aa73d7ab0d08968) (2026-11-16). It is maintained by Chaitanya Dhamdhere for [Agent Stack](https://github.com/chaitu0608/agent-stack). The original LICENSE and every copyright notice are kept.

Everything that differs from that commit is listed below. This list was generated from a file-by-file comparison: **192 files are identical to upstream**.

## Modified (2)

| File | Change |
|---|---|
| `CONTRIBUTING.md` | Replaced: contributions to the tool itself go upstream. |
| `README.md` | A short header was added at the top (maintainer, upstream link, license). The upstream README follows unchanged. |

## Added (6)

| File | Purpose |
|---|---|
| `.claude/skills/obsidian-agent-client/SKILL.md` | Claude Code skill for using this tool (written for Agent Stack). |
| `.github/CODEOWNERS` | Maintainer of this copy. |
| `.github/workflows/secret-scan.yml` | Report-only gitleaks secret scan on push and weekly. |
| `AGENT-STACK.md` | How this tool fits an agent swarm: install, quick start, wiring (written for Agent Stack). |
| `CHANGES-FROM-UPSTREAM.md` | This file. |
| `TESTING.md` | Results of running this repository's own build and tests. |

## Removed (10)

Only the upstream owners' own project setup was left out: their CI and release workflows (which need their secrets and accounts), issue and pull-request templates, funding and code-owner files, and their code of conduct and security contacts. No source code, tests or documentation of the tool were removed.

| Path | Files |
|---|---|
| `.github/FUNDING.yml` | 1 |
| `.github/ISSUE_TEMPLATE` | 3 |
| `.github/copilot-instructions.md` | 1 |
| `.github/pull_request_template.md` | 1 |
| `.github/workflows` | 4 |

## Verify it yourself

```bash
git clone https://github.com/RAIT-09/obsidian-agent-client.git upstream && git -C upstream checkout ba8b2e0cc069f0f3187f94ab9aa73d7ab0d08968
diff -rq --exclude=.git upstream .
```
