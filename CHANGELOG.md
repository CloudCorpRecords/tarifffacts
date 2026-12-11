# Changelog

## 0.1.0 (2026-12-10)

- First release: a forwarding client for the hosted com.fromerica.api/trade-data MCP server (v1.1.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `search_us_tariffs`, `get_us_tariff`, `get_us_exports_by_state`, `get_us_export_markets`, `verify_fmc_license`, `find_schedule_b`, `find_us_exporters` — the kept captured surface, 7 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `tarifffacts error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
