# `client.UpdateLicensee()`

Updates a licensee's address, postcode, allowed URLs and daily limit. Returns the updated licensee. The name is fixed at creation.

## Endpoint

`POST /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.addresszen.com/docs/api/update-licensee) for this endpoint.

This operation needs a Management Key. Pass it with `addresszen.WithManagementKey(...)` when you create the client, which sends it in the `Authorization` header. See [setup](https://docs.addresszen.com/docs/sdks/go/setup).

## Signature

```go
func (c *Client) UpdateLicensee(ctx context.Context, key string, licensee string, body UpdateLicenseeBody) (*LicenseeResponse, error)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `ctx` | `context.Context` | yes | Cancels the request and sets its deadline. |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `licensee` | `string` | yes | Uniquely identifies a licensee. |
| `body` | `UpdateLicenseeBody` | yes | The JSON request body. Fields under [Request Body](#request-body). |

## Query parameters

_None._

## Request body

Set these as fields of `body`, named in Studly case (`zip_plus_4_code` is `ZipPlus4Code`). An optional field is a pointer, set with `new(value)`, or a map; nil sends nothing.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `name` | `string` | no | Licensee individual or organisation name |
| `address` | `string` | no | Licensee's first, second and third line address as well as post town concatenated by commas |
| `postcode` | `string` | no | Licensee's postcode |
| `whitelist` | `[]string` | no | A list of allowed URLs. An empty list disables the check. |
| `daily` | `map[string]any` | no |  |

## Response

`*addresszen.LicenseeResponse`. Fields the API may leave out or send as null are pointers. `RawJSON()` returns the body as received. See [responses](https://docs.addresszen.com/docs/sdks/go/responses).

## Errors

An HTTP error returns `*addresszen.APIError` with the HTTP status, the API error code and the body; match it with `errors.AsType`. A transport failure returns the `net/http` error, wrapped. See [error handling](https://docs.addresszen.com/docs/sdks/go/errors).

## Example

```go title="update-licensee/main.go"
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"strings"

	addresszen "go.addresszen.com/sdk"
)

func main() {
	client := addresszen.NewClient("ak_test",
		addresszen.WithManagementKey(os.Getenv("ADDRESSZEN_MANAGEMENT_KEY")))
	res, err := client.UpdateLicensee(context.Background(), "ak_test", "YOUR_LICENSEE_KEY", addresszen.UpdateLicenseeBody{
		Whitelist: new([]string{"https://www.example.com"}),
	})
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(strings.Join(res.Result.Whitelist, ", "))
}
```
