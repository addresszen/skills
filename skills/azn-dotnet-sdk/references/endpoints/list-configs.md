# `client.ListConfigsAsync()`

Returns every configuration stored against a key, oldest first.

## Endpoint

`GET /keys/{key}/configs`

See the [API reference](https://docs.addresszen.com/docs/api/list-configs) for this endpoint.

This operation needs a Management Key. Pass it as the second argument to `new AddressZenClient(apiKey, managementKey)`, or set `ManagementKey` in the options; the client sends it in the `Authorization` header. See [setup](https://docs.addresszen.com/docs/sdks/dotnet/setup).

## Signature

```csharp
Task<ConfigsResponse> ListConfigsAsync(string key, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query parameters

_None._

## Response

`ConfigsResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.addresszen.com/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.addresszen.com/docs/sdks/dotnet/errors).

## Example

```csharp title="list-configs.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test", "uk_test");

var response = await client.ListConfigsAsync("ak_test");

foreach (var config in response.Result.Configs)
{
    Console.WriteLine($"{config.Name} updated {config.UpdatedAt}");
}
```
