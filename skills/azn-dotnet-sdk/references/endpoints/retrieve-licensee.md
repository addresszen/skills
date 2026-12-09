# `client.RetrieveLicenseeAsync()`

Returns a licensee by its `sl_` key. A canceled or unknown licensee returns `404`.

## Endpoint

`GET /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.addresszen.com/docs/api/retrieve-licensee) for this endpoint.

This operation needs a Management Key. Pass it as the second argument to `new AddressZenClient(apiKey, managementKey)`, or set `ManagementKey` in the options; the client sends it in the `Authorization` header. See [setup](https://docs.addresszen.com/docs/sdks/dotnet/setup).

## Signature

```csharp
Task<LicenseeResponse> RetrieveLicenseeAsync(string key, string licensee, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `licensee` | `string` | yes | Uniquely identifies a licensee. |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query Parameters

_None._

## Response

`LicenseeResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.addresszen.com/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.addresszen.com/docs/sdks/dotnet/errors).

## Example

```csharp title="retrieve-licensee.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test", "uk_test");

var response = await client.RetrieveLicenseeAsync("ak_test", "sl_hk71kco54zGSGvF9eXXrvvnMOLLNh");

Console.WriteLine($"{response.Result.Name}: {response.Result.Key}");
```
