# Phone Number Validation

**Endpoint:** `GET /phone_numbers`

**Operation ID:** `PhoneNumberValidation`

**Tags:** Phone Numbers

Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to.

Requires an API Key licensed for phone validation.

Every query other than the test numbers below decrements your lookup balance, including a number that fails to parse and a number reported as invalid.

Use a test number to test your integration. Each always returns the same response, costs no lookup and needs no phone validation licence.

| Test number | Response |
| --- | --- |
| `+447700900000` | A valid UK mobile number |
| `+12025550100` | A valid US mobile number |

Any format of a test number is accepted, such as `447700900000`, `00447700900000` or `+1 (202) 555-0100`. In a URL, encode the `+` as `%2B`.

## Parameters

| Name | In | Required | Type | Description |
|---|---|---|---|---|
| `query` | query | yes | string | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, US phone numbers should be prefixed with `+1`, `1` or `001`. |
| `current_carrier` | query | no | `true` | When set to `true`, the API retrieves and populates the current network of the phone number. |
| `tags` | query | no | string | A comma separated list of tags to query over. |

## Request Samples

**curl**

```bash
curl -G 'https://api.addresszen.com/v1/phone_numbers' \
  -d 'api_key=ak_test' \
  -d 'query=%2B12025550100'
```

**JavaScript**

```javascript
import { createZenClient, phoneNumberValidation } from '@addresszen/sdk';

const client = createZenClient({ apiKey: 'ak_test' });

const { data } = await phoneNumberValidation({
  client,
  query: { query: '+12025550100' },
});
```

**Python**

```python
# pip install addresszen
from addresszen import AddressZen

with AddressZen("ak_test") as client:
    result = client.phone_number_validation(query="+12025550100")
```

**Ruby**

```ruby
# gem install addresszen
require "addresszen"

client = AddressZen::Client.new(api_key: "ak_test")
result = client.phone_number_validation(query: "+12025550100").result
```

**PHP**

```php
<?php
$response = file_get_contents(
  "https://api.addresszen.com/v1/phone_numbers?" .
  http_build_query([
    "api_key" => "ak_test",
    "query" => "+12025550100",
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
	client := addresszen.NewClient("ak_test")
	res, err := client.PhoneNumberValidation(context.Background(), "+12025550100", nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%+v\n", res.Result.Variant())
}
```

## Response Schema (200)

| Field | Required | Type | Description |
|---|---|---|---|
| `code` | yes | `2000` |  |
| `message` | yes | `Success` |  |
| `result` | yes | PhoneNumber \| InvalidPhoneNumber |  |

## Response Example

```json
{
  "result": {
    "valid": true,
    "national_format": "(202) 555-0100",
    "international_format": "+1 202-555-0100",
    "iso_country": "USA",
    "iso_country_2": "US",
    "country": "United States",
    "current_carrier": {
      "network_code": null,
      "name": null,
      "country": null,
      "network_type": null
    },
    "original_carrier": {
      "network_code": null,
      "name": "Test Network",
      "country": "US",
      "network_type": "mobile"
    }
  },
  "code": 2000,
  "message": "Success"
}
```

## See also

- [Live docs](https://docs.addresszen.com/docs/api/phone-number-validation)
- [Authentication](../authentication.md)
- [Error Codes](../error-codes.md)
- [Data Models](../data/)
