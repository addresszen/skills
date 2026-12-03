# Availability

**Endpoint:** `GET /keys/{key}`

**Operation ID:** `KeyAvailability`

**Tags:** Keys

Returns public information on an API Key: whether it can be used right now (`available`), the search contexts the key is licensed for (`contexts`) and the context that best matches the caller's IP address (`context`).

The endpoint accepts API Keys (beginning `ak_`) and sub-licensed keys (beginning `sl_`), and needs no Management Key.

A key that exists but cannot be used, because it has no lookups left or has breached a limit, returns `200` with `"available": false`. An unknown or malformed key returns an error.

Supply a valid Management Key and the endpoint returns the key's private details instead, as `GET /keys/{key}/details` does. A Management Key that does not own the key is rejected.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |

## Request Samples

**curl**

```bash
curl 'https://api.addresszen.com/v1/keys/ak_test'
```

**JavaScript**

```javascript
import { createZenClient, keyAvailability } from '@addresszen/sdk';

const client = createZenClient({ apiKey: 'ak_test' });

const { data } = await keyAvailability({
  client,
  path: { key: 'ak_test' },
});
```

**Python**

```python
# pip install addresszen
from addresszen import AddressZen

with AddressZen("ak_test") as client:
    result = client.key_availability("ak_test")
```

**Ruby**

```ruby
# gem install addresszen
require "addresszen"

client = AddressZen::Client.new(api_key: "ak_test")
result = client.key_availability("ak_test").result
```

**PHP**

```php
<?php
$response = file_get_contents("https://api.addresszen.com/v1/keys/ak_test");
$result = json_decode($response, true)["result"];
```

**Go**

```go
// go get go.addresszen.com/sdk
package main

import (
	"context"
	"fmt"
	"log"

	addresszen "go.addresszen.com/sdk"
)

func main() {
	client := addresszen.NewClient("ak_test")
	res, err := client.KeyAvailability(context.Background(), "ak_test")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", res.Result)
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | [ApiKey](../data/api-key.md) |  |
| `message` | yes | `Success` |  |
| `code` | yes | `2000` |  |

## Error Status Codes

| HTTP | Code | Message |
|---|---|---|
| 404 |  | Invalid Key |

## See also

- [Live docs](https://docs.addresszen.com/docs/api/key-availability)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/)
