# `client.UpdateConfigAsync()`

Replaces a configuration's payload and returns the updated configuration. The name is fixed at creation.

## Endpoint

`POST /keys/{key}/configs/{config}`

See the [API reference](https://docs.addresszen.com/docs/api/update-config) for this endpoint.

This operation needs a Management Key. Pass it as the second argument to `new AddressZenClient(apiKey, managementKey)`, or set `ManagementKey` in the options; the client sends it in the `Authorization` header. See [setup](https://docs.addresszen.com/docs/sdks/dotnet/setup).

## Signature

```csharp
Task<ConfigResponse> UpdateConfigAsync(string key, string config, UpdateConfigBody body, CancellationToken cancellationToken = default)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `config` | `string` | yes | User-provided configuration object name. |
| `body` | `UpdateConfigBody` | yes | The JSON request body. Fields under [Request body](#request-body). |
| `cancellationToken` | `CancellationToken` | no | Cancels the request. |

## Query parameters

_None._

## Request body

Set these on the `body` argument. Each property is the name in PascalCase, such as `PostTown` for `post_town`; required fields are constructor arguments. A property left `null` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `payload` | `string` | no | A serialized payload of up to `65536` characters |

## Response

`ConfigResponse`. Fields are properties in PascalCase, such as `response.Result`; fields this SDK version does not know are kept in `AdditionalProperties`. See [responses](https://docs.addresszen.com/docs/sdks/dotnet/responses).

## Errors

An HTTP error throws `ApiException` with the `StatusCode`, the API error `Code` and the raw `Body`. A success response whose body cannot be read throws `UnserializableResponseException`. Network failures and cancellation throw `HttpClient`'s own `HttpRequestException` and `OperationCanceledException`. See [error handling](https://docs.addresszen.com/docs/sdks/dotnet/errors).

## Example

```csharp title="update-config.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test", "uk_test");

var response = await client.UpdateConfigAsync("ak_test", "woocommerce", new UpdateConfigBody
{
    Payload = """{"removeOrganisation":true}""",
});

Console.WriteLine($"{response.Result.Name} updated {response.Result.UpdatedAt}");
```
