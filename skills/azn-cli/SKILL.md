---
name: azn-cli
description: >
  Drive the AddressZen API from the terminal — manage API keys (balance, usage,
  allowed-URL configs, lookup logs), verify US addresses, validate email
  addresses and phone numbers, and resolve specific addresses from partial
  queries via the `azn` CLI.
  Use when the user wants to inspect or update an AddressZen account, verify US
  addresses in bulk, validate emails or phone numbers, or pin down a specific
  address from a partial query. Always load this skill before running `azn` — it
  defines the non-interactive flag contract and output shape that keep agent
  runs deterministic.
license: SEE LICENSE IN LICENSE
metadata:
  author: addresszen
  source: https://github.com/addresszen/skills
  envVars:
    - name: AZN_API_KEY
      required: true
      description: AddressZen API key
    - name: AZN_USER_TOKEN
      required: false
      description: Required for private key endpoints (details, usage, logs, configs)
    - name: AZN_CONFIG_DIR
      required: false
      description: Directory holding credentials.json, ahead of XDG_CONFIG_HOME and the default
references:
  - auth.md
  - keys.md
  - verify.md
  - email.md
  - phone.md
  - find.md
  - doctor.md
---

# AddressZen CLI (`azn`)

## Installation

Requires Node.js 22 or later.

```bash
npm install -g @addresszen/cli
azn --version
```

## Agent Protocol

The CLI auto-detects non-TTY environments and emits JSON — no `--json` flag needed when piping or running headless.

**Rules for agents:**

- Supply ALL required flags. The CLI will NOT prompt when stdin is not a TTY.
- `-q / --quiet` suppresses any status output and implies `--json`.
- Exit `0` = success, `1` = error.
- Both success and error JSON go to **stdout** — parse it uniformly, then check for an `error` key and the exit code:
  ```json
  {"error":{"code":"...","message":"...","details":{}}}
  ```
- Destructive commands (e.g. `keys configs delete`) require `--yes` in non-TTY.
- Use env vars or flags. Never run `azn auth login` without flags: it prompts. To save a key for the user, run `azn auth login --api-key <k>`, which writes the credentials file without prompting.

## Authentication

Two credentials: `api_key` (required) and `user_token` (required for `/keys/*` reads, configs, updates). Resolution precedence — per credential:

| Priority | Source |
|---|---|
| 1 (highest) | `--api-key <k>` / `--user-token <t>` |
| 2 | `AZN_API_KEY` / `AZN_USER_TOKEN` env var |
| 3 (lowest) | `credentials.json` in `$AZN_CONFIG_DIR`, else `~/.config/addresszen/` (written by `azn auth login`) |

Missing api_key → error code `missing_api_key`. Missing user_token on a command that needs it → `missing_user_token`.

## Global Flags

| Flag | Description |
|------|-------------|
| `--api-key <k>` | Override API key for this invocation |
| `--user-token <t>` | Override user token |
| `--json` | Force JSON (auto in non-TTY) |
| `-q, --quiet` | Suppress status, implies `--json` |
| `--base-url <url>` | Override API base (diagnostics only) |

## Available Commands

| Group | Subcommands |
|---|---|
| `azn auth` | `login`, `logout`, `whoami` |
| `azn keys` | `get`, `context`, `details`, `datasets {update}`, `update`, `usage`, `logs`, `configs {list,get,create,update,delete}` |
| `azn verify` | Verify one US address, a file, stdin, or a CSV column (`--column`) |
| `azn email` | Validate one email, a file, or stdin |
| `azn phone` | Validate one phone number, a file, or stdin |
| `azn find` / `resolve` | Autocomplete with `--filter`, `--bias` and `--limit`, then resolve a suggestion id to a full address (paired; see `find.md`) |
| `azn doctor` | Check the environment, connectivity and whether the key works. First stop for a failing key (see `doctor.md`) |

Read the matching reference file for flags and example output.

## Error Codes

Every error is `{"error":{"code","message","details"}}` with exit `1`. An error from the API carries its HTTP status and API code in `details.status` and `details.api_code`; the [error codes guide](https://docs.addresszen.com/docs/guides/error-codes) lists the API codes.

| `code` | Cause | Next step |
|---|---|---|
| `missing_api_key` | No API key in a flag, the environment or the credentials file | Set `AZN_API_KEY` or pass `--api-key` |
| `missing_user_token` | The command needs a user token and none is set | Set `AZN_USER_TOKEN` or pass `--user-token` |
| `missing_argument` | A required argument is absent | Read `azn <command> --help` |
| `invalid_input` | A flag value, option or request the CLI or API rejected | `message` names the fault; `details.allowed` lists accepted values where there is a fixed set |
| `auth_failed` | HTTP 401. A lookup with a key the API does not recognise returns API code `4010` | Run `azn doctor` |
| `forbidden` | HTTP 403. The key or token may not do this | Check the key's permissions |
| `not_found` | HTTP 404. `keys get` and `auth whoami` return API code `4042` for a key that does not exist | Check the key or the id |
| `rate_limited` | HTTP 429 | Back off, then retry |
| `server_error` | HTTP 5xx | Retry |
| `network_error` | The request got no response or timed out | Check the connection, then run `azn doctor` |
| `write_failed` | The credentials file could not be written | Check the directory's permissions |
| `unexpected_error` | Anything else | Report it with the command and output |

One bad key gives two codes: `not_found` from the key commands and `auth_failed` from lookups. `azn doctor` reports both cases as `Key not found`.

## Common Pitfalls

- **`user_token` is separate from `api_key`.** `keys details`, `keys usage`, `keys logs`, `keys update`, and all `configs` writes require both.
- **`verify`, `email`, `phone` and `resolve` cost paid lookups.** `find` spends no lookup, but keys that autocomplete repeatedly without resolving are rate limited, then suspended: narrow with `--filter` rather than firing many queries.
- **Test `email` and `phone` for free.** The test values `test@iddqd.org` and `+12025550100` return a fixed result at no cost; use them to check an integration.
- **`--filter` / `--bias` keys are the API parameter names**, bias keys without `bias_`. A five digit ZIP is `postal_code_3`; `postal_code` is the full ZIP+4. An unknown key fails with `invalid_input` and lists the allowed keys in `details.allowed`.
- **`verify` / `email` / `phone` batch mode emits CSV** unless `--json` is passed; a single query always emits JSON.
- **Parse errors are JSON.** A missing argument (`azn find` with no query) returns `missing_argument`; an unknown option or command returns `invalid_input`.
- **`keys logs` emits raw CSV**, not JSON, and rejects `--json` / `-q` with `invalid_input`. Redirect to a file or pipe into your CSV tooling.
- **Credentials file is `0600`.** If your umask is unusual, `azn auth login` may fail with `write_failed`.

## Quick Examples

```bash
# Verify one US address (JSON to stdout)
azn verify "1600 Amphitheatre Pkwy, Mountain View, CA 94043"

# Batch verify
cat addresses.txt | azn verify --stdin

# Validate an email or phone number
azn email "test@iddqd.org"
azn phone "+12025550100" --carrier

# Batch validate emails to a CSV
cat emails.txt | azn email --stdin > emails.csv

# Find a specific address within a ZIP code and resolve it
ID=$(azn find "1600 amphitheatre" --filter postal_code_3=94043 | jq -r '.suggestions[0].id')
azn resolve "$ID"

# Inspect a key
azn keys details
```

## Beyond the CLI

The CLI has no command for place search or licensees. The `azn-api-integration` skill covers calling the API directly, every endpoint included.

## MCP server

An agent that needs address, email or phone lookups while it works, rather than a shell command, can connect to the MCP server at `https://api.addresszen.com/mcp` instead. The `azn-api-integration` skill covers it, as does <https://docs.addresszen.com/docs/guides/mcp>.
