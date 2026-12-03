# `key_details`

Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve.

## Endpoint

`GET /keys/{key}/details`

See the [API reference](https://docs.addresszen.com/docs/api/key-details) for this endpoint.

This operation needs a Management Key. Pass it as the required `user_token` keyword argument; the client sends it in the `Authorization` header. See [setup](https://docs.addresszen.com/docs/sdks/python/setup).

## Import

```python
from addresszen import AddressZen
```

Call `key_details` on the `AddressZen` client. Path parameters are positional; query and body parameters are keyword-only.

## Path Parameters

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `key` | `str` | yes | The API Key. Begins `ak_`. |

## Query Parameters

_None._

## Response Type

```python
from addresszen.types import KeyDetailsResult
```

`KeyDetailsResult` is an alias of `ApiKeyDetails`, from the same module.

## Errors

Unsuccessful HTTP responses raise `APIError` or a subclass, with the HTTP `status` and the API error `code` and `message`. Connection failures and timeouts raise `TransportError`. Unexpected responses raise `ProtocolError`. All derive from `ClientError`. A result that does not match the spec is returned unvalidated with a `ResponseValidationWarning`. See [error handling](https://docs.addresszen.com/docs/sdks/python/errors).

## Example

```python title="key_details.py"
import os

from addresszen import AddressZen

with AddressZen("ak_test") as client:
    details = client.key_details("ak_test", user_token=os.environ["ADDRESSZEN_MANAGEMENT_KEY"])
```
