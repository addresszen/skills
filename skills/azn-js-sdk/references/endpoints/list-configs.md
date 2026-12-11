# `listConfigs`

Returns every configuration stored against a key, oldest first.

## Endpoint

`GET /keys/{key}/configs`

See the [API reference](https://docs.addresszen.com/docs/api/list-configs) for this endpoint.

This operation needs a Management Key. Set it as `userToken` on the client, which sends it in the `Authorization` header. See [setup](https://docs.addresszen.com/docs/sdks/typescript/setup).

## Import

```ts
import { listConfigs } from "@addresszen/sdk";
```

## Path parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `string` | yes | The API Key. Begins `ak_`. |

## Query parameters

_None._

## Response type

```ts
import type { ListConfigsResponse } from "@addresszen/sdk";
```

## Errors

HTTP errors throw an `ApiError` with the HTTP `status` and the API error `code` and `message`. Network failures and aborts reject with the runtime's native error. Pass `throwOnError: false` to get `{ data, error }` instead. See [error handling](https://docs.addresszen.com/docs/sdks/typescript/errors).

## Example

```ts title="list-configs.ts"
import { createZenClient, listConfigs } from "@addresszen/sdk";

export const example = async () => {
  const client = createZenClient({ userToken: process.env.ADDRESSZEN_MANAGEMENT_KEY });
  const { data } = await listConfigs({
    client,
    path: { key: "ak_test" },
  });
  return data;
};
```
