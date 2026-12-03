# Delete Config

**Endpoint:** `DELETE /keys/{key}/configs/{config}`

**Operation ID:** `DeleteConfig`

**Tags:** Configs

Permanently deletes a configuration object.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `key` | path | yes | string | The API Key. Begins `ak_`. |
| `config` | path | yes | string | User-provided configuration object name. |
| `user_token` | query | no | string | A secret key used to manage your account and API Keys. It was previously called the user token. |

## Request Samples

**curl**

```bash
curl -X DELETE 'https://api.addresszen.com/v1/keys/ak_test/configs/woocommerce?user_token=uk_secret'
```

**JavaScript**

```javascript
import { createZenClient, deleteConfig } from '@addresszen/sdk';

const client = createZenClient({ apiKey: 'ak_test', userToken: 'uk_secret' });

const { data } = await deleteConfig({
  client,
  path: { key: 'ak_test', config: 'woocommerce' },
});
```

**Python**

```python
# pip install addresszen
from addresszen import AddressZen

with AddressZen("ak_test") as client:
    result = client.delete_config("ak_test", "woocommerce", user_token="uk_secret")
```

**Ruby**

```ruby
# gem install addresszen
require "addresszen"

client = AddressZen::Client.new(api_key: "ak_test", management_key: "uk_secret")
result = client.delete_config("ak_test", "woocommerce").result
```

**PHP**

```php
<?php
$ch = curl_init("https://api.addresszen.com/v1/keys/ak_test/configs/woocommerce?user_token=uk_secret");
curl_setopt_array($ch, [
  CURLOPT_CUSTOMREQUEST => "DELETE",
  CURLOPT_RETURNTRANSFER => true,
]);
curl_exec($ch);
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
	res, err := client.DeleteConfig(context.Background(), "ak_test", "woocommerce")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", res.Result)
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `result` | yes | object |  |
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |

## Error Status Codes

| HTTP | Code | Message |
|---|---|---|
| 404 |  | Not Found |

## See also

- [Live docs](https://docs.addresszen.com/docs/api/delete-config)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/)
