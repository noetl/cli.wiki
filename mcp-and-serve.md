# MCP and agents on the local runtime and the daemon

Status: in PR ([noetl/cli#107](https://github.com/noetl/cli/pull/107), [noetl/cli#108](https://github.com/noetl/cli/pull/108)), not yet released. Requires noetl-tools 4.5 ([noetl/tools#118](https://github.com/noetl/tools/pull/118)).

The CLI covers all four MCP and agent directions. The same code runs under `noetl run` (local), under `noetl subscribe` (daemon), and on the cluster worker, because both outbound directions dispatch through noetl-tools.

| Direction | How |
|---|---|
| 1. A playbook calls an MCP server | `kind: mcp` step |
| 2. A playbook calls an external agent | `kind: agent` `framework: remote`, or `mcp_servers:` / `agents:` tool sources on `framework: claude` |
| 3. A playbook is an MCP server | `noetl serve` / `noetl subscribe --serve`: `POST /mcp` |
| 4. A playbook is an agent with callbacks | `noetl serve` / `noetl subscribe --serve`: `/api/agents/*` |

## `kind: mcp` (local)

```yaml
- step: read
  tool:
    kind: mcp
    endpoint: http://127.0.0.1:8765/mcp   # or server: <name> + NOETL_MCP_<NAME>_ENDPOINT / NOETL_MCP_URL
    tool: site_status
    arguments: { question: why }
    auth: mcp_token            # alias → bearer; or {type: bearer|basic|api_key, credential: alias}
    headers: { X-Tenant: acme }
    on_provider_error: fail    # fail | continue (default)
```

- Aliases resolve from the local credential store (`NOETL_CREDENTIAL_<ALIAS>`, then the 0600 file). There is no other fallback, and a missing alias is an error that names the variable.
- `server: mcp/<path>` with no endpoint is a cluster catalog reference. The local runtime still refuses it at load, naming the step, unless an endpoint env var covers it.
- The result is noetl-tools' MCP result. `sent_headers` lists header names only.

## `kind: agent` additions

- `framework: remote` with `remote: {endpoint, protocol: noetl|a2a, agent?, auth?, timeout?}` and `input:` makes one call to an external agent.
- `mcp_servers:` and `agents:` on `framework: claude`. The noetl-tools session answers those calls. `tools:` playbooks still run here as sub-playbooks. Source `auth.credential` aliases resolve from the local store.
- See the [tools wiki: agent tool](https://github.com/noetl/tools/wiki/agent-tool) for the wire details.

## `noetl serve`

```bash
noetl serve --playbooks ./playbooks [--listen 127.0.0.1:8765] [--token-file F] \
  [--callback-origin http://127.0.0.1:9000]… [--no-mcp] [--no-agents] [--max-concurrent 4]
```

| Route | |
|---|---|
| `POST /mcp` | `initialize`, `ping`, `tools/list`, `tools/call`. Notifications get 202. `mode: async` tools add `noetl.execution.status` / `.result` |
| `GET /api/agents`, `GET /api/agents/cards/*path` | agent cards |
| `POST /api/agents/send` | `{agent, input, callback_url?}` → `202 {task_id, status, callback_token?}` |
| `GET /api/agents/tasks/:id` | `{task_id, agent, status, result \| error}` |
| `GET /healthz` | always open |

The opt-in is the server's: `metadata.expose.mcp` (`tool`, `description`, `input_schema`, `mode`, `timeout`, `result_step`) and `metadata.expose.agent` (`card`, `input_schema` or the mcp one, `result_step`). The hand-written input schema is the argument allowlist. Arguments become `workload.*` verbatim, never rendered, with `{{` defanged. The directory is rescanned on every request, and files that can't be served show up under `not_served`.

### Guards, and what each prevents

| Guard | Prevents |
|---|---|
| A non-loopback `--listen` refuses to start without `--token-file` | an unauthenticated playbook runner on the network |
| Bearer compare is constant-time; `/healthz` is the only open route | token probing by timing |
| Callbacks only to `--callback-origin` origins, no redirects, a per-task random token | the server being used to reach arbitrary addresses (SSRF), and forged callbacks |
| Arguments are not template-rendered, and `{{` is defanged | a caller evaluating expressions against the runner's variables |
| Credential-named result fields (`password`, `token`, `secret`, `api_key`, …) masked | results echoing a secret |
| `--max-concurrent` slots, 503 beyond; at most 1024 tasks kept | unbounded memory and process fan-out |

Not durable: tasks live in memory and a restart loses in-flight ones.

## `noetl subscribe --serve`

`--serve ADDR [--serve-playbooks DIR] [--serve-token-file F] [--callback-origin O]…` runs the same listener for the daemon's lifetime. `--serve-playbooks` defaults to `--playbook-dir`, then to the spec's directory. The listener stops when the daemon stops.

## Validation

`tests/e2e/mcp_agents/run.sh` drives real processes on loopback: `noetl serve`, a timer daemon with `--serve`, a stub model, a stub A2A agent and a callback receiver. 25 of 25 checks pass, and every direction is exercised on both runtimes and across them.

## Related

[agent-steps](agent-steps) · [subscribe](subscribe) · [credentials](credentials) · ai-meta build plan: `docs/rfc/interop-missing-tools-build-plan.md`
