# Address verification

`AddressVerifyAsync()` checks a US address against the USPS Coding Accuracy Support System (CASS). It returns the address corrected and standardized, with its ZIP+4 code and USPS delivery data.

```csharp title="Verify.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test");

var result = (await client.AddressVerifyAsync(new AddressVerifyBody("1010 Cauthen Ln, Alamogordo, NM 88310"))).Result;

switch (result)
{
    case UsaVerifyNoMatch noMatch:
        Console.WriteLine($"No match: {noMatch.MatchInformation}");
        break;
    case UsaVerifyMatch { Match: UsaCassVerifiedAddress cass } match:
        Console.WriteLine($"{match.AddressLineOne}, {match.City}, {match.State} {cass.ZipCode}");
        Console.WriteLine($"DPV {cass.Dpv}, county {cass.County}");
        break;
    case UsaVerifyMatch { Match: Address address }:
        Console.WriteLine($"{address.Line1}, {address.LastLine}");
        break;
}
```

The address goes in the request body, `AddressVerifyBody`, whose one required field is the constructor argument. Query parameters, such as `Context` and `Tags`, go in an optional `AddressVerifyParams`, the second argument. Your key needs address verification enabled, or the call throws an `ApiException` with status `401`.

## Read a match
A match is a `UsaVerifyMatch`. The standardized address is at the top level, in `AddressLineOne`, `AddressLineTwo`, `City`, `State` and `ZipCode`. The full USPS record behind it is in `Match`, a `UsaCassVerifiedAddress` for a US address. The example above returns ZIP+4 `88310-5631`. The [API reference](https://docs.addresszen.com/docs/api/address-verify) lists every field, including county, congressional district, time zone and coordinates.

## Check deliverability
Check `Dpv` on the CASS record, the USPS Delivery Point Validation result. `Y` means USPS confirms the address as a delivery point. `D` means the apartment or suite number is missing, `S` means it is extra or incorrect and `N` means USPS does not confirm the address.

`Confidence` measures something else, how well your input matched an address, and the two can disagree. `123 Main St, Springfield, CO 81073` scores a `Confidence` of `1` but a `Dpv` of `N`: the street exists, but USPS does not confirm the number.

## Handle no match
An address that cannot be verified still returns without an exception, as a `UsaVerifyNoMatch` with `Match` null, a `Count` of `0`, empty address fields and the reason in `MatchInformation`, such as `Address not found` or `House number not valid for this street`. The wording may change, so do not parse it. `MatchInformation`, `Count`, `Confidence` and the address fields are on `IVerifyResponseResult`, so they read without a type check.

CASS corrects what it can first: an address with the wrong city or state for its ZIP code still verifies, with the corrected values.

## Fit and confidence
Both run from 0 to 1. `Fit` compares only the parts you sent, so `1010 Cauthen Ln` with a ZIP code and nothing else can score a `Fit` of 1. `Confidence` also counts the parts you left out, so the same input scores below 1.

## Send the address in parts
Put the street line in `Query` and set `ZipCode`, or `City` and `State`.

```csharp title="VerifyParts.cs"
var result = (await client.AddressVerifyAsync(new AddressVerifyBody("1010 Cauthen Ln") { ZipCode = "88310" })).Result;

if (result is UsaVerifyMatch match)
{
    Console.WriteLine($"{match.City}, {match.State} {match.ZipCode}");
}
```

`ZipCode` accepts `88310-5631`, `883105631` or `88310`. `State` takes the two-letter abbreviation.

## Verify outside the United States
Set `Context` on `AddressVerifyParams` to the country's ISO 3166-1 alpha-3 code. Outside the United States `Match` is an `Address`, the class `RetrieveAddressAsync()` returns, with a `Dataset` and a `Native` record from that country's source.

```csharp title="VerifyElsewhere.cs"
var result = (await client.AddressVerifyAsync(
    new AddressVerifyBody("55 Rue du Faubourg Saint-Honoré, 75008 Paris"),
    new AddressVerifyParams { Context = "FRA" })).Result;

if (result is UsaVerifyMatch { Match: Address address })
{
    Console.WriteLine($"{address.Dataset}: {address.Line1}, {address.LastLine}");
}
```

The top-level fields, `AddressLineOne` to `CountryIso2`, are filled for every country. See [responses](https://docs.addresszen.com/docs/sdks/dotnet/responses) for every class a result can take.

## Cost
Every verification the CASS engine answers costs one lookup, matched or not. A query that cannot be parsed into an address costs nothing. A verification still running after 9.5 seconds throws an `ApiException` with status `429`.

See [`AddressVerifyAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/address-verify) for the parameters.
