# Autocomplete

The autocomplete helper turns a partial address into suggestions, then a chosen suggestion into a full address. It debounces keystrokes, drops stale requests and caches recent suggestions. Each search runs in one country, set with `context`.

```ts title="autocomplete.ts"
import { createZenClient } from "@addresszen/sdk";
import { createAutocomplete } from "@addresszen/sdk/autocomplete";

const client = createZenClient({ apiKey: "ak_test" });
const autocomplete = createAutocomplete({ client });

const suggest = async (query: string, context: string) => {
  const hits = await autocomplete.find({ query, context });
  if (!hits) return; // superseded by a newer find, or canceled
  const hit = hits[0];
  if (!hit) return; // no matches
  const address = await autocomplete.retrieve({ hit });
  console.log(address.country_iso, address.line_1);
};

await suggest("123 Main St", "USA");
await suggest("100 Queen St W, Toronto", "CAN");

// Call when the input is removed or the component unmounts.
autocomplete.cancel();
```

## Find suggestions

Call `find` with `query` and any other [`findAddress`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/find-address) parameter, such as `context` or `limit`, in one object. It waits for typing to pause, then resolves to an array of hits. An empty array means nothing matched.

Set `context` to a three-letter ISO 3166-1 code, such as `USA`, `CAN` or `JPN`. Without it, the search uses your account's default country. To narrow results by ZIP or postal code, state, area or address type, see [filter and bias](https://docs.addresszen.com/docs/sdks/typescript/filter-and-bias).

A newer `find` resolves the previous pending call with `undefined` and aborts its request. `cancel()` does the same without starting another. Superseded calls never reject, so check for `undefined` and return early.

Show each hit's `suggestion` as it arrives. The API may change the suggestion format, so do not parse it.

## Switch country

Load the countries your key can search with [`keyAvailability`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/key-availability), show them in a picker, then pass the chosen code as `context`. Each key is licensed for its own set of countries. The check needs only the API key, so it can run in the browser.

```ts title="country-switch.ts"
import { createZenClient, keyAvailability } from "@addresszen/sdk";
import { createAutocomplete } from "@addresszen/sdk/autocomplete";

const apiKey = "ak_test";
const client = createZenClient({ apiKey });
const autocomplete = createAutocomplete({ client });

const { data } = await keyAvailability({ client, path: { key: apiKey } });
const { contexts, context } = data.result;
for (const country of contexts) console.log(country.emoji, country.description, country.iso_3);

// On a server, pass the country explicitly. In the browser, `context || "USA"` starts with the user's country.
let country = "USA";
await autocomplete.find({ query: "123 Main St", context: country });

// When the user picks another country, search again with its code.
country = "CAN";
await autocomplete.find({ query: "100 Queen St W, Toronto", context: country });
```

Each entry in `contexts` has `iso_3` (the `context` code), `iso_2`, `description`, `emoji` and `rgeo`. `rgeo` says whether the API offers reverse geolocation, finding addresses near a point, in that country. Autocomplete does not use it, so a country picker can ignore it. `context` is the licensed country that best matches the caller's IP address, or an empty string when none does. In the browser the caller is the user. On a server it is the server, so a server hosted in Canada gets `CAN` whoever the user is. Pass the country explicitly in server code.

## Retrieve an address

Pass a hit from `find` to `retrieve`, which calls [`retrieveAddress`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/retrieve-address) at once, without a debounce. Finding suggestions does not draw on your balance. Retrieving an address costs one lookup. The API rate limits, then suspends, keys that find suggestions without retrieving any.

The hit for `1010 Cauthen Ln` retrieves these values:

| Field | Value |
| --- | --- |
| `line_1` | `1010 Cauthen Ln` |
| `last_line` | `Alamogordo NM 88310-5631` |
| `city` | `Alamogordo` |
| `state` | `New Mexico`, the full name |
| `state_abbreviation` | `NM` |
| `zip_code` | `88310`, five digits |
| `zip_plus_4_code` | `88310-5631`, the full ZIP+4 |

Address verification differs: its `state` is `NM` and its `zip_code` is the full ZIP+4.

## Address format by country

`retrieve` returns every address in one US-shaped format, whatever the country: up to two address lines and US field names such as `zip_code`, `state` and `city`. A field the country's dataset does not carry is an empty string. `dataset` names the source, and `native` carries the dataset's raw record for every dataset except `usps`.

| Country | `dataset` | Source | Differences |
| --- | --- | --- | --- |
| United States | `usps` | [USPS ZIP+4](https://docs.addresszen.com/docs/data/usps) | No `native`. The USPS fields, such as `zip_plus_4_code` and `carrier_route_id`, are on the address itself |
| Canada | `cannar` | [Statistics Canada National Address Register](https://docs.addresszen.com/docs/data/cannar) | `language` is `en` or `fr`. Each address appears in one language only |
| Japan | `upujp` | [Universal Postal Union address file for Japan](https://docs.addresszen.com/docs/data/upujp) | The API indexes each address once per script, so one address can return three hits: kanji, hiragana and Hepburn romanization. `native.script` is `Hani`, `Hira` or `Latn` |

Narrow `native` on `dataset` to read a country's own fields, such as the prefecture of a Japanese address or the province of a Canadian one:

```ts title="native.ts"
import type { Address } from "@addresszen/sdk";

const region = (address: Address): string => {
  const native = address.native;
  if (native?.dataset === "upujp") return native.prefecture;
  if (native?.dataset === "cannar") return native.mail_prov_abvn;
  return address.state;
};
```

[Supported countries](https://docs.addresszen.com/docs/data/supported-countries) lists every country and its `context` code.

## Server-side typeahead

To keep your key off the page, have the browser call two routes on your server: one that suggests addresses on each pause in typing, and one that retrieves the chosen suggestion. Debounce in the browser.

Call `findAddress` and `retrieveAddress` directly on the server. Do not share one `createAutocomplete` helper across requests: a newer `find` supersedes the pending one, so one user's keystroke would cancel another user's search. Create the client at module scope, so each server process makes it once and every request shares it.

These Next.js route handlers return `502` for an API error and `404` for an unknown address. The suggest route is free. The retrieve route costs one lookup per call, so call it only when the user picks a suggestion. A hit's `id` can contain `|`, so encode it with `encodeURIComponent` before putting it in the path.

```ts title="app/api/suggest/route.ts"
import { ApiError, createZenClient, findAddress } from "@addresszen/sdk";

const client = createZenClient({ apiKey: process.env.ADDRESSZEN_API_KEY });

export async function GET(request: Request) {
  const params = new URL(request.url).searchParams;
  const query = params.get("q")?.trim();
  if (!query) return Response.json([]);
  try {
    const { data } = await findAddress({
      client,
      query: { query, context: params.get("country") ?? "USA" },
      signal: request.signal,
    });
    return Response.json(data.result.hits);
  } catch (error) {
    if (!(error instanceof ApiError)) throw error;
    return Response.json({ error: "Suggestions failed" }, { status: 502 });
  }
}
```

```ts title="app/api/addresses/[id]/route.ts"
import { ApiError, createZenClient, retrieveAddress } from "@addresszen/sdk";

const client = createZenClient({ apiKey: process.env.ADDRESSZEN_API_KEY });

export async function GET(_request: Request, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  try {
    const { data } = await retrieveAddress({ client, path: { address: id } });
    return Response.json(data.result);
  } catch (error) {
    if (!(error instanceof ApiError)) throw error;
    return Response.json({ error: error.message }, { status: error.status === 404 ? 404 : 502 });
  }
}
```

## Options

| Option | Default | Effect |
| --- | --- | --- |
| `debounceMs` | `100` | Milliseconds of quiet before `find` sends a request |
| `cache` | `{ max: 50, ttlMs: 60_000 }` | Size and lifetime of the suggestions cache. `false` disables it |

The cache belongs to one helper instance. Create a new client and helper when credentials change.

## Exported types

`@addresszen/sdk/autocomplete` exports `CreateAutocompleteOptions`, `Autocomplete`, `Hit`, `RetrievedAddress`, `FindInput` and `RetrieveInput` for typing your own wrappers.

## Errors

HTTP errors reject with [`ApiError`](https://docs.addresszen.com/docs/sdks/typescript/errors). Network failures reject with the runtime's native error. The helper does not cache failed requests. Pass `signal` to `find` or `retrieve` to abort a request yourself. The call then rejects with `AbortError`.

Framework consumers can use [TanStack Query](https://docs.addresszen.com/docs/sdks/typescript/react#tanstack-query) for query caching instead.

## Try it

Select **Find** to run the search. Edit the query in the code to try another.

```html
<button>Find</button>
<pre></pre>
```

```javascript
  import { createZenClient } from "@addresszen/sdk";
  import { createAutocomplete } from "@addresszen/sdk/autocomplete";

  const apiKey = "ak_test"; // Replace with your own API key
  const client = createZenClient({ apiKey });
  const autocomplete = createAutocomplete({ client });

  document.querySelector("button").addEventListener("click", async () => {
    const hits = await autocomplete.find({ query: "123 Main St" });
    document.querySelector("pre").textContent = JSON.stringify(hits, null, 2);
  });
```
