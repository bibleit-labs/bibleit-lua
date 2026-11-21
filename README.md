# Bibleit Lua client

Lua SDK for Bibleit REST resources, OAuth, browser authorization and SSH helpers.
Supports Lua 5.1–5.5 and LuaJIT 2.1.

```sh
luarocks install bibleit
```

Native dependencies require OpenSSL development headers.

```lua
local bibleit = require("bibleit")
local client = assert(bibleit.new_client(token))
local response, err = client:get_personal_identity()
if not response then error(tostring(err), 0) end
local identity, decode_err = response:decode()
response:close()
if not identity then error(tostring(decode_err), 0) end
print(identity.id)
```

Resource methods use snake_case names and positional path identifiers.
Close each response after reading it. See the
[API reference](docs/api.md), [parity inventory](docs/api-parity.md) and
[examples](examples).

From a checkout, use LuaRocks 3.13+ to run all tests, including TLS fixtures
(requires OpenSSL):

```sh
luarocks test
```

See [release packaging](docs/releasing.md) for building and publishing with the CLI.

Licensed under [MIT](LICENSE). See [third-party notices](docs/THIRD_PARTY_NOTICES).

## Live overlays (candidate)

REST `get_live_overlay` and `set_live_overlay` use the current Live ETag. Set
`{json={design_id="builtin-translation"}, if_match=etag}`; clear with an explicit
`dkjson.null` design ID. SSH has `get_live_overlay`, `set_live_overlay` and
`clear_live_overlay`, with the expected sequence required for writes. Large
int64 sequences may be supplied as decimal strings to avoid numeric rounding.
No helper retries stale writes, starts playback, or clears the retained queue.
These additive operations need the server candidate and are not a new published
SDK release. Existing read/update permissions and organization ownership apply.

REST overlay writes require an organization-bound credential with `live.update`;
personal REST Lives cannot select the organization design library. SSH continues
to enforce the actor’s current organization authority.
