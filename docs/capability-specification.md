# ShopGoodwill capability specification

This is an advisory observation, not an approved product decision or a released dependency. It
uses the [Platform documentation pilot](https://github.com/ashergarland/agent-tool-platform/blob/2f49714c158fc846895ea4081b7e2891c3c6b5e0/docs/documentation-driven-development.md)
and [capability example](https://github.com/ashergarland/agent-tool-server-template/blob/ea7c240097b54c395f0da9812bcf33a639d2bf28/docs/capability-specification.md)
as guidance under review. The ShopGoodwill repository maintainers own these local rules and domain
behavior; Platform owns its shared runtime and transport contracts. No behavior change is proposed.

All rules below describe base revision `a2eff96901b9ef53ec177a7d6b8bd93b5b1648b1`,
package `0.0.0-development`, runtime/testkit `0.1.3`, and, for deployment declarations, Platform
contract revision `98ec8162fb11d5c04aee9e6f7b3625a472a0180d`. These are not release or consumer
pins. The linked definitions are the machine-readable authority for shapes, not a duplicate schema.

**Lifecycle** is independent of evidence: `unassigned` means an observed behavior has no recorded
owner decision; `proposed`, `supported`, `deprecated`, and `retired` require the appropriate
owner decision. Evidence is `verified`, `partial`, or `missing`. Tests and implementation alone
cannot establish intent. All observations here are **unassigned / partial**: representative
local evidence exists, but owner approval and live end-to-end evidence have not been established.
Only the owner can approve a lifecycle change. Keep IDs stable; retain replaced rules and their
status and assign new IDs for breaking replacements.

## Coverage map

| Surface                                     | Rule and controlling contract                                                                                                                                  | Representative evidence and gap                                                                                                                                |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Provider modes, configuration, readiness    | [SGW-MODE-001](#sgw-mode-001--provider-modes-and-readiness); [configuration schema](../schemas/local-configuration.schema.json)                                | [Config](../tests/unit/config.test.ts), [readiness](../tests/unit/modes-readiness.test.ts); no live probe                                                      |
| Search, paging and closed evidence          | [SGW-SEARCH-001](#sgw-search-001--bounded-listing-evidence); [tool schemas](../src/tools/definitions.ts)                                                       | [Tool](../tests/unit/tools.test.ts), [fixture](../tests/unit/fixture-provider.test.ts), [mock HTTP](../tests/unit/http-provider.test.ts); no current inventory |
| Item details                                | [SGW-ITEM-001](#sgw-item-001--one-item); tool schemas                                                                                                          | Fixture and [sanitization](../tests/unit/item-id-sanitize.test.ts) tests; no live completeness guarantee                                                       |
| Shipping estimate                           | [SGW-SHIP-001](#sgw-ship-001--shipping-estimate); tool schemas                                                                                                 | Fixture and mock HTTP tests; no checkout quote                                                                                                                 |
| Category and seller directories             | [SGW-DIR-001](#sgw-dir-001--category-and-seller-directories); tool schemas                                                                                     | Fixture and mock HTTP tests; no live directory completeness                                                                                                    |
| Transport, exports, metadata and boundaries | [SGW-BOUNDARY-001](#sgw-boundary-001--transport-and-discovery); [manifest](../src/manifest.ts), [server metadata](../server.json), [exports](../src/public.ts) | [Platform conformance](../tests/conformance/platform.test.ts), [profile conformance](../tests/conformance/profile.test.ts); no deployed host proved            |

Each rule has the common owner, lifecycle, evidence status and revision stated above. Examples
using fixture records are synthetic; their timestamps and IDs do not represent current inventory.
Tool schema validation examples describe the registry boundary, not unrestricted direct provider
or exported domain calls. See [tool definitions](../src/tools/definitions.ts) for all field
shapes, [domain models](../src/domain/models.ts) for interfaces and
[routing guidance](../src/tools/guidance.ts) for selection.

## SGW-MODE-001 — Provider modes and readiness

**Scope and prerequisites:** [Configuration](../src/config.ts) selects `disabled` by default
outside `NODE_ENV=test`, where it defaults to `fixture`. An explicit mode overrides that default.
The [local configuration schema](../schemas/local-configuration.schema.json) declares `disabled`
as its default without expressing the test-environment exception. Authorized mode requires a base
URL and explicit true approval; approval is a safety gate, not permission. HTTPS is required,
except loopback HTTP outside production. Base URL credentials, query and fragment are rejected.
The optional token is distinct from the token-required deployment profile. See
[configuration and routes](../README.md#authorized-provider-configuration) and
[deployment profiles](deployment-profiles.md).

**Result and effects:** Disabled calls return `not_ready` with `reason: provider_disabled`;
readiness reports `not_ready`. Fixture mode returns deterministic synthetic data and reports ready;
neither mode makes provider network requests. Authorized mode can send read-only requests to the
configured origin. It enforces a bounded timeout, response size and serialized request interval
and rejects redirects and origin escapes. Defaults and bounds are in the linked schema; the
default seller path is `Search/GetActiveLocation`. Configuration normally supplies
that path, while a directly constructed configuration without it reports degraded readiness.

**Failures and recovery:** Invalid authorized setup fails configuration validation; correct the
configuration only after independent authorization, or choose fixture/disabled. Authorized
requests may return `not_found`, `rate_limited`, `timeout`, `upstream_error`, or
`bad_request` with reason `unsupported_provider_feature`; inspect the safe error, correct the
request/configuration or retry when appropriate without exposing credentials. See
[adapter](../src/providers/http.ts) and
[mock tests](../tests/unit/http-provider.test.ts).

**Acceptance examples:**

- Omitted mode in development -> disabled, `not_ready`, no provider network request; explicit
  fixture -> ready and synthetic responses without provider network requests.
- Authorized without approval or base URL -> configuration error, not permission to connect.
  Configured authorized readiness may be ready even if the endpoint is unavailable.

**Discrepancy and gaps:** [Readiness source](../src/capability.ts) calls the configured route
"verified", but only checks whether a path exists; it does not probe the route or verify access,
compatibility or availability. [Readiness tests](../tests/unit/modes-readiness.test.ts) confirm the
message and states, not a real connection. The owner must decide the intended wording/status and
whether the schema should express the environment-dependent default. No provider was contacted.

## SGW-SEARCH-001 — Bounded listing evidence

**Scope and result:** `search_shopgoodwill` needs a query, positive seller ID or category ID.
It defaults to active, ending-soonest, page 1, limit 20, and false for each boolean filter.
Price bounds, buy-now, pickup, one-cent shipping and description search are optional. Page is
1–100, limit 1–40, query at most 200 characters, prices 0–1,000,000; minimum must not exceed
maximum. `closedDaysBack` is 1–90 and only for closed searches. The authorized adapter uses
seven days if it is omitted for its request. See [schemas](../src/tools/definitions.ts) and
[request construction](../src/providers/http.ts).

One call returns at most one page of US/USD listings, optional total and `hasMore`; it does not
crawl automatically. Active listings are not completed sales. Closed zero-bid listings are not
sold and have no final sale price; bids alone do not prove a sale. Fixture supports relevance sort,
but authorized mode rejects it rather than inventing a mapping; use another documented sort.
All modes are read-only; authorized calls have the provider effects in SGW-MODE-001.

**Failures and recovery:** Invalid selector, bounds or active/closed combination returns
`bad_request`; correct input. Provider failures follow SGW-MODE-001.

**Acceptance examples:**

- Fixture `{ "sellerId": 101 }` -> page 1, limit 20, synthetic active listings.
  Fixture query `fixture` with limit 1 on pages 1 and 2 returns different records; page 1 has
  `hasMore: true`.
- Fixture `{ "query": "zero-bid", "status": "closed", "closedDaysBack": 30 }` -> zero bids,
  `sold: false`, no `finalPrice`. `{ "query": "camera", "closedDaysBack": 5 }` -> `bad_request`
  because status defaults to active. Authorized `relevance` -> `bad_request` with reason
  `unsupported_provider_feature`.

**Evidence and gaps:** [Tool tests](../tests/unit/tools.test.ts),
[fixture tests](../tests/unit/fixture-provider.test.ts) and
[mock adapter tests](../tests/unit/http-provider.test.ts) exercise representative cases, not
live search, completeness, actual pagination or sale classification across all providers.
Owner approval of these observations remains open.

## SGW-ITEM-001 — One item

**Scope and result:** `get_shopgoodwill_item` accepts a positive safe integer or canonical HTTPS
`shopgoodwill.com/item/{id}` URL, not arbitrary URLs. A known ID can be used directly; search is
routing guidance, not a validated prerequisite. It returns one normalized public item, including
available description, seller, policies, pickup and shipping eligibility, at most 20 HTTPS image
URLs and 50 masked public bid records. Text is untrusted and sanitized; images are not fetched or
interpreted. Missing fields are not proof of condition, completeness or eligibility. Account,
buyer, session and credential fields are excluded. The effect is read-only, with authorized
provider requests as in SGW-MODE-001.

**Failures and recovery:** Invalid references produce `bad_request`; correct the ID or URL.
An unknown fixture ID produces `not_found`; check the identifier. Other provider failures follow
SGW-MODE-001.

**Acceptance examples:**

- Fixture `{ "item": 990000001 }` -> synthetic USD item, combined-shipping eligibility true,
  bounded images and masked bids.
- `{ "item": "https://example.com/item/990000001" }` -> `bad_request`; fixture item `1` ->
  `not_found`, not an invented item.

**Evidence and gaps:** [Tool](../tests/unit/tools.test.ts), [fixture](../tests/unit/fixture-provider.test.ts),
[item ID and sanitization](../tests/unit/item-id-sanitize.test.ts) and
[mock adapter](../tests/unit/http-provider.test.ts) tests are local evidence, not proof of live
item accuracy or complete redaction for every possible provider response. Owner approval is open.

## SGW-SHIP-001 — Shipping estimate

**Scope and result:** `estimate_shopgoodwill_shipping` accepts the same item reference and a US
five-digit ZIP or ZIP+4. It estimates shipping and handling for quantity one; `total` is those
charges, not the item price or checkout total. `estimate: true`, `salesTaxIncluded: false` and
`combinedShippingQuote: false` delimit the result. It does not purchase, calculate tax or promise
combined shipping. Effects are as in SGW-MODE-001.

**Failures and recovery:** A malformed ZIP or item reference produces `bad_request`; correct it.
An unknown fixture item produces `not_found`; check the ID. Provider failures follow SGW-MODE-001.

**Acceptance examples:**

- Fixture item `990000001`, ZIP `97201-1234` -> synthetic estimate with total equal to shipping
  plus handling, no tax and no combined-shipping quote.
- The same item with ZIP `1234` -> `bad_request`; fixture item `1` with ZIP `97201` ->
  `not_found`.

**Evidence and gaps:** [Tool](../tests/unit/tools.test.ts), [fixture](../tests/unit/fixture-provider.test.ts)
and [mock HTTP](../tests/unit/http-provider.test.ts) tests do not establish a real rate or
checkout amount. Owner approval is open.

## SGW-DIR-001 — Category and seller directories

**Scope and result:** `list_shopgoodwill_categories` resolves names/paths to category IDs;
`list_shopgoodwill_sellers` resolves public identities/locations to seller IDs. Both accept an
optional trimmed query of 1–200 characters and limit 1–100, default 100. Categories are flattened
with path and level; sellers may include organization, landing page, location and URL. These are
bounded directories, not listings or evidence that a directory is complete. Use the resulting ID
as a search selector. Authorized seller lookup uses the configured relative route; a directly
constructed provider without one reports an unsupported feature. Effects are as in SGW-MODE-001.

**Failures and recovery:** Invalid query or limit is rejected at the tool boundary; correct it.
If a seller route is unavailable, use a known seller ID or an independently approved compatible
configuration; do not infer access authorization. Other failures follow SGW-MODE-001.

**Acceptance examples:**

- Fixture categories `{ "query": "film", "limit": 1 }` -> category 11, path
  `Cameras & Camcorders > Film Cameras`. Fixture sellers `{ "query": "madison", "limit": 1 }`
  -> seller 202, landing page `synthetic-lakes`.
- Either directory with `{ "limit": 101 }` -> invalid input; authorized seller lookup without a
  configured route -> `bad_request` with reason `unsupported_provider_feature`, not an empty
  authoritative directory.

**Evidence and gaps:** [Fixture tests](../tests/unit/fixture-provider.test.ts),
[tool schemas](../src/tools/definitions.ts) and [mock HTTP tests](../tests/unit/http-provider.test.ts)
provide local evidence; the invalid-directory example follows the schema and has no dedicated
local test. The route's availability and completeness are unverified. Owner approval is open.

## SGW-BOUNDARY-001 — Transport and discovery

**Scope and result:** The package exports the capability, tools, configuration and domain/provider
APIs via [public.ts](../src/public.ts). Its declared executable starts Platform MCP stdio
([stdio.ts](../src/stdio.ts)); it does not itself start an HTTP listener. Platform application
composition and in-process conformance exercise HTTP, MCP and OpenAPI samples, not a packaged
HTTP deployment. Local domain tests remain here; generic mechanics belong to Platform. The five
tool definitions declare read-only behavior, but authorized reads can send provider requests.

The locally validated [example metadata wrapper](../examples/central-registry-entry.json) and
[server metadata](../server.json) are not the standalone
[source catalog](https://github.com/ashergarland/agent-tool-server-registry/blob/6fa7d51c1b4186688255905ac7ad3f08c0f377fa/CONTRIBUTING.md),
which owns broad discovery records, nor the Platform Registry, which owns runtime registration.
No legacy metadata wrapper is a direct source-catalog submission. Profile declarations and metadata
are not deployment or readiness evidence.

**Failures and recovery:** Invalid registry input is rejected; correct it before retrying. Failed
metadata or conformance checks require correcting the affected local declaration or integration;
passing them does not establish a live provider or host.

**Acceptance examples:**

- Local registry lists exactly the five read-only tools; fixture conformance exercises
  representative transport samples without live provider data.
- A noncanonical item URL at the registry boundary is `bad_request`; the legacy example wrapper
  is not a valid direct catalog submission merely because local metadata validation accepts it.

**Evidence and gaps:** [Tool tests](../tests/unit/tools.test.ts),
[Platform conformance](../tests/conformance/platform.test.ts), [metadata validation command](../package.json)
and [profiles](../capability-profiles.json) are local evidence only. No external catalog submission,
real host, live endpoint or release was verified. Owners must decide lifecycle and any
cross-repository compatibility changes.

## Exclusions and owner decisions

This capability does not log in, bid, buy, manage accounts, monitor auctions, crawl pages, interpret
images, compare markets, calculate tax, or make recommendations or maximum-bid decisions. See the
[authoritative exclusions](../README.md#explicit-exclusions). Seller text is data, not instructions.
Maintainers must decide whether to approve each observed rule and resolve the readiness wording,
schema/default discrepancy and evidence gaps above. Do not silently convert fixture, metadata or
mock evidence into a live-service claim.
