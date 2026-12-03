# Usage Stats

**Endpoint:** `GET /keys/{key}/usage`

**Operation ID:** `KeyUsage`

**Tags:** Keys

Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.

The range defaults to the last 21 days. `start` and `end` take UNIX timestamps in milliseconds, and `end` defaults to the current time. The maximum range is 90 days.

Query at most three tags at once.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |
| `user_token` | query | no | string | A secret key used to manage your account and API Keys. It was previously called the user token. |
| `start` | query | no | integer | A start date/time in the form of a UNIX Timestamp in milliseconds. E.g. `1418556452651` |
| `end` | query | no | integer | An end date/time in the form of a UNIX Timestamp in milliseconds. E.g.  `1418556477882` |
| `tags` | query | no | string | A comma separated list of tags to query over. |
| `licensee` | query | no | string | Uniquely identifies a licensee. |

## Request Samples

**curl**

```bash
curl -G 'https://api.addresszen.com/v1/keys/ak_test/usage' \
  -d 'user_token=uk_secret'
```

**JavaScript**

```javascript
import { createZenClient, keyUsage } from '@addresszen/sdk';

const client = createZenClient({ apiKey: 'ak_test', userToken: 'uk_secret' });

const { data } = await keyUsage({
  client,
  path: { key: 'ak_test' },
});
```

**Python**

```python
# pip install addresszen
from addresszen import AddressZen

with AddressZen("ak_test") as client:
    result = client.key_usage("ak_test", user_token="uk_secret")
```

**Ruby**

```ruby
# gem install addresszen
require "addresszen"

client = AddressZen::Client.new(api_key: "ak_test", management_key: "uk_secret")
result = client.key_usage("ak_test").result
```

**PHP**

```php
<?php
$response = file_get_contents(
  "https://api.addresszen.com/v1/keys/ak_test/usage?" .
  http_build_query([
    "user_token" => "uk_secret",
  ])
);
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
	client := addresszen.NewClient("ak_test", addresszen.WithManagementKey("uk_secret"))
	res, err := client.KeyUsage(context.Background(), "ak_test", nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", res.Result)
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | KeyUsageResult |  |
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |

## See also

- [Live docs](https://docs.addresszen.com/docs/api/key-usage)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/)
