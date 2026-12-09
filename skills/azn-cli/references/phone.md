# azn phone

Validate phone numbers: `GET /phone_numbers`. Requires `api_key`. Each input counts as a paid lookup, except the test number `+12025550100`, which always returns the response below at no cost.

## Usage

```
azn phone [options] [query]
azn phone --file input.txt
azn phone --stdin
```

| Flag | Description |
|---|---|
| `-f, --file <path>` | Read one phone number per line |
| `--stdin` | Read one phone number per line from stdin |
| `-o, --out <path>` | Write CSV to a file (batch mode only) |
| `--carrier` | Look up the current network carrier (slower) |

Exactly one of: `[query]`, `--file`, `--stdin`. Requests are tagged `cli`.

Send every number with its country code, for example `+12025550100`. The API takes no country parameter, so it cannot place a national-format number such as `(202) 555-0100`: it returns `"valid": false`, exactly as for junk input, and still costs a lookup. Normalize national numbers before sending them: prefix `+1` to a 10-digit US or Canadian number, so `(202) 555-0100` becomes `+12025550100`.

## Output

**Single input** (always JSON):

```json
{
  "query": "+12025550100",
  "response": {
    "result": {
      "valid": true,
      "national_format": "(202) 555-0100",
      "international_format": "+1 202-555-0100",
      "iso_country": "USA",
      "iso_country_2": "US",
      "country": "United States",
      "current_carrier": { "network_code": null, "name": null, "country": null, "network_type": null },
      "original_carrier": { "network_code": null, "name": "Verizon Washington, Dc Inc.", "country": "US", "network_type": "mobile_or_landline" }
    },
    "code": 2000,
    "message": "Success"
  }
}
```

`code` is `2000` and `message` is `Success` whenever the request succeeds, including for an invalid number. Read `result.valid`, not `code`.

`current_carrier` is only populated when `--carrier` is passed (an HLR lookup that is slower and may cost more). Unparseable numbers return `"valid": false` with the format and carrier fields `null`. `network_type` is one of `mobile`, `landline`, `landline_premium`, `landline_tollfree`, `virtual`, `unknown`, `pager`, `mobile_or_landline`, `shared_cost`, `uan` or `voicemail`, or `null` when the carrier is not known.

**Multiple inputs** (file or stdin) emit CSV by default; pass `--json` for the `{ count, results: [{ query, response }] }` shape. CSV columns (carriers flattened to their name):

```
query,status,valid,national_format,international_format,iso_country,iso_country_2,country,current_carrier,original_carrier
```

The CSV follows RFC 4180: fields with commas or quotes are quoted, and every row ends in CRLF (`\r\n`), which Excel expects. Line tools such as `cut`, `awk` and `grep` see the `\r` at the end of the last field, so strip it first (`tr -d '\r'`) or read the file with a CSV parser.

A row that fails its lookup doesn't abort the batch: in CSV its `status` becomes `Error: <message>`; in JSON its entry is `{ query, error: { code, message } }`. The batch still exits `0`; filter on `status` or the `error` key to find failures. Auth/permission failures (`auth_failed`, `forbidden`) are the exception: they abort the whole run since every row would fail identically.

## Agent patterns

```bash
# Single: is it valid?
azn phone "+12025550100" | jq .response.result.valid

# Batch to CSV
cat numbers.txt | azn phone --stdin > numbers.csv

# Filter invalid numbers from a batch
cat numbers.txt | azn phone --stdin --json | jq '.results[] | select(.response.result.valid == false) | .query'
```

## Error codes

- `missing_argument`: no `[query]`, `--file` or `--stdin` supplied
- `auth_failed`: invalid key, or key lacks paid phone validation permission
- `rate_limited`: back off and retry
- `invalid_input`: malformed request rejected by the API
