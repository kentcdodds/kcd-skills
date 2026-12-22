---
name: prefer-local-kody-execute
description: >
  Prefer @kodycodes/cli@latest execute over hosted MCP execute for one-off
  modules and smoke tests when Node ≥22.19 and the CLI are available. Agents
  already on Kody MCP: cliCredentialBootstrap then CLI auth bootstrap (no second
  OAuth, no tokenCreate). Interactive humans: kody login. Scoped KODY_API_TOKEN
  remains for CI/headless. Use when running Kody execute from Cursor (including
  Cloud Agents), bootstrapping CLI credentials, or choosing local CLI vs Open
  API / MCP `api`.
---

# Prefer local CLI execute

When Node is 22.19 or newer, run one-off modules with
`npx @kodycodes/cli@latest execute`. The CLI runs locally by default. Do not use
hosted MCP `execute`. This skill and
[Local CLI execute](https://kody.codes/docs/local-execute)
(`guide:local_execute`) are the source of truth. Open API fallback:
[Open API](https://kody.codes/docs/open-api) (`guide:open_api`).

Local CPU is not counted as `execute` or `dynamic_worker_day`. Capabilities
called through the proxy still meter normally. Prefer `KODY_API_TOKEN` in the
environment over `--token` so the secret is not visible in process arguments.

## Command

Agents already on MCP: call `cliCredentialBootstrap` with a required lifetime
(single-task agents use `short`), then run the returned `cli_command` (it
already includes lifetime flags). Humans who can finish browser OAuth:
`npx @kodycodes/cli login` once. CI with no MCP session and no interactive
login: set `KODY_API_TOKEN` in the environment. Never paste a `kody_at_…` into
chat.

```json
{
	"operationId": "cliCredentialBootstrap",
	"params": { "lifetime": "short" }
}
```

```bash
npx @kodycodes/cli auth bootstrap --code 'kody_bc_…' --lifetime short
npx @kodycodes/cli@latest execute --code 'import { kody } from "kody:runtime"; export default async function main() { return await kody.metaGetCurrentUser({}) }'
```

Use a static `kody:@…` import to load a saved package locally.

## Failure

The CLI errors name the fix for a missing lifetime, a rejected bootstrap code,
and `insufficient_scope` (including `search:read`; scopes replace the defaults,
see
[ADR 0056](https://github.com/kody-hq/kody/blob/main/docs/contributing/decisions/0056-cli-credential-bootstrap.md)).
Follow the message. Judgment calls the CLI cannot make:

- Node is below 22.19, the CLI is missing, or the host cannot run workerd. Use
  Open API / MCP `api`, or fix the environment. Hosted MCP `execute` stays
  banned.
- While an MCP session exists, remint with `cliCredentialBootstrap` instead of
  switching to `kody login` or `tokenCreate`.
- Credential priority is `--token` / `KODY_API_TOKEN`, then the stored bootstrap
  token, then `kody login`.
