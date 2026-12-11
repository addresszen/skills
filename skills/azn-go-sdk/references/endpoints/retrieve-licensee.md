# `client.RetrieveLicensee()`

Returns a licensee by its `sl_` key. A canceled or unknown licensee returns `404`.

## Endpoint

`GET /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.addresszen.com/docs/api/retrieve-licensee) for this endpoint.

This operation needs a Management Key. Pass it with `addresszen.WithManagementKey(...)` when you create the client, which sends it in the `Authorization` header. See [setup](https://docs.addresszen.com/docs/sdks/go/setup).

## Signature

```go
func (c *Client) RetrieveLicensee(ctx context.Context, key string, licensee string) (*LicenseeResponse, error)
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `ctx` | `context.Context` | yes | Cancels the request and sets its deadline. |
| `key` | `string` | yes | The API Key. Begins `ak_`. |
| `licensee` | `string` | yes | Uniquely identifies a licensee. |

## Query parameters

_None._

## Response

`*addresszen.LicenseeResponse`. Fields the API may leave out or send as null are pointers. `RawJSON()` returns the body as received. See [responses](https://docs.addresszen.com/docs/sdks/go/responses).

## Errors

An HTTP error returns `*addresszen.APIError` with the HTTP status, the API error code and the body; match it with `errors.AsType`. A transport failure returns the `net/http` error, wrapped. See [error handling](https://docs.addresszen.com/docs/sdks/go/errors).

## Example

```go title="retrieve-licensee/main.go"
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	addresszen "go.addresszen.com/sdk"
)

func main() {
	client := addresszen.NewClient("ak_test",
		addresszen.WithManagementKey(os.Getenv("ADDRESSZEN_MANAGEMENT_KEY")))
	res, err := client.RetrieveLicensee(context.Background(), "ak_test", "YOUR_LICENSEE_KEY")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%s: %s\n", res.Result.Name, res.Result.Key)
}
```
