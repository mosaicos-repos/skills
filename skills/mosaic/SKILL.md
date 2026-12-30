---
name: mosaic
description: Route Mosaic tasks to the right focused skill and MCP endpoint. Use when the user asks to set up Mosaic, speed up or migrate GitHub Actions CI, inspect CI timings or Test Insights, or run code in an isolated Firecracker microVM sandbox.
---

# Mosaic

Choose the focused skill that matches the user's task, then follow its instructions. Do not load every Mosaic product into context at once.

| Task | Skill | Hosted MCP endpoint |
| --- | --- | --- |
| Migrate GitHub Actions, speed up CI, configure caching or CI Firewall, inspect p50/p90 timings, run local workflows, shard tests, or use Test Insights / CI Auto-Fix | `mosaic-ci` ([SKILL.md](../mosaic-ci/SKILL.md)) | `https://mcp.mosaicos.com?product=ci-runner` |
| Run commands, untrusted code, previews, durable processes, snapshots, forks, or nested coding agents inside isolated Linux microVMs | `mosaic-sandbox` ([SKILL.md](../mosaic-sandbox/SKILL.md)) | `https://mcp.mosaicos.com` |

## Quick routing rules

- **GitHub Actions, CI runners, build caches, test sharding, or CI failures:** load `mosaic-ci`.
- **Ephemeral or persistent Linux microVMs, previews, sandboxes, or running another coding agent:** load `mosaic-sandbox`.
- **Both CI and Sandboxes (for example running a local workflow dry-run with `mos task --workflow`):** start with `mosaic-ci`.
- **Documentation index:** <https://docs.mosaicos.com/> and <https://docs.mosaicos.com/llms.txt>.
- **CLI help:** run `mos <command> --help` instead of guessing flags.
