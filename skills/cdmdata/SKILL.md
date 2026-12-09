---
name: cdmdata
description: Read CDM Kit energy meter data (raw/hourly/daily), electric/water data from the legacy system, and manage CDM Data API keys via the cdmdata MCP server. Use when the user asks about CDM kit data, energy meter readings, device data from dbs5.cplservice.com, legacy cust_id-based electric/water/on-off data from dbs7.cplservice.com, or CDM API key management.
---

# CDM Data

Use the `cdmdata` MCP server tools (`mcp__cdmdata__*`). It covers **two separate systems** — pick the right
tool set based on the identifier the user gives you:

| System | Identifier | Tool prefix | Base URL |
|---|---|---|---|
| Current | `device_id` | `cdmdata_*` | `https://dbs5.cplservice.com` (override with `CDMDATA_BASE_URL`) |
| Legacy | `cust_id` | `cdmdata_legacy_*` | `https://dbs7.cplservice.com` (override with `CDMDATA_LEGACY_BASE_URL`) |

They are different databases with different AK/SK — never pass a `device_id` to a `cdmdata_legacy_*` tool or
a `cust_id` to a `cdmdata_*` tool.

## Reading data (current, dbs5)

Tools: `cdmdata_getdata` (raw), `cdmdata_getdatahourly`, `cdmdata_getdatadaily`.

- `device_id` is required. If unknown, ask the user. Keys may be restricted to specific devices via `allowed_devices`.
- Always pass `limit` (max 1000) and `order: "datetime,desc"` for latest-first; default page size can be large.
- Date filters: `from`/`to` (dates, e.g. `2026-07-01`) or `from_time`/`to_time` (datetimes, e.g. `2026-07-07T00:00:00.000+0700`).
- `column`: comma-separated projection, e.g. `device_id,datetime,date,time,data`.
- `transform: "1"` flattens records; `format: "csv"` returns CSV.
- Response shape: `body.records.<collection>.columns` (array of column names) + `.records` (array of row arrays). The `data` column holds per-meter readings keyed by meter number (`"01"`–`"07"`), each with `energy`, `meterStatus`, `energy_used_status`.

## Reading data (legacy, dbs7)

Electric: `cdmdata_legacy_getdata` (raw), `cdmdata_legacy_getdata_hourly`, `cdmdata_legacy_getdata_daily`.
Water: `cdmdata_legacy_getdata_water`, `cdmdata_legacy_getdata_water_hourly`, `cdmdata_legacy_getdata_water_daily`.
On/off (remote-cutoff meters): `cdmdata_legacy_onoff_status` (read), `cdmdata_legacy_onoff_command` (write).

- `cust_id` is required on every call, including on/off. Keys may be restricted via `allowed_devices` (same `cust_id` list applies to all endpoints).
- Always pass `limit` (max 1000); default `order` is `tb_datetime,desc` for data endpoints, `cpl_rec_id,desc` for on/off.
- Date filters: `from`/`to` filter `tb_date`; `from_time`/`to_time` filter `tb_datetime`.
- `filter=field,op,value` for extra filtering (repeatable, ANDed with `cust_id`); `satisfy: "any"` ORs the extra filters together.
- No `transform`/`column`/`format`/`download` support here — unlike dbs5, this system doesn't have those params.
- `cdmdata_legacy_onoff_command` switches real power — always confirm the exact `cust_id`, meter and `on`/`off` with the user before calling it.
- `cdmdata_legacy_onoff_command` needs `command` (`on`/`off`); `meter_address`/`meter_id` are optional — omit both to command every meter under `cust_id`. Writes go to `status_on_off` immediately; `status_feedback_on_off` in the read response is what the meter reports back on its own.
- Electric raw response has one row per `cust_id` with up to ~256 numbered columns (`tb_kWh1`/`tb_status1` … `tb_kWh256`/`tb_status256`), not one row per meter.

## API key management (dbs5 only)

Tools: `cdmdata_apikey_create/list/get/usage/rename/update/revoke/delete`. These need `CDMDATA_ADMIN_TOKEN` set in the MCP server env; without it they fail with a clear error. There is no equivalent tool set for legacy (dbs7) keys — those are issued by that system's own web master, outside this MCP server.

- `secret_key` is returned only once at creation — show it to the user immediately, never store it in files.
- Prefer `revoke` over `delete`; check `cdmdata_apikey_usage` before deleting.
- Restrict customer keys with `allowed_devices`.

## Errors

- `403 Invalid API key`: key revoked/inactive, or device_id/cust_id not in `allowed_devices`.
- Legacy `cust_id is required` / `This cust_id is not allowed for this API key`: same idea as dbs5's device_id checks, worded differently.
- Missing env error: credentials not set in the MCP server registration (`CDMDATA_ACCESS_KEY`/`CDMDATA_SECRET_KEY` for dbs5, `CDMDATA_LEGACY_ACCESS_KEY`/`CDMDATA_LEGACY_SECRET_KEY` for legacy).
