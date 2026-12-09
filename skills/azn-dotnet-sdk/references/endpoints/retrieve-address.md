# `client.RetrieveAddressAsync()`

Returns the full address for an autocomplete suggestion id.

This is the charged step of address autocomplete. A successful retrieval decrements your lookup balance. An id which resolves to no address returns `404`.

Every address comes back in one US-shaped format, whatever country or dataset it came from: up to two address lines and US field names such as `zip_code`, `state` and `city`.

## Endpoint

`GET /autocomplete/addresses/{address}/usa`

See the [API reference](https://docs.addresszen.com/docs/api/retrieve-address) for this endpoint.

## Signature

```csharp
Task<UsaResolveAddressResponse> RetrieveAddressAsync(string address, RetrieveAddressParams? query = null, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `address` | `string` | yes | ID of address suggestion provided by the API to fully retrieve. |
| `query` | `RetrieveAddressParams` | no | Query parameters. Fields under [Query Parameters](#query-parameters). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query Parameters

Set these on the `query` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `licensee` | `string` | no | Uniquely identifies a licensee. |
| `filter` | `string` | no | Comma separated whitelist of address elements to return. |
| `tags` | `string` | no | A comma separated list of tags to query over. |
| `remove_firm` | `string` | no | Removes firm names from the address lines (`line_1`, `line_2`, ...). Outside the USA this covers organization and department names. Remaining lines move up. Useful when delivering to people rather than businesses. |

## Response

`UsaResolveAddressResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.addresszen.com/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.addresszen.com/docs/sdks/dotnet/errors).

## Example

```csharp title="retrieve-address.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test");

var response = await client.RetrieveAddressAsync("usps_Z108703633|123||1119");

Console.WriteLine(response.Result.Line1);
Console.WriteLine(response.Result.LastLine);
```
