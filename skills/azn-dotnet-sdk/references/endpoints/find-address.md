# `client.FindAddressAsync()`

Returns address suggestions for a partial address, ranked by relevance. Use it to autofill an address form as the user types.

A suggestion is a display label and an `id`, not a full address. Retrieve the address with a second request to `/autocomplete/addresses/{id}/usa`. That second request is the one which decrements your lookup balance.

Autocomplete is not a free standalone resource. We rate limit, then suspend, keys that autocomplete without resolving suggestions.

Our address autocomplete JavaScript libraries add this to a form without calling the API directly.

## Coverage

Each search runs in one country, selected with `context`. A missing or unrecognized `context` falls back to your account default. Results come from the datasets enabled on your key: USPS ZIP+4 for the US and its territories, and the country datasets you license elsewhere. Where a key has more than one dataset for a country, `dataset` narrows the search.

## Filters

Filters restrict results, e.g. `state_code=NY` searches New York only. A filter which matches no address returns an empty set. An unrecognized filter name is ignored. Neither affects your lookup balance.

Filters combine with `AND` logic, so `state_code=CA&city=San Francisco` requires both. A comma-separated value combines terms for one filter, e.g. `postal_code_3=11225,11226,11238` accepts any of the three ZIP codes. Unless a parameter states otherwise, every filter takes multiple terms. The maximum is 10 filter terms.

## Address bias

Bias terms carry the `bias_` prefix and promote addresses rather than restricting the set, so unmatched addresses still appear, lower down. For example, `bias_state_code=NY,NJ` favors addresses in New York and New Jersey, and `bias_lonlat` favors addresses near a point. Invalid bias terms have no effect. Multiple bias terms are allowed unless stated otherwise, with a combined maximum of 5.

## Suggestion format

The suggestion string is subject to change. Present it to the user as it arrives rather than parsing it.

## Rate limiting and cost

The default rate limit is 3,000 requests per 5 minutes, counted per API key and IP address. The `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` headers report the current window.

Autocomplete requests do not draw on your balance. Resolving a suggestion to a full address does.

## Endpoint

`GET /autocomplete/addresses`

See the [API reference](https://docs.addresszen.com/docs/api/find-address) for this endpoint.

## Signature

```csharp
Task<AutocompleteResponse> FindAddressAsync(FindAddressParams? query = null, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `FindAddressParams` | no | Query parameters. Fields under [Query Parameters](#query-parameters). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query Parameters

Set these on the `query` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | no | The partial address string entered by the user to autocomplete. |
| `dataset` | `IReadOnlyList<string>` | no | Comma-separated list of datasets to search within. |
| `context` | `string` | no | Limits search results, typically within a country. |
| `limit` | `int` | no | Specifies the maximum number of records to retrieve. |
| `bias_lonlat` | `string` | no | Bias search to a geospatial circle determined by an origin and radius in meters. Max radius is `50000`. Uses the format bias_lonlat=[longitude],[latitude],[radius in meters]. Only one geospatial bias may be provided. |
| `bias_ip` | `string` | no | Biases search based on approximate geolocation of IP address. |
| `box` | `string` | no | Restrict search to a geospatial box determined by the "top-left" and "bottom-right" geolocations. |
| `postal_code` | `string` | no | Restrict results to addresses with a matching full postal code. Case, spaces and hyphens are ignored. For US addresses the full postal code is the nine digit ZIP+4 (`941021234`); filter on `postal_code_3` for a five digit ZIP. |
| `postal_code_2` | `string` | no | Restrict results to addresses whose postal code starts with the given segment. For US addresses this is the three digit ZIP prefix (sectional center), e.g. `941` for San Francisco. |
| `postal_code_3` | `string` | no | Restrict results to addresses with a matching short postal code. For US addresses this is the five digit ZIP code. |
| `city` | `string` | no | Restrict results to addresses in the named city, town or locality. Case, spaces and accents are ignored, so `San Francisco` and `sanfrancisco` match the same addresses. |
| `state` | `string` | no | Restrict results to addresses in the named state, province or region, e.g. `California`. Case and spaces are ignored. |
| `state_code` | `string` | no | Restrict results to addresses with a matching state or region code, e.g. the two letter USPS state abbreviation `CA`. Case is ignored. |
| `bias_postal_code` | `string` | no | Boost addresses with a matching full postal code (nine digit ZIP+4 for US addresses). Unmatched addresses still appear, ranked lower. |
| `bias_postal_code_2` | `string` | no | Boost addresses whose postal code starts with the given segment (three digit ZIP prefix for US addresses). |
| `bias_postal_code_3` | `string` | no | Boost addresses with a matching short postal code (five digit ZIP for US addresses). |
| `bias_city` | `string` | no | Boost addresses in the named city, town or locality. Case, spaces and accents are ignored. |
| `bias_state` | `string` | no | Boost addresses in the named state, province or region. |
| `bias_state_code` | `string` | no | Boost addresses with a matching state or region code, e.g. `CA`. |
| `is_pobox` | `string` | no | `true` restricts results to PO Box addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`P`). |
| `is_business` | `string` | no | `true` restricts results to business addresses; `false` excludes them. For US addresses this is derived from the USPS record type (`F`, a firm record). |

## Response

`AutocompleteResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.addresszen.com/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.addresszen.com/docs/sdks/dotnet/errors).

## Example

```csharp title="find-address.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test");

var response = await client.FindAddressAsync(new FindAddressParams { Query = "1010 Cauthen Ln", Limit = 5 });

foreach (var hit in response.Result.Hits)
{
    Console.WriteLine($"{hit.Id}: {hit.Suggestion}");
}
```
