# NoETL CLI

`noetl` is the command-line client for the NoETL runtime. It runs
playbooks, registers credentials and catalog entries, manages
executions, and configures local connections to NoETL servers and
gateways.

This wiki is the developer / operator reference for the CLI. The
[in-repo README](https://github.com/noetl/cli/blob/main/README.md)
remains the quick-start; the pages here document each surface in
depth.

## Current release

Latest GitHub release: **[v6.4.5](https://github.com/noetl/cli/releases/tag/v6.4.5)**
(published 2026-11-30, 10:15 AM PT). `noetl-executor` is 0.15.3.

- **[v6.4.4](https://github.com/noetl/cli/releases/tag/v6.4.4)** ([#119](https://github.com/noetl/cli/pull/119),
  fixes [#112](https://github.com/noetl/cli/issues/112)): in `--runtime local`, a
  compound `when:` with `and` / `or` no longer fires when the condition is false.
- **v6.4.5** ([#120](https://github.com/noetl/cli/pull/120)): `when:` understands
  unary `not` and `not in`, and splits `and` / `or` only outside quotes and
  brackets. See [When conditions](when-conditions).

> **Note on binary names.** The release builds two interchangeable
> binaries from the same source tree: `noetl` and `ntl`. Examples
> in this wiki use `noetl`; substitute `ntl` if you installed that
> alias.

## What the CLI does

- Run a playbook (`noetl run`). `exec` is a hidden deprecated alias of `run`.
- Infra plan / drift / orphans / adopt over `kind: provider` resources
  ([`noetl provider`](provider)) — the Terraform-style CLI, local mode.
- Run a subscription listener standalone in local mode
  ([`noetl subscribe`](subscribe)).
- Run AI agent steps locally: `kind: agent` with `framework: claude` (API key)
  or `claude-code` (Claude subscription), tools as playbooks
  ([`kind: agent`](agent-steps)).
- Inspect executions (`noetl status`, `noetl list`).
- Manage the catalog (`noetl catalog list/register/explain`).
- Manage credentials and the keychain; locally, store aliases with
  [`noetl credential set|google|list|path`](credentials) for `agent` and
  `http` steps (`bearer` / `api_key` / `google_oauth`).
- Run database and cluster lifecycle operations
  (`noetl k8s deploy`, `noetl db init`).
- MCP and agents on the local runtime and daemon: `kind: mcp`, external agents, and `noetl serve` / `subscribe --serve` to expose playbooks as an MCP server and as agents ([MCP + agents](mcp-and-serve)).

## Connecting to a NoETL cluster

Pick the page that matches your situation:

| You want to … | Read |
|---|---|
| Connect to a public gateway with Auth0 SSO | [Connecting to a cluster](connecting-to-a-cluster) → "Gateway-authenticated path" |
| Connect to a remote in-cluster server over `kubectl port-forward` | [Connecting to a cluster](connecting-to-a-cluster) → "Port-forward path" + [`noetl context port-forward`](context-port-forward) |
| Connect to a local dev server (`noetl server` running locally) | [Connecting to a cluster](connecting-to-a-cluster) → "Direct path" |
| Bootstrap a new context from a gateway URL in one command | [`noetl context init --from-gateway`](context-init) |
| Tweak an existing context (e.g. paste in a new Auth0 client_id) | [`noetl context update`](context-update) |

## Context model

The CLI stores its server endpoints, Auth0 application metadata,
runtime preference, and optional kube fields under named **contexts**
in `~/.noetl/config.yaml`. One context is current; `noetl --context
<name> …` overrides it for a single command without changing the
current one.

- [Context model overview](context-model)
- [`noetl context add`](context-add) — create from CLI flags
- [`noetl context init --from-gateway`](context-init) — bootstrap from
  the gateway runtime contract
- [`noetl context update`](context-update) — patch fields in place
- [`noetl context port-forward`](context-port-forward) — managed
  `kubectl port-forward` daemon, one per context
- [`noetl context list / use / current / delete / set-runtime`](context-list-use-delete)

## Authentication

- [`noetl auth login`](auth-login) — gateway login paths
  (password grant, browser PKCE, callback paste, raw token)
- Browser PKCE pre-flight now prints the Auth0 dashboard URL so
  operators can verify the callback URL is allowlisted before the
  browser opens. See [`auth-login` → PKCE pre-flight hint](auth-login#pkce-pre-flight-hint).

## Global flags

- [`noetl --context <name>`](global-context-flag) — one-off context
  override (mirrors `kubectl --context` and `gcloud --account`).

## Exit codes

- [Exit codes](exit-codes) — includes the dedicated **77** for
  gateway-401 stale-token responses, so calling scripts can branch
  on "session expired" without parsing stderr.

## Distribution

| Channel | Detail |
|---|---|
| crates.io | `cargo install noetl` (also: [`noetl-executor`](https://crates.io/crates/noetl-executor), [`noetl-events`](https://crates.io/crates/noetl-events), [`noetl-arrow-cache`](https://crates.io/crates/noetl-arrow-cache), [`noetl-arrow-flight-client`](https://crates.io/crates/noetl-arrow-flight-client) — workspace members shared with noetl-worker and noetl-server) |
| Container | `docker pull noetl/cli:<tag>` |
| Linux package | See [apt wiki](https://github.com/noetl/apt/wiki) for the `apt` repo. |

## Architecture

- [`noetl-executor` workspace crate](executor-crate-architecture) —
  shared execution utilities; the events module is a 1-line
  re-export of `noetl-events` since 0.4.0.
- [`noetl-events` workspace crate](noetl-events) — wire-format
  event envelope every NoETL Rust binary emits.  Carved out of
  `noetl-executor::events` in EE-4
  ([noetl/ai-meta#49](https://github.com/noetl/ai-meta/issues/49))
  so noetl-server can link the canonical shape directly.

## Cross-references

- [noetl wiki](https://github.com/noetl/noetl/wiki) — the runtime the
  CLI talks to.
- [gateway wiki](https://github.com/noetl/gateway/wiki) — the
  authenticated path the CLI uses for remote clusters; the
  [`GET /api/runtime/contract`](https://github.com/noetl/gateway/wiki)
  endpoint is what `noetl context init --from-gateway` reads.
- [ops wiki](https://github.com/noetl/ops/wiki) — Kubernetes manifests
  and Helm install the CLI deploys.
- [Ephemeral Blueprints](https://github.com/noetl/docs/blob/main/docs/architecture/ephemeral_blueprints.md)
  — the architecture principle the CLI honors (gateway = gatekeeper,
  workers = atomic compute blocks, playbooks = ephemeral blueprints).
- [Releasing the executor member crate](Release-Member-Versions) — bump `executor/Cargo.toml` yourself; CI refuses otherwise (noetl/ai-meta#331)
- [Continuous Integration](continuous-integration) — the PR gate; why `member versions` running first makes every later step `skipped`, the two clippy `-A` entries and their reasons
