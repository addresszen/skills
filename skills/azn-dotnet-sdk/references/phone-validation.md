# Phone validation

`PhoneNumberValidationAsync()` checks whether a phone number is valid and returns it in national and international format, with its country and network.

```csharp title="Phone.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test");

var result = (await client.PhoneNumberValidationAsync(new PhoneNumberValidationParams("+12025550100"))).Result;

if (result is PhoneNumber phone)
{
    Console.WriteLine($"{phone.InternationalFormat} {phone.Country} {phone.OriginalCarrier?.Name}");
}
```

The number must include its country code: `+1` for the US and Canada, `+81` for Japan. Your key needs phone validation enabled.

## Result
A valid number returns a `PhoneNumber` with:

| Property | Example |
| --- | --- |
| `NationalFormat` | `(202) 555-0100` |
| `InternationalFormat` | `+1 202-555-0100` |
| `IsoCountry` and `IsoCountry2` | `USA` and `US` |
| `Country` | `United States` |
| `OriginalCarrier` | A `Carrier` for the network the number was first assigned to, with `Name` and `NetworkType` such as `mobile`, `landline` or `virtual` |

An invalid number returns an `InvalidPhoneNumber` with `Valid` `false` and every other property null. It is not an error, so check the class before reading the formats. `Valid` is on `IPhoneNumberResponseResult`.

## Current network
Set `CurrentCarrier = "true"` on the parameters to fill `CurrentCarrier` on the result as well. A number can move to another network, so `OriginalCarrier` alone can be out of date. The extra check can be slow, depending on the network, so allow for it in your [request timeout](https://docs.addresszen.com/docs/sdks/dotnet/setup#request-timeout-and-cancellation).

```csharp title="Carrier.cs"
var result = (await client.PhoneNumberValidationAsync(new PhoneNumberValidationParams("+12025550100") { CurrentCarrier = "true" })).Result;
```

## Cost
One lookup per request, including numbers that are invalid or fail to parse.

Use `+12025550100` to test your integration. It always returns the same result, a valid US mobile number on `Test Network`, costs no lookup and needs no phone validation license.

See [`PhoneNumberValidationAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/phone-number-validation) for the parameters.
