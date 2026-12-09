---
name: azn-dotnet-sdk
description: Use when integrating the AddressZen .NET SDK (AddressZen on NuGet) from C#. Covers US address verification, autocomplete, email and phone validation, API keys, licensees, dependency injection and error handling, plus a reference for every API operation.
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

# AddressZen .NET SDK

Call the AddressZen API from C# with one typed `…Async` method per API operation. Runs on .NET 8 or later, and on .NET Framework 4.6.2 or later through `netstandard2.0`.

```bash
dotnet add package AddressZen
```

```csharp
using AddressZen;

using var client = new AddressZenClient("ak_test");

var response = await client.AddressVerifyAsync(new AddressVerifyBody("1010 Cauthen Ln, Alamogordo, NM 88310"));
if (response.Result is UsaVerifyMatch match)
{
    Console.WriteLine($"{match.AddressLineOne}, {match.City}, {match.State} {match.ZipCode}");
}
else
{
    Console.WriteLine("No match");
}
```

Create one client and reuse it; it is thread-safe. Each API operation is one method on it, named from its operation ID: `AddressVerifyAsync()`, `FindAddressAsync()`, `RetrieveAddressAsync()`, `FindPlaceAsync()`, `ResolvePlaceAsync()`, `EmailValidationAsync()`, `PhoneNumberValidationAsync()`, `KeyAvailabilityAsync()`, `KeyDetailsAsync()`, `KeyUsageAsync()`, `KeyLogsAsync()`, `ListLicenseesAsync()` and so on. Arguments: path parameters as strings, then a `<Operation>Body` for operations with a JSON body, then an optional `<Operation>Params` for query parameters, then a `CancellationToken`. Required fields are constructor arguments, so the address of `AddressVerifyBody` and the input of `EmailValidationParams` and `PhoneNumberValidationParams` go in the constructor; everything else is an object initializer in PascalCase, as in `client.FindAddressAsync(new FindAddressParams { Query = "1010 Cauthen Ln", Limit = 5 })`. Responses are classes with PascalCase properties (`zip_code` is `ZipCode`). `references/endpoints/` has one page per method.

## Rules agents get wrong

- **Verify returns a match or no match.** `AddressVerifyAsync()`'s `Result` is `IVerifyResponseResult`: `UsaVerifyMatch` or `UsaVerifyNoMatch`. A no match is a 200, not an exception. A match's `Match` is itself an interface: `UsaCassVerifiedAddress` for a US address, `Address` for an address from another country. Match with `is`; fields every form shares, such as `Confidence`, `ZipCode` and `MatchInformation`, are on the interface.
- **Autocomplete is two calls.** `FindAddressAsync()` returns `AddressSuggestion` hits with an `Id`; pass the chosen `Id` to `RetrieveAddressAsync()` for the full `Address`.
- **Other unions.** Email is `Email` or `UnknownEmail`, phone `PhoneNumber` or `InvalidPhoneNumber`. `Address.Native` is the dataset's own record (`UspsAddress`, `GnafAddress`, ...), `UnknownNativeRecord` for a dataset the SDK does not know, or `null`; a US address from `usps` has none.
- **Responses never fail on shape.** Fields with a fixed set of values are `string`, so new API values never throw. Unknown fields land in `AdditionalProperties`.
- **`Scalar`** holds a value that can be more than one JSON type (`Latitude`, `Longitude`, `CountyNumber` on some classes); read it with `AsString()`, `TryGetInt64()` or `TryGetDouble()`. In update bodies, a `Scalar?` left unset is not sent and `Scalar.Null` sends `null` to clear the setting.
- **Boolean-like query flags are strings:** `BiasIp = "true"`, `CurrentCarrier = "true"`.
- **Timestamps** such as `KeyUsageParams.Start` are UNIX milliseconds as `long`.
- **Licensee paging.** `ListLicenseesAsync()` returns up to 100 per call; set `StartingAfter` to the `Id` of the last licensee to fetch the next page while `HasMore` is true.

## Authentication and errors

Pass the API key to the constructor. Key management (except `KeyAvailabilityAsync()`), licensee and config methods also need a Management Key (`uk_...`) as the second argument, or `AddressZenOptions.ManagementKey`. The SDK sends credentials in the `Authorization` header; load the Management Key from configuration or a secret store and never ship it to a browser. An HTTP error throws `ApiException` with `StatusCode`, the API error `Code` (such as 4010 for an invalid key), `Message` and the raw `Body`. A body the SDK cannot read throws `UnserializableResponseException`, and a Management Key operation without a key throws `MissingManagementKeyException` before any request; all derive from `AddressZenException`. Network failures throw `HttpRequestException` and timeouts `TaskCanceledException`. The SDK never retries: a timed-out lookup may already be charged. See [error handling](./references/errors.md).

## ASP.NET Core

Register the options and a typed client, then inject `IAddressZenClient` (also the type to mock in tests):

```csharp
builder.Services.AddSingleton(new AddressZenOptions { ApiKey = builder.Configuration["AddressZen:ApiKey"]! });
builder.Services.AddHttpClient<IAddressZenClient, AddressZenClient>();
```

Call the SDK from your server only; have the browser call an endpoint of yours, and pass `HttpContext.RequestAborted` as the cancellation token. See [setup](./references/setup.md).

## References

- [Setup](./references/setup.md): constructors, options, your own `HttpClient`, `IHttpClientFactory`, timeouts and cancellation
- [Address verification](./references/address-verify.md)
- [Autocomplete](./references/autocomplete.md)
- [Email validation](./references/email-validation.md)
- [Phone validation](./references/phone-validation.md)
- [API keys](./references/keys.md)
- [Licensees](./references/licensees.md)
- [Responses](./references/responses.md): interfaces and pattern matching, `Scalar`, `AdditionalProperties`, native records
- [Error handling](./references/errors.md)
- [Operations](./references/endpoints/)
