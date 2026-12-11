# `resolve_place`

Returns the full place for a place ID taken from a `/places` suggestion.

On top of the fields carried by the suggestion, the response adds coordinates, language and the underlying dataset record.

Each request decrements your lookup balance. An unknown ID returns `404`.

## Endpoint

`GET /places/{place}`

See the [API reference](https://docs.addresszen.com/docs/api/resolve-place) for this endpoint.

## Import

```python
from addresszen import AddressZen
```

Call `resolve_place` on the `AddressZen` client. Path parameters are positional; query and body parameters are keyword-only.

## Path parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `place` | `str` | yes | ID of place suggestion |

## Query parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `tags` | `str` | no | A comma separated list of tags to query over. Useful if you want to specify the circumstances in which the request was made. If you specify multiple tags, the response comprises only requests that satisfy all of them. Searching `"foo,bar"` queries only requests tagged both `"foo"` and `"bar"`. |

## Response type

```python
from addresszen.types import ResolvePlaceResult
```

`ResolvePlaceResult` is an alias of `Place`, from the same module.

## Errors

Unsuccessful HTTP responses raise `APIError` or a subclass, with the HTTP `status` and the API error `code` and `message`. Connection failures and timeouts raise `TransportError`. Unexpected responses raise `ProtocolError`. All derive from `ClientError`. A result that does not match the spec is returned unvalidated with a `ResponseValidationWarning`. See [error handling](https://docs.addresszen.com/docs/sdks/python/errors).

## Example

```python title="resolve_place.py"
from addresszen import AddressZen

with AddressZen("ak_test") as client:
    place = client.resolve_place("geonames_2643743")
```
