# Filter and bias address search

`find_address` accepts filters, which remove addresses that do not match, and bias terms, which rank matching addresses higher without removing the rest. Both are keyword arguments alongside `query`, and both apply within one country, chosen with `context`. See [autocomplete](https://docs.addresszen.com/docs/sdks/python/autocomplete) for the rest of the flow.

```python title="filter.py"
from addresszen import AddressZen

with AddressZen("ak_test") as client:
    result = client.find_address(query="1000 market st", context="USA", postal_code_3="94102")
    for hit in result.hits:
        print(hit.suggestion)
```

## Filter or bias

Filter when an address outside the constraint is wrong for your form, such as a checkout that ships to one state. Bias when it is only less likely, such as a customer who probably lives near their store. A filter that matches no address returns an empty list. A bias term never removes a result.

## Country

Set `context` to the country's three-letter ISO 3166-1 code, the same code the API returns in `country_iso`. A missing or unrecognized `context` falls back to your account's default country, so set it on every request if your users are in more than one country. The [supported countries](https://docs.addresszen.com/docs/data/supported-countries) page lists each code.

```python title="context.py"
result = client.find_address(query="100 Queen St W, Toronto", context="CAN")
```

## ZIP and postal codes

Use one of three postal code filters. For US addresses:

| Parameter | US value | Example |
| --- | --- | --- |
| `postal_code` | Nine-digit ZIP+4 | `94102-1234` |
| `postal_code_2` | Three-digit ZIP prefix (sectional center) | `941` |
| `postal_code_3` | Five-digit ZIP code | `94102` |

`postal_code` ignores case, spaces and hyphens, so `94102-1234` and `941021234` match the same addresses. For other countries, `postal_code` matches the full postal code, `postal_code_2` matches the start of it and `postal_code_3` matches the short form.

Separate terms with commas to accept any of them:

```python title="zip_filter.py"
result = client.find_address(query="flatbush ave", context="USA", postal_code_3="11225,11226,11238")
```

## State

Filter with `state_code` or `state`. `state_code` takes a state or region code, such as the two-letter USPS abbreviation `CA`. `state` takes the full name, such as `California`. Both ignore case.

```python title="state_filter.py"
result = client.find_address(query="100 main st", context="USA", state_code="CA")
```

To rank some states first without hiding the others, use `bias_state_code` or `bias_state`:

```python title="state_bias.py"
result = client.find_address(query="100 main st", context="USA", bias_state_code="NY,NJ")
```

## Location

Bias toward a point with `bias_lonlat`, or restrict to a rectangle with `box`. Both take longitude first.

`bias_lonlat` is `longitude,latitude,radius`, with the radius in meters up to `50000` (50 km). This example favors addresses within 5 km of central Victoria, British Columbia:

```python title="lonlat_bias.py"
result = client.find_address(query="james st", context="CAN", bias_lonlat="-123.355,48.4283,5000")
```

`box` is `top_left_lon,top_left_lat,bottom_right_lon,bottom_right_lat`. The top-left longitude must be less than the bottom-right longitude and the top-left latitude greater than the bottom-right latitude. The API ignores a box that fails either check.

`bias_ip="true"` favors addresses near the IP address that sends the request. The SDK runs on your server, so that is your server's location, not your user's. Use `bias_lonlat` with your user's location instead.

Each request takes one `bias_lonlat` and one `box` at most.

## PO Boxes and businesses

Set `is_pobox` or `is_business` to `"true"` to return only those addresses, or `"false"` to exclude them. Both are defined for US addresses, where the API derives them from the USPS record type: `P` for a PO Box and `F` for a firm.

```python title="pobox_filter.py"
result = client.find_address(query="100 main st", context="USA", is_pobox="false")
```

## Combining filters

Different filters combine with AND, so `state_code="CA"` with `city="San Francisco"` requires both. Comma-separated terms within one filter combine with OR. A request takes up to 10 filter terms and 5 bias terms. The API ignores a filter name it does not recognize and a bias term it cannot read.

## Parameters

| Parameter | Kind | Value |
| --- | --- | --- |
| `context` | Country | ISO 3166-1 alpha-3 code, such as `USA`, `CAN` or `JPN` |
| `dataset` | Filter | List of dataset names, for keys with more than one dataset for a country |
| `postal_code` | Filter | Full postal code. ZIP+4 for US addresses |
| `postal_code_2` | Filter | Postal code prefix. Three-digit ZIP prefix for US addresses |
| `postal_code_3` | Filter | Short postal code. Five-digit ZIP for US addresses |
| `city` | Filter | City, town or locality. Ignores case, spaces and accents |
| `state` | Filter | State, province or region name |
| `state_code` | Filter | State or region code, such as `CA` |
| `is_pobox` | Filter | `"true"` or `"false"` |
| `is_business` | Filter | `"true"` or `"false"` |
| `box` | Filter | `top_left_lon,top_left_lat,bottom_right_lon,bottom_right_lat` |
| `bias_postal_code` | Bias | Full postal code |
| `bias_postal_code_2` | Bias | Postal code prefix |
| `bias_postal_code_3` | Bias | Short postal code |
| `bias_city` | Bias | City, town or locality |
| `bias_state` | Bias | State, province or region name |
| `bias_state_code` | Bias | State or region code |
| `bias_lonlat` | Bias | `longitude,latitude,radius`, radius in meters up to `50000` |
| `bias_ip` | Bias | `"true"` |

## Cost

Filters and bias terms do not change the cost: suggestions are free, and each `retrieve_address` costs one lookup.

See [`find_address`](https://docs.addresszen.com/docs/sdks/python/endpoints/find-address) for every parameter and the [API reference](https://docs.addresszen.com/docs/api/find-address) for the endpoint.
