# azn verify

Verify and standardize US addresses against USPS CASS-certified data: `POST /verify/addresses`. Requires `api_key`. Each input counts as a paid lookup.

## Usage

```
azn verify [options] [query]
azn verify --file input.txt
azn verify --stdin
azn verify --file orders.csv --column address
```

| Flag | Description |
|---|---|
| `-f, --file <path>` | Read one address per line |
| `--stdin` | Read one address per line from stdin |
| `-o, --out <path>` | Write CSV to a file (batch mode only) |
| `--column <name>` | Read `--file` or `--stdin` as CSV with a header row, taking each address from this column |
| `--city <city>` | City hint to disambiguate the match |
| `--state <state>` | State hint to disambiguate the match |
| `--zip <zip>` | ZIP code hint to disambiguate the match |

Exactly one of: `[query]`, `--file`, `--stdin`. Requests are tagged `cli`.

## Output

**Single input** (always JSON). Trimmed output:

```json
{
  "query": "1600 Amphitheatre Pkwy, Mountain View, CA 94043",
  "response": {
    "result": {
      "query": "1600 Amphitheatre Pkwy, Mountain View, CA 94043",
      "query_city": "",
      "query_state": "",
      "query_zip_code": "",
      "count": 1,
      "address_line_one": "1600 Amphitheatre Pkwy",
      "address_line_two": "",
      "city": "Mountain View",
      "state": "CA",
      "zip_code": "94043-1351",
      "country_iso_2": "US",
      "match_information": "Address verified successfully",
      "confidence": 1,
      "fit": 1,
      "match": {
        "carrier_route": "C909",
        "county": "Santa Clara",
        "dpv": "Y",
        "dpv_vacant": "N",
        "rdi": "N",
        "record_type": "S",
        "latitude": "37.411913",
        "longitude": "-122.068919"
      }
    },
    "code": 2000,
    "message": "Success"
  }
}
```

| Field | Meaning |
|---|---|
| `address_line_one`, `address_line_two`, `city`, `state`, `zip_code` | The standardized address |
| `count` | Addresses that matched the input. `0` when nothing matched |
| `confidence`, `fit` | Scores from 0 to 1. `1` is a full match |
| `match_information` | The outcome in words: `Address verified successfully`, or the reason nothing matched |
| `match` | The USPS record: delivery point validation (`dpv`, `dpv_vacant`, `dpv_cmra`), `carrier_route`, `county`, `rdi`, coordinates and the parsed address parts. `null` when nothing matched |
| `query_city`, `query_state`, `query_zip_code` | The `--city`, `--state` and `--zip` hints sent |

**Multiple inputs** (file or stdin) emit CSV by default; pass `--json` for the `{ count, results: [{ query, response }] }` shape. Rows keep the order of the input. With `--column`, each CSV row starts with the input's other columns, in their order, and each JSON result carries them as `input`, so no join is needed. A blank address cell returns `Error: Empty query` and spends no lookup. CSV columns:

```
query,status,confidence,fit,match_information,address_line_one,address_line_two,city,state,zip_code,country_iso_2,query_city,query_state,query_zip_code,dpv,dpv_vacant,record_type
```

The CSV follows RFC 4180: fields with commas or quotes are quoted, and every row ends in CRLF (`\r\n`), which Excel expects. Line tools such as `cut`, `awk` and `grep` see the `\r` at the end of the last field, so strip it first (`tr -d '\r'`) or read the file with a CSV parser.

A row that fails its lookup doesn't abort the batch: in CSV its `status` becomes `Error: <message>`; in JSON its entry is `{ query, error: { code, message } }`. The batch still exits `0`; filter on `status` or the `error` key to find failures. Auth/permission failures (`auth_failed`, `forbidden`) are the exception: they abort the whole run.

## Unverified addresses

An address that does not verify is not an error. The response is still code `2000` and the row's `status` is `Success`:

```json
{
  "query": "asdf qwerty",
  "response": {
    "result": {
      "query": "asdf qwerty",
      "count": 0,
      "confidence": 0,
      "fit": 0,
      "match_information": "House number missing",
      "match": null,
      "address_line_one": "",
      "city": "",
      "state": "",
      "zip_code": ""
    },
    "code": 2000,
    "message": "Success"
  }
}
```

Treat a row as unverified when `count` is `0` or `match` is `null`. `match_information` gives the reason, such as `House number missing` or `Address not found`. Above `confidence` 0 there is no absolute threshold; decide per your dataset.

## Partial matches

A verified row (`count` of `1`) can still be incomplete. `match.dpv`, the USPS delivery point validation code, says how much of the address USPS confirmed:

| `match.dpv` | Meaning | Class the row as |
|---|---|---|
| `Y` | Street address and any unit confirmed | Verified |
| `D` | Street address confirmed, unit missing: the building has units and the input named none | Partial: ask for the unit |
| `S` | Street address confirmed, the unit given is wrong or not needed | Partial: check or drop the unit |
| `N` | Not confirmed as a delivery point | Unverified |
| empty | Not checked: the address did not match to a ZIP+4 | Unverified |

`match_information` describes the same outcome in words, for example `Address verified (default ZIP+4, missing unit details)` for a `D` row. Its wording may change, so key your logic on `dpv`, not the sentence. `match.dpv_vacant` of `Y` marks a confirmed address that is vacant.

The batch CSV ends with `dpv`, `dpv_vacant` and `record_type`, so a batch can be classified from the CSV alone. They are empty when nothing matched or the match is outside the US.

## Retry with hints

An address with no state or ZIP code often fails where the same address with a hint verifies. `400 Broad St, Seattle` returns `Address not found`; the same query with `--state WA` verifies as `400 Broad St, Seattle, WA 98109-4607`. Each retry costs a lookup, so retry only the unverified rows and only when you know the city, state or ZIP code from another column.

| `match_information` | Try |
|---|---|
| `Address not found` | Add `--state` or `--zip` from another column, and check the street name's spelling |
| `House number missing` | Get the house number: the street alone cannot verify |
| `House number not valid for this street` | The street exists but not that number. Check the number at source, or list valid numbers with `azn find "<street>" --filter postal_code_3=<zip>`, which spends no lookup |
| `Invalid city, state or ZIP code` | The city, state and ZIP code disagree. Retry with only the hint you trust most, usually `--zip` |
| `Address could not be parsed` | The input is not one address line. Put the street in the query and the city, state and ZIP code in `--city`, `--state` and `--zip` |

The wording of these reasons may change. Use them to choose a retry, not as values to store.

## Agent patterns

```bash
# Single
azn verify "1600 Amphitheatre Pkwy, Mountain View, CA 94043" | jq .response.result

# Retry an unverified address with a hint
azn verify "400 Broad St, Seattle" --state WA

# Batch to CSV
cat messy.txt | azn verify --stdin > verified.csv

# CSV in, CSV out: order_id and other columns come first in each row
azn verify --file orders.csv --column address --out verified.csv

# Batch to JSON, keep confident matches
cat messy.txt | azn verify --stdin --json \
  | jq '[.results[] | select(.response.result.confidence >= 0.9)]'
```

Parse the CSV with a CSV-aware tool, not `awk -F,` or `cut`: the `query` column holds quoted commas.

## Error codes

- `missing_argument`: no `[query]`, `--file` or `--stdin` supplied
- `auth_failed`: invalid key, or key lacks paid verify permission
- `rate_limited`: back off and retry
- `invalid_input`: malformed body rejected by the API
