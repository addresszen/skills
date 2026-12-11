# `client.PhoneNumberValidation()`

Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to.

Requires an API Key licensed for phone validation.

Every query other than the test numbers below decrements your lookup balance, including a number that fails to parse and a number reported as invalid.

Use a test number to test your integration. Each always returns the same response, costs no lookup and needs no phone validation licence.

| Test number | Response |
| --- | --- |
| `+447700900000` | A valid UK mobile number |
| `+12025550100` | A valid US mobile number |

Any format of a test number is accepted, such as `447700900000`, `00447700900000` or `+1 (202) 555-0100`. In a URL, encode the `+` as `%2B`.

## Endpoint

`GET /phone_numbers`

See the [API reference](https://docs.addresszen.com/docs/api/phone-number-validation) for this endpoint.

## Signature

```go
func (c *Client) PhoneNumberValidation(ctx context.Context, query string, params *PhoneNumberValidationParams) (*PhoneNumberResponse, error)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `ctx` | `context.Context` | yes | Cancels the request and sets its deadline. |
| `query` | `string` | yes | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, US phone numbers should be prefixed with `+1`, `1` or `001`. |
| `params` | `*PhoneNumberValidationParams` | no | Optional query parameters, or nil. Fields under [Query Parameters](#query-parameters). |

## Query parameters

A required parameter is a method argument. Set the rest as fields of `params`, named in Studly case (`zip_plus_4_code` is `ZipPlus4Code`); a field left at its zero value is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query` | `string` | yes | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, US phone numbers should be prefixed with `+1`, `1` or `001`. |
| `current_carrier` | `bool` | no | When set to `true`, the API retrieves and populates the current network of the phone number. |
| `tags` | `string` | no | A comma separated list of tags to query over. |

## Response

`*addresszen.PhoneNumberResponse`. Fields the API may leave out or send as null are pointers. `RawJSON()` returns the body as received. See [responses](https://docs.addresszen.com/docs/sdks/go/responses).

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `valid` | One of `true`, `false`. |
| `national_format` | Phone number formatted to local standard. |
| `international_format` | Phone number formatted to international standard. |
| `iso_country` | Country code in 3 letter ISO format. |
| `iso_country_2` | Country code in 2 letter ISO format. |
| `country` | Full country name. |
| `current_carrier` | Representation of current phone carrier information like network code, name, country, network type. |
| `original_carrier` | Representation of original phone carrier information like network code, name, country, network type. |

## Errors

An HTTP error returns `*addresszen.APIError` with the HTTP status, the API error code and the body; match it with `errors.AsType`. A transport failure returns the `net/http` error, wrapped. See [error handling](https://docs.addresszen.com/docs/sdks/go/errors).

## Example

```go title="phone-number-validation/main.go"
package main

import (
	"context"
	"fmt"
	"log"

	addresszen "go.addresszen.com/sdk"
)

func main() {
	client := addresszen.NewClient("ak_test")
	res, err := client.PhoneNumberValidation(context.Background(), "+1 202 555 0123", nil)
	if err != nil {
		log.Fatal(err)
	}
	if phone := res.Result.AsPhoneNumber(); phone != nil {
		fmt.Printf("%s (%s)\n", phone.InternationalFormat, phone.Country)
		return
	}
	fmt.Println("Invalid phone number")
}
```
