# Responses

Every method returns a class built from the API's JSON. Fields are PascalCase properties: `line_1` is `Line1` and `zip_code` is `ZipCode`.

```csharp title="Fields.cs"
var response = await client.RetrieveAddressAsync("usps_Z108703633|123||1119");
var address = response.Result;

Console.WriteLine($"{address.Line1}, {address.LastLine}");
```

## Types
All in the `AddressZen` namespace.

| Kind | Examples |
| --- | --- |
| One class per operation response | `VerifyResponse`, `AutocompleteResponse`. Each has `Code`, `Message` and `Result` |
| Everything inside a result | `UsaVerifyMatch`, `Address`, `AddressSuggestion`, `Licensee`, `Config` and the native records |
| Request classes | `<Operation>Params` for query parameters and `<Operation>Body` for request bodies, such as `FindAddressParams` and `AddressVerifyBody` |

Nullability follows the API: a field the API can leave out or send as `null` is nullable, so the compiler shows where to check.

## Fields with more than one shape
Some results come in one of several forms, and the SDK picks the class that matches. The property is an interface; match on the class.

| Field | Classes |
| --- | --- |
| `AddressVerifyAsync()` result, `IVerifyResponseResult` | `UsaVerifyMatch`, or `UsaVerifyNoMatch` when no address matches |
| `UsaVerifyMatch.Match`, `IUsaVerifyMatchMatch` | `UsaCassVerifiedAddress` for a US address verified against USPS data, or `Address` for an address outside the US |
| `EmailValidationAsync()` result, `IEmailResponseResult` | `Email`, or `UnknownEmail` when deliverability cannot be checked |
| `PhoneNumberValidationAsync()` result, `IPhoneNumberResponseResult` | `PhoneNumber`, or `InvalidPhoneNumber` |
| `Address.Native`, `INativeRecord` | One class per dataset, such as `UspsAddress`, or `UnknownNativeRecord` |
| `Place.Native`, `IPlaceNative` | `GeonamesPlace`, or `UnknownPlaceNative` |

Fields every form has, such as `Confidence` and `ZipCode` on a verify result, are on the interface and read without a match.

```csharp title="Union.cs"
var result = (await client.AddressVerifyAsync(new AddressVerifyBody("1010 Cauthen Ln, Alamogordo, NM 88310"))).Result;

if (result is UsaVerifyMatch { Match: UsaCassVerifiedAddress cass })
{
    Console.WriteLine($"{cass.Address1}, {cass.City} {cass.State} {cass.ZipCode}, DPV {cass.Dpv}");
}
```

## Values of more than one type
A few fields can arrive as more than one JSON type, such as a number or a string. They are `Scalar`, which keeps the value as sent. Read it with `AsString()`, `TryGetInt64()`, `TryGetDouble()` or `TryGetBoolean()`, and check `Kind` for the JSON type. In a request body, a `Scalar` takes a number, string or boolean directly, and `Scalar.Null` sends `null`.

```csharp title="Scalar.cs"
var key = (await client.KeyAvailabilityAsync("ak_test")).Result;

Console.WriteLine(key.Context.AsString());
```

## New API values
Your integration keeps working when the API adds something.

- **Fields with a fixed set of values**, such as `Dpv` on a verified address, are `string`, with the known values in the XML docs. A value added after your SDK version arrives as it was sent, so compare against the values you handle and fall through for the rest.
- **New fields** land in `AdditionalProperties` on the object that holds them, as `JsonElement`s, and are written back if you serialize the object.
- **A new form of a result**, such as a native record for a new dataset, arrives as an `Unknown…` class that keeps the raw JSON in `Value`.

A field the API sends with a different shape from the one this SDK version expects does not fail the response either. A number sent as a string, or a string sent as a number, is converted. Any other wrong value, such as a fraction where a whole number belongs, reads as `null`, or `0` or `false` for a property that cannot be null, and a list the API leaves out, sends as `null` or sends as something else comes back empty. Only a body that is not JSON at all throws `UnserializableResponseException`, with the raw `Body`. See [errors](https://docs.addresszen.com/docs/sdks/dotnet/errors).

## Native record
`Native` on an `Address` is the raw record from the address's source dataset, as a class named for the dataset: `UspsAddress` for the United States, `GnafAddress` for Australia, `MoisAddress` for South Korea and so on. The `Dataset` property on the address says which. A dataset the SDK does not know yet comes back as `UnknownNativeRecord`, so a new dataset never breaks your integration. `Native` is `null` when the API sends no record.

```csharp title="Native.cs"
var address = (await client.RetrieveAddressAsync("usps_Z108703633|123||1119")).Result;

switch (address.Native)
{
    case UspsAddress usps:
        Console.WriteLine(usps.CarrierRouteId);
        break;
    case UnknownNativeRecord unknown:
        Console.WriteLine(unknown.Value.GetProperty("dataset"));
        break;
}
```

The [data sources](https://docs.addresszen.com/docs/data) pages document every dataset's fields.

## JSON
Every response class serializes back to the API's JSON with `System.Text.Json`, field names and unknown fields included. `KeyLogsAsync()` is the one operation that returns text: a CSV string.
