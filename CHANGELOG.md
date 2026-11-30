# Changelog

## Unreleased

- Fixed `/.well-known/oauth-protected-resource` advertising `http://` when TLS
  ends at an ingress, which made MCP clients reject the server ("Protected
  resource ... does not match expected ..."). Added `PUBLIC_URL`
  (`config.publicUrl`) to set the advertised base URL explicitly and
  `FORWARDED_ALLOW_IPS` (`config.forwardedAllowIps`) to trust the proxy's
  `X-Forwarded-*` headers.

- Fixed the HTTP server stalling while RaaS answers slowly: the `/token` credential
  check and the per-request RaaS login and RPC in the dispatcher are synchronous
  (`httpx.Client`) but ran inside async handlers, so one slow RaaS call blocked the
  whole event loop (health probes, `/mcp`, other `/token` calls). A rejected login
  took ~30 s on a loaded RaaS and, with the Helm chart's default liveness probe
  (1 s timeout, 3 failures), got the pod restarted. They now run in worker threads
  (`asyncio.to_thread`); the stdio transport's shared client is unchanged.

- Migrated to the `mcp` python-sdk 2.x line (`mcp>=2.3.0,<3`, closes #9):
  tool handlers are now passed to the `Server` constructor (`on_list_tools` /
  `on_call_tool`), bearer-auth types are imported from
  `mcp.server.auth.provider`, and the in-process tests and release check use
  the unified `mcp.Client`. Removed the dependabot ignore rule for `mcp`
  major bumps.

- Extracted from the `mops` monorepo (`mops/salt/raas-mcp-server`) into a
  standalone repository.
- Replaced the `vcf_salt`/`SSEApiClient` runtime dependency with a vendored,
  self-contained `httpx`-based RaaS RPC client (`raas_mcp/raas_client.py`).
  raas-mcp no longer requires an internal-only package or an internal PyPI
  mirror to build or run.
- Fixed a latent bug where the VIDB JWT passthrough path
  (`connect_from_mapping({"auth_token": ...})`) silently dropped the JWT and
  never actually forwarded it to RaaS. Covered by a regression test in
  `tests/test_raas_client.py`.
- Added public-repo guardrails: `LICENSE` (Apache-2.0), `SECURITY.md`,
  `CONTRIBUTING.md`, `docs/ARCHITECTURE.md`, `docs/BUILDING.md`, and CI
  (lint + test matrix, release checks, Docker build validation, Helm
  validation).

## 0.1.0

- Initial implementation: stdio MCP server exposing the RaaS API catalog as
  MCP tools (spec 008), plus a Streamable HTTP transport for Kubernetes/VM
  deployment with opaque-token and VIDB JWT (OIDC SSO) authentication (spec
  010).
