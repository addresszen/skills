---
name: azn-api-integration
description: |
  Use when integrating the AddressZen API directly via HTTP.
  Covers authentication (header + query forms), address autocomplete (find
  and retrieve), address verification against USPS CASS, places, email and
  phone validation, key/licensee/config admin, the US-shaped Address model
  with its `dataset` and `native` (raw dataset record) fields, the `context`
  country parameter, filters and biases, error codes, rate limits, and common
  gotchas around allowed URLs. Also covers the MCP server at
  api.addresszen.com/mcp, which gives an agent address, email and phone
  tools directly.
license: SEE LICENSE IN LICENSE
metadata:
  author: addresszen
  version: "0.1.0"
  homepage: https://addresszen.com
  source: https://github.com/addresszen/skills
  openclaw:
    primaryEnv: ADDRESSZEN_API_KEY
    envVars:
      - name: ADDRESSZEN_API_KEY
        required: true
        description: API key. Get one at addresszen.com
inputs:
  - name: ADDRESSZEN_API_KEY
    description: API key for the AddressZen API
    required: true
references:
  - authentication.md
  - mcp.md
  - error-codes.md
  - endpoints/
  - data/
---

# AddressZen API

Direct HTTP integration with the AddressZen API. Supports multiple client libraries and language SDKs. Defaults to US addresses, with worldwide coverage selected per request.

## Quick Start (fetch)

```javascript
const key = process.env.ADDRESSZEN_API_KEY;
const base = 'https://api.addresszen.com/v1';
const headers = { Authorization: `Bearer ${key}` };

// Autocomplete step 1 (free): suggestions as the user types (US by default)
const query = encodeURIComponent('1600 Pennsylvania Ave');
const find = await fetch(`${base}/autocomplete/addresses?query=${query}`, { headers });
const { result: { hits } } = await find.json(); // [{ id, suggestion, urls }]

// Autocomplete step 2 (one lookup): retrieve a suggestion id as an Address
const id = encodeURIComponent(hits[0].id);
const retrieve = await fetch(`${base}/autocomplete/addresses/${id}/usa`, { headers });
const { result: address } = await retrieve.json();
console.log(address.line_1, address.city, address.state, address.zip_code);
```

Alternatively, pass `?api_key=...` in the query string instead of the header.

## Quick Start (verify)

```javascript
// Verify a typed address against USPS CASS
const response = await fetch(`${base}/verify/addresses`, {
  method: 'POST',
  headers: { ...headers, 'Content-Type': 'application/json' },
  body: JSON.stringify({ query: '1600 Pennsylvania Ave NW, Washington, DC 20500' }),
});
const { result } = await response.json();
if (result.count === 0) {
  // No match: result.match is null and the address fields are empty
} else {
  console.log(result.fit, result.confidence, result.zip_code);
}
```

## Quick Start (axios)

```javascript
import axios from 'axios';

const client = axios.create({
  baseURL: 'https://api.addresszen.com/v1',
  headers: {
    Authorization: `Bearer ${process.env.ADDRESSZEN_API_KEY}`,
  },
});

const { data } = await client.get('/autocomplete/addresses', {
  params: { query: '1600 Pennsylvania Ave' },
});
console.log(data.result.hits);
```

## Core Endpoints

- `GET /autocomplete/addresses` - Typeahead address search. Free; the retrieve step is the paid lookup
- `GET /autocomplete/addresses/{address}/usa` - Retrieve a suggestion `id` as a full `Address`. Every address, whatever its country or dataset, comes back in the same US-shaped format
- `POST /verify/addresses` - Verify and standardize an address against USPS CASS
- `GET /places` / `GET /places/{place}` - Place search and resolve
- `GET /emails`, `GET /phone_numbers` - Email and phone validation

See [`endpoints/`](./references/endpoints/) for one reference per operation, including key, licensee and config admin.

## MCP Server

`POST https://api.addresszen.com/mcp` exposes the API as five MCP tools: `verify_address`, `find_address`, `retrieve_address`, `validate_email` and `validate_phone`. Use it when a model needs addresses, emails or phone numbers checked while it works; use HTTP when you are writing application code.

Use `verify_address` first: the model usually holds the whole address. Fall back to `find_address` then `retrieve_address` when confidence is low, narrowing the candidates with filters and biases.

- MCP protocol revision `2026-07-28` only. Older clients are refused
- `Authorization: Bearer <key>` on every request, never the query string. A licensee sends `Bearer sl_...`
- A backend key: a key with Allowed URLs is refused with `4011`
- Each tool bills as the endpoint it mirrors. Refusals come back as tool results with `isError` and the API's error code

See [`mcp.md`](./references/mcp.md) for tool arguments, errors and a raw request.

### Documentation MCP server

`https://docs.addresszen.com/mcp` is a second MCP server that searches and reads these docs: `search_docs`, then `get_doc` with a result's URL. No key, no cost, and any MCP client connects, not only `2026-07-28` ones. Connect it while writing an integration to check an endpoint, a parameter or an error code against the current docs:

```bash
claude mcp add --transport http addresszen-docs https://docs.addresszen.com/mcp
```

## Filters, Biases and Context

- **`context`** - each search runs in one country. A missing or unrecognized `context` falls back to your account default. Example: `context=USA`
- **`dataset`** - narrows the search where a key has more than one dataset for a country
- **Filters** restrict results: `postal_code` (full ZIP+4), `postal_code_2` (three digit ZIP prefix), `postal_code_3` (five digit ZIP), `city`, `state`, `state_code`, `is_pobox`, `is_business`. Filters combine with `AND`; a comma-separated value accepts any of its terms (`postal_code_3=11225,11226`). At most 10 filter terms. An unmatched filter returns an empty set and an unknown filter name is ignored, neither costs a lookup
- **Biases** promote rather than restrict: prefix a filter name with `bias_` (`bias_state_code=NY,NJ`), or use `bias_lonlat` for proximity to a point. Unmatched addresses still appear, lower down. At most 5 bias terms

## Address Shape

- Every address is returned as `Address`, whatever dataset it came from: `line_1`, `line_2`, `last_line`, `city`, `state`, `state_abbreviation`, `zip_code`, `zip_plus_4_code` and the USPS delivery fields. See [`data/address.md`](./references/data/address.md)
- **`dataset`** names the source (`usps` by default). Fields a dataset does not carry are returned as empty strings (`""`), never `null`
- **`native`** is the raw dataset record, returned by Retrieve Address. Its shape depends on `dataset`: a `usps` address carries a [`UspsAddress`](./references/data/usps-address.md). Every record type has a reference under [`data/`](./references/data/), each with a field table and an example
- A suggestion's `suggestion` string is for display and may change format. Do not parse it; retrieve the address instead

## Verify Address

- Send `query` alone (the whole address), or the first line in `query` plus either `zip_code`, or `city` and `state`
- A match returns the standardized lines, `city`, `state`, ZIP+4, a `fit` and `confidence` score (0 to 1) and the CASS record in `match`: delivery point, DPV flags, carrier route, county, congressional district, coordinates. See [`data/usa-verify-match.md`](./references/data/usa-verify-match.md) and [`data/usa-cass-verified-address.md`](./references/data/usa-cass-verified-address.md)
- Verify defaults to the United States. Pass `context` (ISO 3166-1 alpha-3, e.g. `context=GBR`) as a query parameter to verify elsewhere. Outside the United States `match` is an [`Address`](./references/data/address.md), the Retrieve Address format with the raw record in `native`. `dataset` is present on every non-US match and absent from a CASS match: branch on it
- No match is still `200`, with `count: 0`, `match: null` and empty address fields. See [`data/usa-verify-no-match.md`](./references/data/usa-verify-no-match.md)
- In the United States every verification the CASS engine answers draws on your balance, matched or not; a query that cannot be parsed does not. Elsewhere only a match draws on your balance
- `401` means verification is not enabled on the key. `429` means the verification ran past 9.5 seconds and was aborted

## Critical Gotchas

- **Auth header format** - `Authorization: Bearer <your-key>`. Key management routes under `/keys/{key}` take the Management Key instead: `Authorization: Bearer uk_...`. Query-string `?api_key=...` also works. The older `Authorization: api_key="<your-key>"` form still works but is deprecated
- **API key restrictions** - default keys are restricted to specific domains. Ensure your domain is in the key's allowed list
- **Rate limits** - each IP is rate limited at 30 requests per second. Tripping the limit returns a 503. Autocomplete adds its own limit of 3,000 requests per 5 minutes per key and IP, reported in the `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers. Codes `4021` and `4026` (HTTP 402) are different: `4021` is the key's own daily or monthly lookup limit and `4026` is the per-IP lookup limit, both set in your key settings
- **Free find, paid retrieve** - suggestions cost nothing; retrieving one costs a lookup. Keys that find without ever retrieving are rate limited, then suspended
- **Retrieve by `id`** - pass the suggestion's `id` to the retrieve endpoint. An `id` that resolves to no address returns `404` (code `4048`)
- **Test email and phone** - `test@iddqd.org` on `/emails` and `+12025550100` on `/phone_numbers` (`%2B12025550100` in a URL) always return the same valid result. They cost no lookup and need no email or phone licence, so use them to test an integration
- **Error responses** - all errors are JSON with a numeric `code` and human-readable `message`. Check codes before retrying - see [`error-codes.md`](./references/error-codes.md)

## Reference Layout

- [`authentication.md`](./references/authentication.md) - header and query auth, key restrictions
- [`mcp.md`](./references/mcp.md) - MCP server: requirements, tools, billing, errors
- [`error-codes.md`](./references/error-codes.md) - error code catalogue with fixes
- [`endpoints/`](./references/endpoints/) - one reference per API operation: parameters, request body, curl samples, response schema, response example, status codes
- [`data/`](./references/data/) - one reference per data model (`Address`, the verify match, every `native` dataset record, suggestions, key admin) with field tables, an example and "used by" cross-links

## Full Spec

The complete OpenAPI spec is available at:

- npm: `@addresszen/openapi`
- web: <https://openapi.addresszen.com/openapi.yaml>

Reach for it when you need exhaustive parameter detail beyond what's in the endpoint references.

## Full documentation

The full AddressZen documentation - every guide, API reference, and integration - is available as a single file at [llms.txt](https://docs.addresszen.com/llms.txt). Point your agent there for anything this skill doesn't cover.
