# CDM Data HTTP MCP Wrapper

Minimal stdio [MCP](https://modelcontextprotocol.io) server for the CDM Data HTTP API. Covers **two separate
systems** that happen to share the same wrapper:

| System | Host | Query key | Tool prefix |
|---|---|---|---|
| Current | `dbs5.cplservice.com` | `device_id` | `cdmdata_*` |
| Legacy | `dbs7.cplservice.com` | `cust_id` | `cdmdata_legacy_*` |

AK/SK for the two systems are **not interchangeable** — each needs its own env vars (see below).

Zero npm dependencies — a single `server.js` using Node 20+ built-in `fetch`.

> **Quick setup with a coding agent:** hand it [`get-started.md`](get-started.md) — e.g. *"Set up CDM Data. Fetch
> https://raw.githubusercontent.com/kisrkk/cdmdata-http-wrapper/main/get-started.md and follow it."*

## Tools

Current (dbs5, `device_id`):

| Tool | Description | Auth |
|------|-------------|------|
| `cdmdata_getdata` | Raw CDM kit data | AK/SK |
| `cdmdata_getdatahourly` | Hourly aggregated data | AK/SK |
| `cdmdata_getdatadaily` | Daily aggregated data | AK/SK |
| `cdmdata_apikey_create` / `list` / `get` / `usage` / `rename` / `update` / `revoke` / `delete` | API key management | Admin token |

Legacy (dbs7, `cust_id`):

| Tool | Description | Auth |
|------|-------------|------|
| `cdmdata_legacy_getdata` | Raw electric data | Legacy AK/SK |
| `cdmdata_legacy_getdata_hourly` | Hourly electric data | Legacy AK/SK |
| `cdmdata_legacy_getdata_daily` | Daily electric data | Legacy AK/SK |
| `cdmdata_legacy_getdata_water` | Raw water (m³) data | Legacy AK/SK |
| `cdmdata_legacy_getdata_water_hourly` | Hourly water data | Legacy AK/SK |
| `cdmdata_legacy_getdata_water_daily` | Daily water data | Legacy AK/SK |
| `cdmdata_legacy_onoff_status` | Read remote-cutoff meter on/off status | Legacy AK/SK |
| `cdmdata_legacy_onoff_command` | Send on/off command to a remote-cutoff meter | Legacy AK/SK |

Legacy tools do not have API key management — those keys are issued separately by the legacy system's web
master, not through this wrapper's admin tools.

## Requirements

- Node.js 20+
- CDM Data access key / secret key — dbs5 (`CDMDATA_ACCESS_KEY`/`CDMDATA_SECRET_KEY`), dbs7 legacy
  (`CDMDATA_LEGACY_ACCESS_KEY`/`CDMDATA_LEGACY_SECRET_KEY`), or both, depending which tools you need
- Admin token (only for dbs5 API key management tools)

## Install from GitHub

```bash
git clone https://github.com/kisrkk/cdmdata-http-wrapper.git
cd cdmdata-http-wrapper
```

### 1. Register the MCP server (Claude Code)

macOS / Linux:

```bash
claude mcp add -s user cdmdata \
  -e CDMDATA_BASE_URL=https://dbs5.cplservice.com \
  -e CDMDATA_ACCESS_KEY=AK... \
  -e CDMDATA_SECRET_KEY=SK... \
  -- node "$(pwd)/server.js"
```

Windows (PowerShell):

```powershell
claude mcp add -s user cdmdata `
  -e CDMDATA_BASE_URL=https://dbs5.cplservice.com `
  -e CDMDATA_ACCESS_KEY=AK... `
  -e CDMDATA_SECRET_KEY=SK... `
  -- node "$PWD\server.js"
```

Add `-e CDMDATA_ADMIN_TOKEN=...` if you need the API key management tools. Add
`-e CDMDATA_LEGACY_ACCESS_KEY=AK... -e CDMDATA_LEGACY_SECRET_KEY=SK...` (and optionally
`-e CDMDATA_LEGACY_BASE_URL=https://dbs7.cplservice.com`) if you also need the `cdmdata_legacy_*` tools.

Verify:

```bash
claude mcp get cdmdata
```

`-s user` makes the server available in all your projects. Use `-s project` to scope it to one repo instead.

### 2. Install the Agent Skill (Claude Code)

The skill teaches Claude how to use the tools (parameters, response shape, pitfalls).

macOS / Linux:

```bash
mkdir -p ~/.claude/skills/cdmdata
cp skills/cdmdata/SKILL.md ~/.claude/skills/cdmdata/
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\cdmdata" | Out-Null
Copy-Item skills\cdmdata\SKILL.md "$env:USERPROFILE\.claude\skills\cdmdata\"
```

Restart Claude Code, then ask e.g. *"อ่านข้อมูลล่าสุดของ device 0004236908"* (dbs5) or
*"อ่านข้อมูลไฟฟ้าล่าสุดของ cust_id 270000005"* (legacy dbs7) — the `cdmdata` skill and tools load automatically.

### Other MCP clients

Any stdio MCP client works. Generic config:

```json
{
  "mcpServers": {
    "cdmdata": {
      "command": "node",
      "args": ["/path/to/cdmdata-http-wrapper/server.js"],
      "env": {
        "CDMDATA_BASE_URL": "https://dbs5.cplservice.com",
        "CDMDATA_ACCESS_KEY": "AK...",
        "CDMDATA_SECRET_KEY": "SK...",
        "CDMDATA_LEGACY_ACCESS_KEY": "AK...",
        "CDMDATA_LEGACY_SECRET_KEY": "SK..."
      }
    }
  }
}
```

## Environment

| Variable | Required | Description |
|----------|----------|-------------|
| `CDMDATA_BASE_URL` | no | Default `https://dbs5.cplservice.com` (alt: `https://dbs5.cplservice.net`) |
| `CDMDATA_ACCESS_KEY` | `cdmdata_*` tools | `AK...` access key (dbs5) |
| `CDMDATA_SECRET_KEY` | `cdmdata_*` tools | `SK...` secret key (dbs5) |
| `CDMDATA_ADMIN_TOKEN` | admin tools | Bearer token for dbs5 API key management |
| `CDMDATA_LEGACY_BASE_URL` | no | Default `https://dbs7.cplservice.com` |
| `CDMDATA_LEGACY_ACCESS_KEY` | `cdmdata_legacy_*` tools | `AK...` access key (dbs7, separate from the dbs5 key) |
| `CDMDATA_LEGACY_SECRET_KEY` | `cdmdata_legacy_*` tools | `SK...` secret key (dbs7, separate from the dbs5 key) |

## Usage examples

Read latest record:

```json
{ "device_id": "0004236908", "limit": 1, "order": "datetime,desc" }
```

Daily data for a month:

```json
{ "device_id": "0004236908", "from": "2026-07-01", "to": "2026-07-31", "limit": 100 }
```

Create a restricted API key (admin):

```json
{ "name": "customer billing integration", "allowed_devices": ["0004236908"] }
```

Legacy (dbs7) — daily electric data for a `cust_id`:

```json
{ "cust_id": "270000005", "from": "2026-07-01", "to": "2026-07-31", "limit": 100 }
```

Legacy on/off command for one meter under a `cust_id`:

```json
{ "cust_id": "270000005", "meter_address": "NS8888666796", "command": "off" }
```

## Smoke test

```bash
CDMDATA_ACCESS_KEY=AK... CDMDATA_SECRET_KEY=SK... node server.js <<'EOF'
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"cdmdata_getdata","arguments":{"device_id":"0004236908","limit":1}}}
EOF
```

Legacy:

```bash
CDMDATA_LEGACY_ACCESS_KEY=AK... CDMDATA_LEGACY_SECRET_KEY=SK... node server.js <<'EOF'
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"cdmdata_legacy_getdata_daily","arguments":{"cust_id":"270000005","limit":1}}}
EOF
```

## Security notes

- Never commit real keys. Keys live only in your MCP client config / env.
- `secret_key` is returned once at key creation — it cannot be retrieved again.
- Prefer `cdmdata_apikey_revoke` over `delete`; revoked keys fail with `403 Invalid API key`.
- Restrict customer keys with `allowed_devices`.
