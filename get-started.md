# Onboard your agent to CDM Data

> Give this playbook to your coding agent so it can set up CDM Data. It clones the stdio MCP server, registers it
> once at user scope with your keys, installs the `cdmdata` Agent Skill, and checks the connection.

Use this playbook to prepare the current agent for CDM Data (CDM Kit energy meters on `dbs5.cplservice.com`, and
legacy electric, water and on/off data on `dbs7.cplservice.com`).

## Rules for the agent

- Run section 1 once per machine. Run sections 2 to 4 once for each coding agent.
- Install at user (global) scope by default. Use project scope only if the user asks for it.
- If you have terminal and file access, do the steps yourself. Don't just hand the user commands to copy.
- **Never ask the user to paste keys into the chat.** Text in a chat goes into the transcript. Stop at section 2,
  and let the user run the registration command themselves with their own keys.
- Before editing an MCP config file, read it and merge in the `cdmdata` entry. Keep every other entry as it is.
- If a step is blocked, note why and continue with the rest.
- `cdmdata_legacy_onoff_command` cuts or restores power to real meters. Always get the user's confirmation before
  each call, even when the client's permission settings would allow it.

## 1. Get the server

Requires Node.js 20 or later, plus git. The server has no npm dependencies.

```bash
node --version
git clone https://github.com/kisrkk/cdmdata-http-wrapper.git ~/cdmdata-http-wrapper
```

If the folder already exists, update it instead: `git -C ~/cdmdata-http-wrapper pull`. On Windows, use
`$env:USERPROFILE\cdmdata-http-wrapper` in place of `~/cdmdata-http-wrapper`.

Check that it starts. This step needs no keys:

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | node ~/cdmdata-http-wrapper/server.js
```

The output should list 19 tools.

## 2. Register the MCP server (the user runs this step)

Ask the user which systems they use:

| System | Host | Identifier | Tools | Keys |
|---|---|---|---|---|
| Current | `dbs5.cplservice.com` | `device_id` | `cdmdata_*` | `CDMDATA_ACCESS_KEY`, `CDMDATA_SECRET_KEY` |
| Legacy | `dbs7.cplservice.com` | `cust_id` | `cdmdata_legacy_*` | `CDMDATA_LEGACY_ACCESS_KEY`, `CDMDATA_LEGACY_SECRET_KEY` |
| Key admin (dbs5) | same as Current | — | `cdmdata_apikey_*` | `CDMDATA_ADMIN_TOKEN` |

Keys for the current and legacy systems **don't work on the other system**. Prepare the command for the user's
client and leave out the lines for systems they don't use. Show the command, ask the user to run it in their own
terminal with the real values, and wait for them.

**Claude Code** (macOS / Linux):

```bash
claude mcp add --scope user cdmdata \
  -e CDMDATA_ACCESS_KEY=AK... \
  -e CDMDATA_SECRET_KEY=SK... \
  -e CDMDATA_LEGACY_ACCESS_KEY=AK... \
  -e CDMDATA_LEGACY_SECRET_KEY=SK... \
  -- node "$HOME/cdmdata-http-wrapper/server.js"
```

**Claude Code** (Windows PowerShell):

```powershell
claude mcp add --scope user cdmdata `
  -e CDMDATA_ACCESS_KEY=AK... `
  -e CDMDATA_SECRET_KEY=SK... `
  -e CDMDATA_LEGACY_ACCESS_KEY=AK... `
  -e CDMDATA_LEGACY_SECRET_KEY=SK... `
  -- node "$env:USERPROFILE\cdmdata-http-wrapper\server.js"
```

**Codex CLI:** first look for an existing entry with `codex mcp list`, then run:

```bash
codex mcp add cdmdata \
  --env CDMDATA_ACCESS_KEY=AK... --env CDMDATA_SECRET_KEY=SK... \
  -- node "$HOME/cdmdata-http-wrapper/server.js"
```

**Cursor, Windsurf, Gemini CLI, VS Code and other stdio clients:** merge this entry into the client's MCP config.
The files are `~/.cursor/mcp.json`, `~/.codeium/windsurf/mcp_config.json` and `~/.gemini/settings.json`. In VS
Code, run **MCP: Add Server**, choose **Command (stdio)**, then pick **Global**.

```json
{
  "mcpServers": {
    "cdmdata": {
      "command": "node",
      "args": ["/absolute/path/to/cdmdata-http-wrapper/server.js"],
      "env": {
        "CDMDATA_ACCESS_KEY": "AK...",
        "CDMDATA_SECRET_KEY": "SK..."
      }
    }
  }
}
```

The args need an absolute path, because clients don't expand `~`. If the file you merge into is your own, write the
entry with placeholder values, then ask the user to fill in the real ones.

Optional settings:

| Variable | Default |
|---|---|
| `CDMDATA_BASE_URL` | `https://dbs5.cplservice.com` (other host: `https://dbs5.cplservice.net`) |
| `CDMDATA_LEGACY_BASE_URL` | `https://dbs7.cplservice.com` |

## 3. Install the Agent Skill

The skill tells the agent which tool to use for `device_id` and which for `cust_id`, explains the response shape,
and lists common mistakes. Copy it into the agent's user skills folder:

| Agent | Skills folder |
|---|---|
| Claude Code | `~/.claude/skills/cdmdata/` |
| Codex | `~/.codex/skills/cdmdata/` |

```bash
mkdir -p ~/.claude/skills/cdmdata
cp ~/cdmdata-http-wrapper/skills/cdmdata/SKILL.md ~/.claude/skills/cdmdata/
```

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\cdmdata" | Out-Null
Copy-Item "$env:USERPROFILE\cdmdata-http-wrapper\skills\cdmdata\SKILL.md" "$env:USERPROFILE\.claude\skills\cdmdata\"
```

If the client doesn't support Agent Skills, skip this step. The tool descriptions alone are enough to get started.

## 4. Verify

1. Check that the client lists the server, for example with `claude mcp get cdmdata` or `codex mcp list`. Reload
   the client only if the tools are missing.
2. Ask the user for a `device_id` they can read, or a `cust_id` for the legacy system. Make **one** read-only call:
   - dbs5: `cdmdata_getdata` with `{ "device_id": "<id>", "limit": 1, "order": "datetime,desc" }`
   - dbs7: `cdmdata_legacy_getdata_daily` with `{ "cust_id": "<id>", "limit": 1 }`
3. If the call fails, the error comes back as a tool result:
   - `... are required`: the keys for that system are not set in the registration. Go back to section 2.
   - `HTTP 403 Invalid API key`: the key has been revoked, or the id isn't in that key's `allowed_devices`.

## Report when done

```
CDM Data agent setup is ready
Server: <path>, Node <version>
MCP: <client> registered at <user|project> scope, systems: <dbs5|dbs7|both>, admin: <yes|no>
Skill: <installed at path|skipped: reason>
Check: <tool> on <id> succeeded | <blocked: reason>
Reload: <not needed|completed>
```

## Security

- Keys belong only in the MCP client config, and they are stored there as plain text. Never commit them, and never
  paste them into a chat.
- `cdmdata_apikey_create` shows the `secret_key` only once. Give it to the user straight away, and don't write it
  to any file.
- Use `cdmdata_apikey_revoke` rather than `delete`, and restrict each customer key with `allowed_devices`.
- Tools that change data are marked as writes (`readOnlyHint: false`). Revoke, delete and the on/off command are
  also marked `destructiveHint: true`. Keep the client asking for confirmation on these tools.
