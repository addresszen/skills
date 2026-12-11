---
name: azn-go-sdk
description: Use when integrating the AddressZen Go SDK (go.addresszen.com/sdk). Covers US address verification, autocomplete, email and phone validation, API keys, licensees, union and pointer fields, and error handling, plus a reference for every API operation.
license: SEE LICENSE IN LICENSE
metadata:
  author: addresszen
  homepage: https://addresszen.com
references:
  - setup.md
  - address-verify.md
  - autocomplete.md
  - email-validation.md
  - phone-validation.md
  - keys.md
  - licensees.md
  - responses.md
  - errors.md
  - endpoints/
---

# AddressZen Go SDK

Call the AddressZen API from Go 1.26 or later with one typed method per API operation, on the standard library alone.

```bash
go get go.addresszen.com/sdk
```

```go
package main

import (
	"context"
	"fmt"
	"log"

	addresszen "go.addresszen.com/sdk"
)

func main() {
	client := addresszen.NewClient("ak_test")
	res, err := client.AddressVerify(context.Background(), addresszen.AddressVerifyBody{
		Query: "1010 Cauthen Ln, Alamogordo, NM 88310",
	}, nil)
	if err != nil {
		log.Fatal(err)
	}
	if m := res.Result.AsUsaVerifyMatch(); m != nil {
		fmt.Printf("%s, %s, %s %s\n", m.AddressLineOne, m.City, m.State, m.ZipCode)
		return
	}
	fmt.Println("No match")
}
```

The package name is `addresszen` and the import path ends in `sdk`, so always import it as `addresszen "go.addresszen.com/sdk"`. Create one client and reuse it; it is safe for concurrent use.

## Methods

Each API operation is one method, named from its operation ID: `AddressVerify()`, `FindAddress()`, `RetrieveAddress()`, `FindPlace()`, `ResolvePlace()`, `EmailValidation()`, `PhoneNumberValidation()`, `KeyAvailability()`, `KeyDetails()`, `KeyUsage()`, `KeyLogs()`, `ListLicensees()` and so on. `references/endpoints/` has one page per method with its exact signature.

Arguments come in a fixed order: `context.Context`, then path parameters and required query parameters as strings, then a `<Op>Body` struct where the operation takes a JSON body, then a `*<Op>Params` struct for optional query parameters, or nil. For example `client.FindAddress(ctx, &addresszen.FindAddressParams{Query: "1010 Cauthen Ln"})`, `client.EmailValidation(ctx, "support@addresszen.com", nil)` and `client.KeyUsage(ctx, "ak_test", nil)`.

## Rules agents get wrong

- **Verify returns a match or no match.** `AddressVerify()`'s `Result` is a union: `AsUsaVerifyMatch()` or `AsUsaVerifyNoMatch()`. A no match is a 200, not an error. A match's `Match` field is itself a union: `AsUsaCassVerifiedAddress()` for a US address, `AsAddress()` for an address record from another country.
- **Autocomplete is two calls.** `FindAddress()` returns `AddressSuggestion` hits with an `ID`; pass the chosen `ID` to `RetrieveAddress()` for the full `Address`.
- **Params fields are plain values.** A zero value is not sent, so `Limit: 0` means "use the default".
- **Body fields are pointers.** Set optional ones with Go's built-in `new`: `ZipCode: new("88310")`. Free-form objects are `map[string]any`.
- **Response pointers mean absent or null.** A field the API may leave out or send as null is `*T`. Check for nil before dereferencing.
- **Unions need an accessor.** A field with several shapes is a struct with `As<Variant>()` methods that return a pointer or nil, plus `Variant()` and `Raw()`. Write `if m := res.Result.AsUsaVerifyMatch(); m != nil { ... }`, never a type assertion on the struct.
- **`Scalar` fields** (`Longitude`, `Latitude`, `CountyNumber` on some types) are a string from one dataset and a number from another. Read them with `String()`, or with `Float64()` or `Int64()`, which return the value and an `ok` that is false for null or a non-number.
- **Decoding never fails on shape.** Unknown fields, unknown enum values and unknown datasets decode without error; `RawJSON()` on a response returns the body as received. Enum-like fields are plain strings, so always handle an unrecognised value.
- **Names** are Studly case with Go initialisms: `ID`, `CountryISO`, `AllowedURLs`, `APIKeyDetails`, `ZipCode`. Country codes stay Studly: `UsaVerifyMatch`. A JSON name that starts without a Latin letter gets an `X` prefix.
- **Timestamps** such as `KeyUsageParams.Start` are `time.Time`; the SDK sends epoch milliseconds.
- **Licensee paging.** `ListLicensees()` returns up to 100 per call; set `StartingAfter` to the `ID` of the last licensee to fetch the next page while `HasMore` is true.

## Authentication and errors

Pass the API key to `NewClient()`. Key management (except `KeyAvailability()`), licensee and config methods also need a Management Key (`uk_...`), passed with `addresszen.WithManagementKey(...)`. Load it from a secret store and never ship it to a browser. Other options: `WithHTTPClient`, `WithBaseURL`, `WithUserAgent`.

An HTTP error returns `*addresszen.APIError` with `StatusCode`, the API error `Code` (such as 4010 for an invalid key), `Message` and `Body`; match it with `errors.AsType`. A Management Key method on a client without one returns `ErrMissingManagementKey` before any request; match it with `errors.Is`. A non-JSON success body returns `*ResponseError`. Network failures return the wrapped `net/http` error. Timeouts come from the context or the HTTP client, and `errors.Is(err, context.DeadlineExceeded)` holds for both. The SDK never retries: a timed-out lookup may already be charged. See [error handling](./references/errors.md).

## References

- [Setup](./references/setup.md): client options, Management Key, timeouts and credentials
- [Address verification](./references/address-verify.md)
- [Autocomplete](./references/autocomplete.md)
- [Email validation](./references/email-validation.md)
- [Phone validation](./references/phone-validation.md)
- [API keys](./references/keys.md)
- [Licensees](./references/licensees.md)
- [Responses](./references/responses.md): pointers, unions, `Scalar`, raw JSON and native records
- [Error handling](./references/errors.md)
- [Operations](./references/endpoints/)
