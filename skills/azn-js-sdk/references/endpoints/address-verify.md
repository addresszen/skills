# `addressVerify`

Verifies an address against the USPS Coding Accuracy Support System (CASS) and returns it standardized and corrected.

Submit the whole address in `query`, or the first address line in `query` with either `zip_code`, or `city` and `state`. A freeform `query` is parsed into those components before the search runs.

A match returns the standardized address lines, city, state and ZIP+4, scored by `fit` and `confidence`. It also carries the CASS record behind the match: delivery point, DPV flags, carrier route, eLOT, county, congressional district, RDI, time zone and coordinates. CASS corrects what it can, so an address with the wrong city or state for its ZIP code still verifies, with the corrected values.

An address that cannot be verified returns `200` with a `count` of `0`, a `null` `match` and empty address fields. `match_information` says why, e.g. `Address not found` or `House number not valid for this street`. It is for people to read and its wording may change, so test `match` for `null` rather than parsing it.

In the United States every verification the CASS engine answers draws on your balance, matched or not. A query that cannot be parsed into an address does not. Elsewhere only a match draws on your balance. A key without address verification enabled returns `401`. A verification still running after 9.5 seconds aborts with `429`.

## Countries

Verify defaults to the United States, where it is CASS certified. Pass `context` with an ISO 3166-1 alpha-3 country code to verify an address elsewhere, e.g. `context=GBR` or `context=FRA`. The address datasets your key is licensed for decide which countries it can verify.

Outside the United States there is no CASS record, so `match` is the address in the same format Retrieve Address returns: USPS-style field names, empty strings where the country has no equivalent, and the raw dataset record in `native`. Check `dataset` to tell the two apart: it is present on every non-US match and absent from a CASS match.

The top-level fields (`address_line_one`, `address_line_two`, `city`, `state`, `zip_code`, `country_iso_2`) are populated for every country, along with `confidence` and `fit`.

## Endpoint

`POST /verify/addresses`

See the [API reference](https://docs.addresszen.com/docs/api/address-verify) for this endpoint.

## Import

```ts
import { addressVerify } from "@addresszen/sdk";
```

## Path parameters

_None._

## Query parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `api_key` | `string` | no | Your unique identifier that allows access to our APIs. Begins `ak_`. Available from your dashboard. |
| `tags` | `string` | no | A comma separated list of tags to query over. Useful if you want to specify the circumstances in which the request was made. If you specify multiple tags, the response comprises only requests that satisfy all of them. Searching `"foo,bar"` queries only requests tagged both `"foo"` and `"bar"`. |
| `remove_firm` | `"true"` | no | Removes firm names from the address lines (`line_1`, `line_2`, ...). Outside the USA this covers organization and department names. Remaining lines move up. Useful when delivering to people rather than businesses. Set to `true` to enable. Firm fields and the `native` record are unchanged. If removing the firm would leave no address lines, it is kept and the lines are returned unchanged. Building names are not removed. |
| `context` | `string` | no | Identify the country of the address to verify. Defaults to United States (USA) |

## Request body

```ts
{
  /**
   * Address input to verify.
   *
   * For a freeform query, enter the full address, e.g. `1010 Cauthen Ln, Alamogordo, NM 88310`.
   *
   * Otherwise, query can be accompanied with the following address components:
   * - `zip_code`
   * - `city` and `state`
   *
   * If you supply `zip_code`, or `city` and `state`, omit that information from `query` and use it for the first address line only, e.g. `1010 Cauthen Ln`.
   *
   */
  query: string;
  /**
   * Specify the ZIP code of an address. The following formats are accepted: `88310-5631`, `883105631`, `88310`.
   *
   */
  zip_code?: string | undefined;
  /**
   * City of an address.
   *
   */
  city?: string | undefined;
  /**
   * State of an address. For the US, use the 2-letter state abbreviation.
   *
   */
  state?: string | undefined;
}
```

## Response type

```ts
import type { AddressVerifyResponse } from "@addresszen/sdk";
```

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `query` | Submitted query. |
| `query_city` | Submitted city. |
| `query_state` | Submitted state. |
| `query_zip_code` | Submitted zip_code. |
| `match` | Nearest matching address. A CASS verified address in the United States. Elsewhere, the address in the same format Retrieve Address returns, with the raw dataset record in `native`. |
| `count` | The number of addresses we matched to the input. We return the closest match by default. |
| `fit` | A score represented as a number between 1 and 0. Fit compares the address elements present in your query against the matching address elements. It does not incorporate elements you have not presented in the score. Fit and `confidence` are usually equal. Base decisions on `confidence`. |
| `confidence` | A confidence score represented as a number between 1 and 0. 1 indicates a full match. 0 indicates no complete matching elements. |
| `match_information` | Additional information about the match. |
| `address_line_one` | Primary delivery address. |
| `address_line_two` | Secondary address information. |
| `city` | City name. |
| `state` | State name. |
| `zip_code` | ZIP code. |
| `country_iso_2` | 2-letter ISO country code. |

## Errors

HTTP errors throw an `ApiError` with the HTTP `status` and the API error `code` and `message`. Network failures and aborts reject with the runtime's native error. Pass `throwOnError: false` to get `{ data, error }` instead. See [error handling](https://docs.addresszen.com/docs/sdks/typescript/errors).

## Example

```ts title="address-verify.ts"
import { createZenClient, addressVerify } from "@addresszen/sdk";

export const example = async () => {
  const client = createZenClient({ apiKey: "ak_test" });
  const { data } = await addressVerify({
    client,
    body: { query: "1010 Cauthen Ln, Alamogordo, NM 88310" },
  });
  return data;
};
```
