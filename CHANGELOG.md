# Changelog

## 0.1.9 — 2026-12-18

- Expose optional publisher delivery status independently of confirmed shutdown. Missing evidence leaves delivery unknown.

## 0.1.8 — 2026-12-16

- Recognize separate workspace consent for stopping a Studio publisher and support up to twelve workspace scopes.

## 0.1.7 — 2026-12-15

- Recognize separate workspace consent for testing, going live and ending Studio events in MCP responses.

## 0.1.6 — 2026-12-14

- Recognize workspace consent for Studio event creation and attachment in MCP responses.

## 0.1.5 — 2026-12-11

- Recognize workspace consent for signed Studio Setup deletion in MCP responses.

## 0.1.4 — 2026-12-11

- Recognize workspace consent for signed Studio Setup saves in MCP responses.

## 0.1.3 — 2026-12-08

- Recognize signed default-scene edit consent in workspace responses. Ordinary OAuth request scopes are unchanged.

## 0.1.2 — 2026-11-30

- Recognize Studio draft creation and rename in workspace OAuth responses and preserve exact revision bounds when encoding JSON on older Lua runtimes.

## 0.1.1 — 2026-11-20

- Refresh the exported schema catalogue for explicitly consented MCP workspace
  reads: response-only `broadcast.get`, optional workspace probe metadata and
  bounded response models. Ordinary OAuth scopes and REST bindings are unchanged.
- Preserve legacy probe and expanded response representations without adding
  runtime validation, granting access or enabling Broadcast.

## 0.1.0

- Add all 21 Broadcast Studio REST operations and named models, synchronized
  with the canonical server contract (110 REST operations and 139 schemas).
- Add validated SSH Setup reads, signed-write transfer and durable receipt
  commands, channel/preflight inspection, event lifecycle and publisher controls.
- Preserve exact signed REST body bytes; document exact ETag revision handling
  beyond Lua's portable integer range. Constructors reject unsafe numeric revisions.
- Add bounded portable base64 and lifecycle projection decoding, preserving
  nullable channels and unknown fields without automatic retries or credential storage.
- Validate all supported Lua versions using checksum/commit-pinned upstream
  toolchains and retain full TLS/package checks without Ubuntu mirror dependencies.

## 0.0.2

- Separate owner-grant response `OAuthGrantedScope` from ordinary request
  `OAuthScope`. Response metadata includes MCP-only `live.queue.stage` and
  `live.rename`; ordinary request scope metadata remains unchanged.
- Refresh the pinned public contract and inventory to 89 REST bindings and 111
  schemas, including MCP issuer metadata and probe response definitions. Lua
  constructors retain the same wire table shape and do not confer permissions
  or perform runtime schema validation.
- Add reproducible Lua-native contract generation and an exact regeneration gate.
- Publish tagged source releases through GitHub Actions and expand the package
  description to describe Bibleit reading and sharing workflows.

## 0.0.1

- Use a standard root rockspec filename so bare `luarocks test` discovers it.
- Run SDK and TLS tests together through `luarocks test`, using LuaUnit.
- Use LuaUnit and native LuaRocks commands; remove custom tooling.
- Use dkjson directly as the sole JSON dependency; remove the SDK JSON module
  and public export. JSON values use the library's native representations.
- Preserve SSH integers outside the safe numeric range as decimal strings.
- Expose resource operations through `bibleit.new_client` and SSH helpers through
  `bibleit.new_ssh_client`, keeping transport implementations internal.
- Implement all 88 resource REST operations and metadata/constructors for 105 schemas.
- Add streaming HTTPS, structured errors, conditional/idempotent request options,
  lazy book pagination and versioned Live event polling.
- Add registered OAuth and official CLI browser credential exchange/revocation.
- Add validated SSH commands, finite response decoders and typed domain helpers.
- Add shared protocol fixtures and Lua 5.1–5.5/LuaJIT checks.
- Add LuaLS formatting, LuaRocks packaging and CLI publishing with temporary API keys.
