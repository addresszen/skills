# `listLicensees`

Returns a key's licensees, oldest first, up to 100 per request. The list omits canceled licensees. The key must be enabled for sublicensing.

## Endpoint

`GET /keys/{key}/licensees`

See the [API reference](https://docs.addresszen.com/docs/api/list-licensees) for this endpoint.

This operation needs a Management Key. Set it as `userToken` on the client, which sends it in the `Authorization` header. See [setup](https://docs.addresszen.com/docs/sdks/typescript/setup).

## Import

```ts
import { listLicensees } from "@addresszen/sdk";
```

## Path parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `string` | yes | The API Key. Begins `ak_`. |

## Query parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `starting_after` | `string` | no | ID of the licensee after which to list results. Pass the `id` of the last licensee on the previous page. |
| `limit` | `number` | no | Specifies the maximum number of records to retrieve. By default the limit is 10. Requesting a larger result set adds latency. A value above 100 is reduced to 100 without an error. |
| `query` | `string` | no | Filter results by licensee name. `q` is accepted as an alias. |

## Response type

```ts
import type { ListLicenseesResponse } from "@addresszen/sdk";
```

## Errors

HTTP errors throw an `ApiError` with the HTTP `status` and the API error `code` and `message`. Network failures and aborts reject with the runtime's native error. Pass `throwOnError: false` to get `{ data, error }` instead. See [error handling](https://docs.addresszen.com/docs/sdks/typescript/errors).

## Example

```ts title="list-licensees.ts"
import { createZenClient, listLicensees } from "@addresszen/sdk";

export const example = async () => {
  const client = createZenClient({ userToken: process.env.ADDRESSZEN_MANAGEMENT_KEY });
  const { data } = await listLicensees({
    client,
    path: { key: "ak_test" },
  });
  return data;
};
```
