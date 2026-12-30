# Mosaic Skills

Official agent skills and hosted MCP plugin for [Mosaic CI Runners](https://www.mosaicos.com/ci-runner) and [Mosaic Sandbox](https://www.mosaicos.com/).

## Included skills

| Skill | Purpose |
| --- | --- |
| [`mosaic`](./skills/mosaic/SKILL.md) | Lightweight router that dispatches generic Mosaic prompts to the right focused skill and MCP endpoint. |
| [`mosaic-ci`](./skills/mosaic-ci/SKILL.md) | Migrate GitHub Actions workflows, inspect p50/p90 timings and caches, run local workflow dry-runs, shard tests, configure CI Firewall, upload keyless OIDC Test Insights, and manage CI Auto-Fix. |
| [`mosaic-sandbox`](./skills/mosaic-sandbox/SKILL.md) | Run commands, files, durable processes, previews, snapshots, forks, and nested coding agents inside isolated Firecracker microVMs. |

## Install

### skills.sh (Claude Code, Cursor, Codex, and other agents)

Install all skills:

```sh
npx skills add mosaicos-repos/skills
```

Or install a single focused skill:

```sh
npx skills add mosaicos-repos/skills --skill mosaic-ci
npx skills add mosaicos-repos/skills --skill mosaic-sandbox
```

### Claude Code plugin marketplace

```text
/plugin marketplace add mosaicos-repos/skills
/plugin install mosaic@mosaic
```

### Hosted MCP (OAuth 2.1)

This repository bundles `.mcp.json` pointing to `https://mcp.mosaicos.com` (OAuth 2.1 with PKCE S256 and dynamic client registration; static `MOSAIC_API_TOKEN` Bearer auth is also supported).

For CI-only context (27 CI Runner tools instead of the full catalog), connect to:

```text
https://mcp.mosaicos.com?product=ci-runner
```

## Documentation

- Full docs: <https://docs.mosaicos.com/>
- CI Runners: <https://docs.mosaicos.com/ci-runners>
- LLM index: <https://docs.mosaicos.com/llms.txt>
