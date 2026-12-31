---
name: mosaic-ci
description: Use Mosaic CI Runners to run GitHub Actions, GitLab CI, and Buildkite jobs on Firecracker microVMs, migrate workflows, inspect runs, caches, and p50/p90 timings, run local workflow dry-runs, shard tests with failure-first ordering, enforce outbound CI Firewall allowlists, upload keyless OIDC JUnit/coverage reports to Test Insights, enable CI Auto-Fix, and connect coding agents over hosted OAuth 2.1 MCP. Use when speeding up GitHub Actions, GitLab CI, or Buildkite CI, migrating from GitHub-hosted or Blacksmith runners, debugging failed CI jobs, or configuring CI security, caching, test reports, or automated flake/failure recovery.
---

# Mosaic CI Runners

Mosaic runs GitHub Actions, GitLab CI (gitlab.com and self-hosted), and Buildkite Linux jobs inside ephemeral Firecracker microVMs with prebaked runtimes, automatic NVMe build caching, `mosaic-auto` automatic sizing, outbound CI Firewall controls, always-included Test Insights, and CI Auto-Fix.

Full docs: <https://docs.mosaicos.com/ci-runners> and <https://docs.mosaicos.com/llms.txt>. Check any flag with `mos <command> --help` rather than guessing.

## Authenticate and verify GitHub connection

Install `mos` (or use `npx -p @mosaic-sandbox/sdk mosaic-sandbox` in JS/TS repos):

```sh
curl -LsSf https://sandbox.mosaicos.com/install.sh | sh
mos login --no-browser
mos runner status
```

For non-interactive environments, export `MOSAIC_API_TOKEN` instead of running `mos login`. `mos runner status` checks `GET /v1/runner/github/connection-state` and confirms `"connection_state": "healthy"` and `"hosted_jobs_enabled": true`. If GitHub is not connected yet, open <https://www.mosaicos.com/dashboard#ci> to install the Mosaic Runner GitHub App.

## Migrate GitHub Actions workflows

Run the end-to-end migration flow with `mos runner migrate run` (or through `npx -p @mosaic-sandbox/sdk mosaic-sandbox runner migrate` in Node/TypeScript repositories). It checks the git remote, Mosaic auth, and GitHub App connection state, plans and diffs workflow edits, and opens a draft PR on a dedicated `mosaic/` branch without ever merging it.

```sh
# 1. Read-only preview (checks repo, auth, connection state, plan, and unified diff)
mos runner migrate run --repo . --dry-run --json

# 2. Open a draft migration PR on a dedicated mosaic/ branch (streaming NDJSON for agents)
mos runner migrate run --repo . --yes --plan-output plan.json --ndjson

# JS/TS repositories without installing mos globally
npx -p @mosaic-sandbox/sdk mosaic-sandbox runner migrate --dry-run --json
npx -p @mosaic-sandbox/sdk mosaic-sandbox runner migrate --yes --json
```

Useful flags:

- `--size auto|small|medium|large|xlarge|2xlarge`: default runner mode (`mosaic-auto`, which cold-starts on `mosaic-medium` 4 vCPU / 16 GiB RAM and automatically selects from the 5 standard SKUs per job). Pass an explicit size (`small`, `medium`, `large`, `xlarge`, `2xlarge`) to pin a fixed SKU.
- `--pr-mode auto|gateway|local|none`: `auto` opens the PR via Mosaic's gateway when the GitHub App has `migration_pr` permissions, falling back to a local `mosaic/` branch and `gh pr create --draft`.
- `--branch mosaic/<name>`: override the default `mosaic/runner-migrate-<plan_id>` branch.
- `--login --no-browser --no-wait`: return a device-code verification URL and user code immediately (exit code `3`) instead of opening a browser or blocking.
- `--offline`: skip Mosaic auth and GitHub App checks for local-only planning.

Exit codes (`mosaic.runner.migration.cli/v1`):

- `0`: success
- `2`: invalid arguments/config or missing `--yes`
- `3`: authentication required or pending device login (never opens a browser unless allowed)
- `4`: stale plan, dirty checkout, or conflicting edit
- `5`: unsupported plan schema version
- `6`: policy or connection gate blocked

What the planner rewrites automatically (preserving comments, YAML anchors, and fork safety):

- GitHub-hosted Linux labels (`ubuntu-latest`, `ubuntu-22.04`, `ubuntu-24.04`, `ubuntu-26.04`) to `mosaic-auto` (default) or a pinned standard Mosaic SKU (`mosaic-small`, `mosaic-medium`, `mosaic-large`, `mosaic-xlarge`, `mosaic-2xlarge`) with matching Ubuntu suffixes.
- macOS, Windows, `pull_request_target`, existing self-hosted groups, and dynamic `${{ ... }}` `runs-on` expressions stay untouched.

Roll back local edits or a local `mosaic/` branch cleanly:

```sh
mos runner migrate rollback --plan plan.json --expected-plan-id <sha256> --yes
mos runner migrate rollback --plan plan.json --expected-plan-id <sha256> --yes --delete-branch
```

## Connect GitLab CI

Register a GitLab group or project runner authentication token (`glrt-...`), configure the returned webhook URL and secret on **Job events**, and tag jobs with `mosaic-auto` (or any explicit `mosaic-*` size):

```sh
mos runner gitlab connect --name prod-gitlab --runner-token "$GITLAB_RUNNER_TOKEN" --url https://gitlab.com --group acme --allow-scope "acme/*"
mos runner gitlab list
mos runner gitlab remove <connection_id>
```

In `.gitlab-ci.yml`:

```yaml
test:
  tags:
    - mosaic-auto
  script:
    - npm ci && npm test
```

## Connect Buildkite

Register a Buildkite organization or cluster agent token, configure the returned webhook URL and signing secret for `job.scheduled` and `job.finished`, and target `queue: "mosaic-auto"` (or any `mosaic-*` size):

```sh
mos runner buildkite connect --name prod-buildkite --agent-token "$BUILDKITE_AGENT_TOKEN" --org acme --allow-scope "acme/*"
mos runner buildkite list
mos runner buildkite remove <connection_id>
```

In `.buildkite/pipeline.yml`:

```yaml
steps:
  - label: ":test_tube: Test"
    command: "npm ci && npm test"
    agents:
      queue: "mosaic-auto"
```

## Automatic caching and inspection

Caching is on by default (opt out with `mosaic-cache-bypass` or `mosaic-no-cache`):

- **Prebaked toolcache**: Node 20/22/24/26, Python 3.9 and 3.11-3.15, Go 1.22/1.26/1.27, Java 17/21, Rust, `pnpm`, `yarn`, `bun`, `uv`, `gh`, `aws`, `kubectl`, and `helm` are preinstalled in `/opt/hostedtoolcache`, so `actions/setup-*` resolves locally.
- **Automatic package stores**: Mosaic CI persists Cargo, Go, npm, pnpm, yarn, bun, pip, uv, Gradle, Maven, and sccache caches automatically on the local NVMe sticky volume (Gradle credentials remain ephemeral). Redundant `cache:` inputs on `actions/setup-*` can be removed (`mos runner migrate` emits an informational `REDUNDANT_SETUP_CACHE` warning when it detects them).
- **Managed Actions cache**: `actions/cache@v4` is transparently proxied within your organization's shared 100 GiB free cache allowance.
- **Docker layers and mirrors**: standard `docker build`, `docker buildx build`, and `docker/build-push-action@v6` reuse cached layers on `/var/lib/docker` when using `driver: docker` (do not use `driver: docker-container`), alongside pull-through Docker/OCI and `apt` mirrors.
- **Custom sticky disks**: use `mar-sticky-disk mount --path '<path>' --key '<key>' --github-output "$GITHUB_OUTPUT"` for custom paths with fork-PR isolation.

Inspect live jobs, run waterfalls, cross-run p50/p90/p95 timings, CPU/RAM right-sizing recommendations (Mode 1 for pinned SKUs or auditing `mosaic-auto`), and cache usage:

```sh
mos runner jobs --repo owner/repo
mos runner runs <run_id>
mos runner timings --repo owner/repo --days 14
mos runner rightsizing --repo owner/repo --days 14
mos runner caches
```

## Local workflow dry-runs

Run a `.github/workflows/*.yml` job directly against your local working tree in an ephemeral Mosaic Sandbox before pushing:

```sh
# Preview parsed jobs and steps without running
mos task --workflow .github/workflows/ci.yml --job test --dry-run

# Execute the job remotely with local changes (respects .gitignore and .mosaicignore)
mos task --workflow .github/workflows/ci.yml --job test --secret NPM_TOKEN
```

Untracked secret files (such as `.env` or private keys) are refused by default unless `--include-untracked` is explicitly passed.

## Test Insights, keyless OIDC, coverage, and sharding

Test Insights is included for all repositories with no separate enable step. It parses uploaded JUnit XML plus LCOV, Cobertura XML, and Go `coverprofile` reports in the gateway (no LLM calls, no extra sandbox compute) and posts failing, flaky, slowest tests, and PR patch coverage as a GitHub Check Run.

Upload from GitHub Actions without storing a `MOSAIC_API_TOKEN` secret by granting `permissions: id-token: write` (keyless GitHub OIDC is auto-detected when `MOSAIC_API_TOKEN` is unset; fork PRs and `pull_request_target` are rejected):

```sh
mos ci-insights upload junit.xml --coverage coverage/lcov.info || echo "Test Insights upload failed; continuing."
```

Inspect history or balance test files across parallel CI matrix shards with failure-first and changed-first ordering:

```sh
mos ci-insights summary --repo owner/repo --days 14

# Deterministic LPT duration-balanced sharding (falls back cleanly if history is unavailable)
mos ci-insights split --repo owner/repo --shard 1/4 --failed-first --changed-first "tests/**/*.py"
```

## CI Firewall

CI Firewall enforces outbound network allowlists across your organization's CI jobs with no workflow changes. Start in `audit_only`, inspect the contacted hostnames, then switch to `allowlist` (GitHub endpoints stay allowed by default):

```sh
# 1. Record hostnames contacted by CI jobs
curl -X PUT https://sandbox.mosaicos.com/v1/runner/egress \
  -H "Authorization: Bearer $MOSAIC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "audit_only"}'

# 2. Inspect observed domains
curl "https://sandbox.mosaicos.com/v1/runner/egress/audit?repository=owner/repo" \
  -H "Authorization: Bearer $MOSAIC_API_TOKEN"

# 3. Enforce an allowlist (up to 25 entries; supports hostnames, *.subdomains, host:port, public CIDRs)
curl -X PUT https://sandbox.mosaicos.com/v1/runner/egress \
  -H "Authorization: Bearer $MOSAIC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "allowlist", "allow": ["registry.npmjs.org", "pypi.org", "files.pythonhosted.org"]}'
```

Inspect or manage egress from the CLI with `mos runner egress --help`.

## CI Auto-Fix

CI Auto-Fix combines Tier 1 gateway flake detection and bounded auto-reruns ($0 compute, $0 LLM) with optional Tier 2 ephemeral Sandbox patch generation for deterministic lint, typecheck, and unit-test failures (patches touching `.github/workflows/` are always rejected):

```sh
# Tier 1 only: flake detection and bounded reruns
mos ci-agent enable --repo owner/repo

# Tier 1 + Tier 2: suggested patch comments (default) or draft fix PRs
mos ci-agent enable --repo owner/repo --autofix --mode comment
mos ci-agent enable --repo owner/repo --autofix --mode draft_pr --agent claude --byok-secret ANTHROPIC_API_KEY

# Inspect effective settings, confirmed flakes, and auto-fix runs
mos ci-agent status --repo owner/repo
mos ci-agent flakes --repo owner/repo --days 30
mos ci-agent runs --repo owner/repo
```

## Hosted CI Runner MCP

Connect coding agents to the CI-scoped Streamable HTTP MCP endpoint at `https://mcp.mosaicos.com?product=ci-runner` (exposes only the CI Runner tools instead of the full Mosaic catalog, including `getRunnerAnalyticsTimings` and `getRunnerAnalyticsRightsizing`). It supports browser OAuth 2.1 (RFC 9728/8414 discovery, dynamic client registration, PKCE S256) as well as static `MOSAIC_API_TOKEN` Bearer auth:

Claude Code (OAuth 2.1):

```sh
claude mcp add --transport http --scope user mosaic-ci 'https://mcp.mosaicos.com?product=ci-runner'
```

Codex:

```sh
codex mcp add mosaic-ci \
  --url 'https://mcp.mosaicos.com?product=ci-runner' \
  --bearer-token-env-var MOSAIC_API_TOKEN
```

Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "mosaic-ci": {
      "url": "https://mcp.mosaicos.com?product=ci-runner"
    }
  }
}
```

## Guardrails

- Never auto-merge migration PRs; open them as drafts on a `mosaic/` branch for human review.
- Never print, commit, or inline `MOSAIC_API_TOKEN` or provider secrets in workflow files or prompts.
- Do not combine `self-hosted`, `linux`, or `x64` with Mosaic hosted labels (`mosaic-auto`, `mosaic-small`, `mosaic-medium`, `mosaic-large`, `mosaic-xlarge`, `mosaic-2xlarge`).
- Parse `--json` or `--ndjson` output and exit codes instead of scraping human text.
