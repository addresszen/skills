# azn find & resolve

Address autocomplete in two steps. `find` returns suggestions and spends no lookup. `resolve` turns one suggestion into a full address and costs a lookup. Use them to pin a specific address from partial information.

`find` is not a free standalone resource. Keys that make repeated autocomplete requests without resolving any are rate limited, then suspended. Narrow searches with `--filter` rather than paging through many queries.

## `azn find <query>`

`GET /autocomplete/addresses`.

| Flag | Description |
|---|---|
| `--country <iso3>` | Search one country, by ISO-3 code (for example USA) |
| `--limit <n>` | Maximum suggestions, 1 to 100 (default 10) |
| `--filter <key=value>` | Return only suggestions that match. Repeatable |
| `--bias <key=value>` | Rank matching suggestions first without excluding the rest. Repeatable |

Keys are the API parameter names. An unknown or repeated key fails with `invalid_input` and lists the allowed keys in `details.allowed`.

### Filter keys

| Key | Example |
|---|---|
| `postal_code` | Full postal code, for a US address the ZIP+4 (`940431351`) |
| `postal_code_2` | Postal code prefix, for a US address the three digit ZIP prefix (`940`) |
| `postal_code_3` | Short postal code, for a US address the five digit ZIP (`94043`) |
| `city` | `city=Mountain View` |
| `state` | `state=California` |
| `state_code` | `state_code=CA` |
| `is_pobox`, `is_business` | `true` or `false` |
| `box` | `box=-123,38,-122,37` (top-left lon, lat, bottom-right lon, lat) |
| `dataset` | Comma separated dataset codes |

A comma separated value matches any of its terms, for example `state_code=CA,NV`. Different filters combine with AND. The API takes up to 8 filter terms and 5 bias terms.

### Bias keys

Give bias keys without the `bias_` prefix; the CLI adds it.

| Key | Example |
|---|---|
| `postal_code`, `postal_code_2`, `postal_code_3` | `postal_code_3=94043` |
| `city`, `state`, `state_code` | `city=Mountain View` |
| `lonlat` | `lonlat=-122.084,37.422,1000` (longitude, latitude, radius in metres up to 50000) |
| `ip` | `ip=true` (bias by the caller's IP location) |

See the [autocomplete API reference](https://docs.addresszen.com/docs/api/find-address) for how each parameter matches.

### Output

**TTY (human):** prints a numbered list of suggestions with their ids.

**Non-TTY (agent):** emits suggestions as JSON:

```json
{
  "count": 1,
  "suggestions": [
    {
      "suggestion": "1600 Amphitheatre Pkwy, Mountain View, CA, 94043",
      "urls": {},
      "id": "usps_Z227612380|1600||1351"
    }
  ]
}
```

## `azn resolve <id>`

`GET /autocomplete/addresses/{id}/usa`. Costs a lookup.

Returns the resolved address as `result`, in US format for addresses in any country. On a TTY, prints the address lines.

## Agent pattern

```bash
# Narrow to a ZIP code, then resolve the top hit
ID=$(azn find "1600 amphitheatre" --filter postal_code_3=94043 | jq -r '.suggestions[0].id')
azn resolve "$ID"

# Search a state, favouring one city
azn find "1600 amphitheatre" --filter state_code=CA --bias city="Mountain View" --limit 20
```
