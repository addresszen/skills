# Address verification

`AddressVerify()` checks a US address against the USPS Coding Accuracy Support System (CASS). It returns the address corrected and standardized, with its ZIP+4 code and USPS delivery data.

```go title="verify.go"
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
	if nm := res.Result.AsUsaVerifyNoMatch(); nm != nil {
		fmt.Println("No match:", nm.MatchInformation)
		return
	}
	m := res.Result.AsUsaVerifyMatch()
	if m == nil {
		return
	}
	if cass := m.Match.AsUsaCassVerifiedAddress(); cass != nil {
		fmt.Println(m.ZipCode, "dpv="+cass.Dpv, "rdi="+cass.Rdi)
		return
	}
	if addr := m.Match.AsAddress(); addr != nil {
		fmt.Println(m.ZipCode, addr.Dataset)
	}
}
```

The address goes in the request body, `AddressVerifyBody`. Query parameters, such as `Context` and `Tags`, go in an optional `*AddressVerifyParams`, the last argument. Your key needs address verification enabled, or the call returns an `*APIError` with status `401`.

## Read a match
A match is a `UsaVerifyMatch`. The standardized address is at the top level, in `AddressLineOne`, `AddressLineTwo`, `City`, `State` and `ZipCode`. The full USPS record behind it is in `Match`: `Match.AsUsaCassVerifiedAddress()` returns it as a `*UsaCassVerifiedAddress`. The example above returns ZIP+4 `88310-5631`. The [API reference](https://docs.addresszen.com/docs/api/address-verify) lists every field, including county, congressional district, time zone and coordinates.

## Check deliverability
Check `Dpv` on the CASS record, the USPS Delivery Point Validation result. `Y` means USPS confirms the address as a delivery point. `D` means the apartment or suite number is missing, `S` means it is extra or incorrect and `N` means USPS does not confirm the address.

`Confidence` measures something else, how well your input matched an address. Neither implies the other, so check both. See [Use at checkout](#use-at-checkout) for what to do with each value.

## Handle no match
An address that cannot be verified still returns without error, as a `UsaVerifyNoMatch` with `Match` nil, a `Count` of `0`, empty address fields and the reason in `MatchInformation`, such as `Address not found` or `House number not valid for this street`. The wording may change, so do not parse it. `AsUsaVerifyMatch()` returns nil for it, and `res.Result.Variant()` returns either type for a type switch.

CASS corrects what it can first: an address with the wrong city or state for its ZIP code still verifies, with the corrected values.

## Fit and confidence
Both run from 0 to 1, and a `Confidence` of 1 is a full match. `Fit` compares only the parts you sent with the matched address. `Confidence` scores the match as a whole. For most queries the two are equal: `1010 Cauthen Ln` with a ZIP code scores 1 on both, and `1600 Pennsylvania Avenue` in Washington, DC scores 0.8 on both. Base decisions on `Confidence`.

## Use at checkout
Verification returns one candidate. CASS fills in a missing directional or street segment where it can, so a free-text address can verify as a different real address. `1600 Pennsylvania Avenue` in Washington, DC returns `1600 Pennsylvania Ave SE`, ZIP+4 `20003-3228`, with a `Dpv` of `D` and a `Confidence` of `0.8`. Add the `NW` directional and it returns `1600 Pennsylvania Ave NW`, `20500-0005`, with a `Dpv` of `Y` and a `Confidence` of `1`. A rule that reads `Dpv` alone would ask this customer for an apartment number at the wrong building.

For a US match, apply the first row that fits:

| Check | Action |
| --- | --- |
| `Dpv` is `N` or empty | Reject: USPS does not confirm a delivery point |
| `Confidence` below 1, or `AddressLineOne` differs from the line the customer typed | Show the corrected address and ask the customer to confirm it |
| `Dpv` is `S` | Ask the customer to correct the apartment or suite number |
| `Dpv` is `D` | Ask for the apartment or suite number |
| `DpvNoStat` is `Y` | Accept with a warning: USPS lists the address as vacant, receiving mail through a drop or not yet receiving mail |
| `Dpv` is `Y` | Accept |

A correction does not always lower `Confidence`: `1010 Cawthen Ln, Alamogordo NM 88310` verifies as `1010 Cauthen Ln` with a `Confidence` of 1, so compare the street line too. A plain comparison also flags standardized abbreviations, such as Avenue to Ave, which costs the customer one confirmation.

When a building has several units and the input names none, CASS returns the building's default ZIP+4 rather than the unit's own. `MatchInformation` then reads `Address verified (default ZIP+4, missing unit details)` and `DpvFootnotes` on the CASS record includes `N1`: the street address is valid but the unit is missing. The [API reference](https://docs.addresszen.com/docs/api/address-verify) lists every footnote code.

`MatchInformation` is set on a match as well as on a no match. It is written for people, so it is safe to show the customer. Do not parse it: the wording may change.

```go title="checkout.go"
package main

import (
	"context"
	"fmt"
	"log"
	"strings"

	addresszen "go.addresszen.com/sdk"
)

// checkoutAction takes the first address line the customer entered as typed.
func checkoutAction(result addresszen.VerifyResponseResult, typed string) string {
	m := result.AsUsaVerifyMatch()
	if m == nil {
		return "reject"
	}
	cass := m.Match.AsUsaCassVerifiedAddress()
	if cass == nil || cass.Dpv == "N" || cass.Dpv == "" {
		return "reject" // no US match, or not a delivery point
	}
	if m.Confidence < 1 || !strings.EqualFold(m.AddressLineOne, strings.TrimSpace(typed)) {
		return "confirm"
	}
	switch {
	case cass.Dpv == "S":
		return "fix-unit"
	case cass.Dpv == "D":
		return "ask-unit"
	case cass.DpvNoStat == "Y":
		return "warn"
	}
	return "accept"
}

func main() {
	client := addresszen.NewClient("ak_test")
	typed := "1600 Pennsylvania Avenue"
	res, err := client.AddressVerify(context.Background(), addresszen.AddressVerifyBody{
		Query: typed,
		City:  new("Washington"),
		State: new("DC"),
	}, nil)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(checkoutAction(res.Result, typed))
}
```

This prints `confirm` for the Pennsylvania Avenue input above.

## Send the address in parts
Put the street line in `Query` and set `ZipCode`, or `City` and `State`. These fields are optional, so set them with `new(value)`.

```go title="verify_parts.go"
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
		Query:   "1010 Cauthen Ln",
		ZipCode: new("88310"),
	}, nil)
	if err != nil {
		log.Fatal(err)
	}
	if m := res.Result.AsUsaVerifyMatch(); m != nil {
		fmt.Println(m.AddressLineOne, m.ZipCode)
	}
}
```

`ZipCode` accepts `88310-5631`, `883105631` or `88310`. `State` takes the two-letter abbreviation.

## Verify outside the United States
Set `Context` on `AddressVerifyParams` to the country's ISO 3166-1 alpha-3 code. Outside the United States `Match.AsAddress()` returns an `*Address`, the same type `RetrieveAddress()` returns, with a `Dataset` and a `Native` record from that country's source. The result is a `UsaVerifyMatch` or `UsaVerifyNoMatch` in every country, despite the name, and `Match` holds the address from that country's dataset.

```go title="verify_elsewhere.go"
package main

import (
	"context"
	"fmt"
	"log"

	addresszen "go.addresszen.com/sdk"
)

func main() {
	client := addresszen.NewClient("ak_test")
	res, err := client.AddressVerify(context.Background(),
		addresszen.AddressVerifyBody{Query: "55 Rue du Faubourg Saint-Honoré, 75008 Paris"},
		&addresszen.AddressVerifyParams{Context: "FRA"})
	if err != nil {
		log.Fatal(err)
	}
	if m := res.Result.AsUsaVerifyMatch(); m != nil {
		if addr := m.Match.AsAddress(); addr != nil {
			fmt.Println(addr.Line1, addr.Dataset)
		}
	}
}
```

The top-level fields, `AddressLineOne` to `CountryISO2`, are filled for every country. See [responses](https://docs.addresszen.com/docs/sdks/go/responses) for every type a result can take.

## Cost
Every verification the CASS engine answers costs one lookup, matched or not. A query that cannot be parsed into an address costs nothing. A verification still running after 9.5 seconds returns an `*APIError` with status `429`.

See [`AddressVerify()`](https://docs.addresszen.com/docs/sdks/go/endpoints/address-verify) for the parameters.
