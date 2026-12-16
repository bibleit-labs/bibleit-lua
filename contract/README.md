# Shared public contract

`openapi.json` is the public Bibleit OpenAPI contract used by the Go SDK.
The Lua metadata covers the 110 operations marked with the REST server and
retains all 151 schema definitions. Browser/OAuth endpoints have separate
handwritten clients.

The request and response fixtures in `fixtures/` are shared protocol examples
from [bibleit-go](https://github.com/bibleit-labs/bibleit-go). Actor IDs, tokens,
secrets and domains in fixtures are synthetic examples. Serialized server terms
are expectations only; clients never execute or evaluate them.

Update the metadata alongside contract changes and run `make check`. LuaUnit
verifies operation bindings and schema metadata against the checked-in contract.
Files remain independent of any sibling checkout.

The repository MIT license applies; see `docs/THIRD_PARTY_NOTICES`.

Run `make generate` after updating the pinned contract. The Lua-native generator
retains empty objects/arrays and JSON nulls, and `make check` verifies exact
regeneration. Grant response metadata references `OAuthGrantedScope`, which can
contain MCP-only staging/rename scopes; ordinary request `OAuthScope` remains
separate. Constructors preserve representation and do not confer permission or
perform runtime schema validation. Existing wire JSON and table shapes are unchanged.

The current snapshot includes optional publisher `delivery_status`. The
values `failed` and `exited_zero` describe local process exit. Missing
evidence leaves the outcome unknown even after confirmed shutdown.
Contract
SHA-256 `f7b17bc733e26403674f542a359d62d97b5265561c4d1b1a8302e2024adb26d7`.
Consumers validating responses against `models.schema` need the updated scope
catalogue before processing grants with publisher stop consent.

Workspace scope lists require `broadcast.get` and may include
`broadcast.setup.create`, `broadcast.setup.rename`, `broadcast.setup.default_scene`,
`broadcast.setup.save`, `broadcast.setup.delete`, `broadcast.event.create`,
`broadcast.event.attach`, `broadcast.event.test`, `broadcast.event.go_live`,
`broadcast.event.end` and `broadcast.publisher.stop`. Each write scope requires
its own consent for the selected workspace.
