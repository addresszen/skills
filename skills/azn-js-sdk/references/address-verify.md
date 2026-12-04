# Address verification

`addressVerify` checks a US address against the USPS Coding Accuracy Support System (CASS) and returns it corrected and standardized, with its ZIP+4 code and USPS delivery data. To verify an address in another country, pass `query: { context }` with its ISO 3166-1 alpha-3 code, e.g. `"GBR"`. Outside the United States `match` is the address in the format [Retrieve Address](https://docs.addresszen.com/docs/sdks/typescript/endpoints/retrieve-address) returns, with `dataset` set; a CASS match has no `dataset`. The result is a `UsaVerifyMatch` or `UsaVerifyNoMatch` in every country, despite the name, and outside the United States `match` holds the address from that country's dataset.

```ts title="address-verify.ts"
import { createZenClient, addressVerify } from "@addresszen/sdk";

const client = createZenClient({ apiKey: "ak_test" });
const { data } = await addressVerify({
  client,
  body: { query: "1010 Cauthen Ln, Alamogordo, NM 88310" },
});
const result = data.result;
if (result.match === null) {
  console.log("No match:", result.match_information);
} else if ("dataset" in result.match) {
  console.log(result.zip_code, result.match.dataset);
} else {
  console.log(result.zip_code, result.match.dpv, result.match.rdi);
}
```

Your key needs address verification enabled, or the request fails with `401`. Every verification the CASS engine answers draws on your balance, matched or not. A query that cannot be parsed into an address does not.

## Match result

A match returns the standardized address at the top level and the CASS record behind it in `match`. This is the response for the example above, trimmed:

```json
{
  "result": {
    "query": "1010 Cauthen Ln, Alamogordo, NM 88310",
    "count": 1,
    "fit": 1,
    "confidence": 1,
    "match_information": "Address verified successfully",
    "address_line_one": "1010 Cauthen Ln",
    "address_line_two": "",
    "city": "Alamogordo",
    "state": "NM",
    "zip_code": "88310-5631",
    "country_iso_2": "US",
    "match": {
      "address1": "1010 Cauthen Ln",
      "zip_code": "88310-5631",
      "delivery_point": "10",
      "carrier_route": "C019",
      "record_type": "S",
      "dpv": "Y",
      "dpv_footnotes": "AABB",
      "dpv_vacant": "N",
      "dpv_cmra": "N",
      "dpv_no_stat": "N",
      "rdi": "Y",
      "county": "Otero",
      "congressional_district": "02",
      "elot": "0134A",
      "time_zone": "MST",
      "latitude": "32.736139",
      "longitude": "-106.039445"
    }
  },
  "code": 2000,
  "message": "Success"
}
```

## CASS fields

| Field | Meaning |
| --- | --- |
| `zip_code` | Five-digit ZIP code and the four-digit add-on (ZIP+4) |
| `delivery_point` | Last two digits of the primary street number or PO Box |
| `carrier_route` | USPS carrier route, used for carrier route sorting |
| `record_type` | `S` street, `H` high-rise, `F` firm, `P` PO Box, `R` rural route or highway contract, `G` general delivery, `M` military, `C` multi-carrier, `U` unique five-digit ZIP |
| `dpv` | Delivery Point Validation (DPV) result. `Y` primary and secondary validated, `D` secondary missing, `S` extra or incorrect secondary, `N` not validated, empty if not ZIP+4 matched |
| `dpv_footnotes` | DPV footnote codes, such as `AA` (ZIP+4 matched) and `BB` (primary and secondary validated) |
| `dpv_vacant` | `Y` if USPS records the address as vacant |
| `dpv_cmra` | `Y` if the address is a Commercial Mail Receiving Agency, such as a mailbox store |
| `dpv_no_stat` | `Y` if the address is vacant, receives mail as part of a drop or has no established delivery yet |
| `rdi` | Residential Delivery Indicator. `Y` residential, `N` business, empty if not determined |

The DPV flags are empty strings when the address was not DPV validated. The [API reference](https://docs.addresszen.com/docs/api/address-verify) lists every field, including eLOT, county, congressional district and coordinates.

## Deliverability

Check `match.dpv`. `confidence` measures how well your input matched an address; `dpv` says whether USPS confirms it as a delivery point. Neither implies the other, so check both. Treat `dpv` `Y` as deliverable, and see [Use at checkout](#use-at-checkout) for what to do with the other values.

## Fit and confidence

Both are scores from 0 to 1, and a `confidence` of 1 is a full match. `fit` compares only the elements you sent with the matched address. `confidence` scores the match as a whole. For most queries the two are equal: `1010 Cauthen Ln` with a ZIP code scores 1 on both, and `1600 Pennsylvania Avenue` in Washington, DC scores 0.8 on both. Base decisions on `confidence`.

## No match

An address that cannot be verified still returns HTTP `200`, with a `null` `match`, a `count` of `0`, empty address fields and the reason in `match_information`, such as `Address not found` or `House number not valid for this street`. The wording may change, so test `match === null` rather than parsing `match_information`. CASS corrects what it can first: an address with the wrong city or state for its ZIP code still verifies, with the corrected values. This response is trimmed:

```json
{
  "result": {
    "query": "1 Nowhere Rd, Springfield, CO 81073",
    "count": 0,
    "fit": 0,
    "confidence": 0,
    "match_information": "Address not found",
    "address_line_one": "",
    "address_line_two": "",
    "city": "",
    "state": "",
    "zip_code": "",
    "country_iso_2": "",
    "match": null
  },
  "code": 2000,
  "message": "Success"
}
```

## Use at checkout

Verification returns one candidate. CASS fills in a missing directional or street segment where it can, so a free-text address can verify as a different real address. `1600 Pennsylvania Avenue` in Washington, DC returns `1600 Pennsylvania Ave SE`, ZIP+4 `20003-3228`, with a `dpv` of `D` and a `confidence` of `0.8`. Add the `NW` directional and it returns `1600 Pennsylvania Ave NW`, `20500-0005`, with a `dpv` of `Y` and a `confidence` of `1`. A rule that reads `dpv` alone would ask this customer for an apartment number at the wrong building.

For a US match, apply the first row that fits:

| Check | Action |
| --- | --- |
| `match.dpv` is `N` or empty | Reject: USPS does not confirm a delivery point |
| `confidence` below 1, or `address_line_one` differs from the line the customer typed | Show the corrected address and ask the customer to confirm it |
| `match.dpv` is `S` | Ask the customer to correct the apartment or suite number |
| `match.dpv` is `D` | Ask for the apartment or suite number |
| `match.dpv_no_stat` is `Y` | Accept with a warning: USPS lists the address as vacant, receiving mail through a drop or not yet receiving mail |
| `match.dpv` is `Y` | Accept |

A correction does not always lower `confidence`: `1010 Cawthen Ln, Alamogordo NM 88310` verifies as `1010 Cauthen Ln` with a `confidence` of 1, so compare the street line too. A plain comparison also flags standardized abbreviations, such as Avenue to Ave, which costs the customer one confirmation.

When a building has several units and the input names none, CASS returns the building's default ZIP+4 rather than the unit's own. `match_information` then reads `Address verified (default ZIP+4, missing unit details)` and `match.dpv_footnotes` includes `N1`: the street address is valid but the unit is missing. The [API reference](https://docs.addresszen.com/docs/api/address-verify) lists every footnote code.

`match_information` is set on a match as well as on a no match. It is written for people, so it is safe to show the customer. Do not parse it: the wording may change.

```ts title="checkout.ts"
import { createZenClient, addressVerify } from "@addresszen/sdk";
import type { UsaVerifyMatch, UsaVerifyNoMatch } from "@addresszen/sdk";

// typed is the first address line the customer entered.
const checkoutAction = (result: UsaVerifyMatch | UsaVerifyNoMatch, typed: string) => {
  const match = result.match;
  if (match === null || "dataset" in match) return "reject"; // no US match
  if (match.dpv === "N" || match.dpv === "") return "reject";
  const changed = result.address_line_one.toLowerCase() !== typed.trim().toLowerCase();
  if (result.confidence < 1 || changed) return "confirm";
  if (match.dpv === "S") return "fix-unit";
  if (match.dpv === "D") return "ask-unit";
  if (match.dpv_no_stat === "Y") return "warn";
  return "accept";
};

const client = createZenClient({ apiKey: "ak_test" });
const typed = "1600 Pennsylvania Avenue";
const { data } = await addressVerify({
  client,
  body: { query: typed, city: "Washington", state: "DC" },
});
console.log(checkoutAction(data.result, typed), data.result.match_information);
```

This prints `confirm` and the `match_information` for the Pennsylvania Avenue input above.

## Address in parts

Put the first address line in `query` and add either `zip_code`, or `city` and `state`. `zip_code` accepts `88310-5631`, `883105631` or `88310`. `state` takes the two-letter abbreviation.

```ts title="address-verify-parts.ts"
const { data } = await addressVerify({
  client,
  body: { query: "1010 Cauthen Ln", zip_code: "88310" },
});
```

A verification still running after 9.5 seconds fails with `429`. See [`addressVerify`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/address-verify) for the request fields and [error handling](https://docs.addresszen.com/docs/sdks/typescript/errors) for failures.

## Try it

Select **Verify** to run the verification. Edit the address in the code to try another.

```html
<button>Verify</button>
<pre></pre>
```

```javascript
  import { createZenClient, addressVerify } from "@addresszen/sdk";

  const apiKey = "ak_test"; // Replace with your own API key
  const client = createZenClient({ apiKey });

  document.querySelector("button").addEventListener("click", async () => {
    const { data } = await addressVerify({
      client,
      body: { query: "1010 Cauthen Ln, Alamogordo, NM 88310" },
    });
    document.querySelector("pre").textContent = JSON.stringify(data, null, 2);
  });
```
