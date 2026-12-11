# Autocomplete

`FindAddressAsync()` turns a partial address into suggestions as the user types. `RetrieveAddressAsync()` turns the chosen suggestion into a full address. Each search runs in one country, set with `Context`.

```csharp title="Autocomplete.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test");

var hits = (await client.FindAddressAsync(new FindAddressParams { Query = "1010 Cauthen Ln", Limit = 5 })).Result.Hits;
if (hits.Count == 0)
{
    Console.WriteLine("No matches");
    return;
}

var address = (await client.RetrieveAddressAsync(hits[0].Id)).Result;
Console.WriteLine($"{address.Line1}, {address.LastLine}");
```

## Find suggestions
Call `FindAddressAsync()` with the partial address as `Query`. The response holds `Result.Hits`, a list of `AddressSuggestion` with an `Id` and a `Suggestion` to show. An empty list means nothing matched. The suggestion format may change, so show it as it arrives rather than parsing it.

`FindAddressParams` takes every other [`FindAddressAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/find-address) parameter: `Limit`, `Context` and the filters and biases, such as `StateCode`, `PostalCode` or `BiasLonlat`. Filters restrict results and biases promote them. Several terms for one filter go comma separated, such as `StateCode = "NM,TX"`. To favor addresses near the caller's IP address, set `BiasIp` to `"true"`.

The SDK runs on your server. Have the browser send each keystroke to an endpoint of yours that calls `FindAddressAsync()`, so your key never leaves the server. Pass the request's cancellation token, so a keystroke the user has typed past stops its call.

## Switch country
Set `Context` to a three-letter ISO 3166-1 code, such as `USA`, `CAN` or `JPN`. Without it, the search uses your account's default country. `KeyAvailabilityAsync()` lists the countries a key can search. It needs no credentials and costs nothing.

```csharp title="Countries.cs"
var key = (await client.KeyAvailabilityAsync("ak_test")).Result;

foreach (var country in key.Contexts)
{
    Console.WriteLine($"{country.Emoji} {country.Description} {country.Iso3}");
}

// Context follows your server's IP address, so search the user's choice, defaulting to the US.
var context = "USA";
var hits = (await client.FindAddressAsync(new FindAddressParams { Query = "1010 Cauthen Ln", Context = context })).Result.Hits;
```

Each entry in `Contexts` has `Iso3` (the `Context` code), `Iso2`, `Description`, `Emoji` and `Rgeo`. `Rgeo` says whether the API offers reverse geolocation, finding addresses near a point, in that country. Autocomplete does not use it, so a country picker can ignore it. `Context` is the licensed country that best matches the IP address the request came from, or empty when none does. When the SDK runs on your server, that is your server's address, so take the user's choice over it.

## Retrieve the full address
Pass the hit's `Id` to `RetrieveAddressAsync()`. The result is an `Address` in one US-shaped format, whatever the country: `Line1`, `Line2`, `LastLine`, `City`, `State`, `ZipCode`, `ZipPlus4Code`, `CountryIso` and the other standard fields. A field the country's dataset does not carry is an empty string. See [responses](https://docs.addresszen.com/docs/sdks/dotnet/responses) for how to read it.

`Dataset` names the source. A United States address comes from `usps` and has no native record, so its `Native` is `null`. An address from another country's dataset carries that dataset's raw record in `Native`, so match its type before reading dataset-specific fields.

```csharp title="Native.cs"
var address = (await client.RetrieveAddressAsync("usps_Z108703633|123||1119")).Result;

switch (address.Native)
{
    case null:
        Console.WriteLine($"{address.Dataset}: no native record");
        break;
    case GnafAddress gnaf:
        Console.WriteLine(gnaf.Id);
        break;
    default:
        Console.WriteLine(address.Native.GetType().Name);
        break;
}
```

## Cost
Suggestions are free. Each `RetrieveAddressAsync()` costs one lookup. The API rate limits, then suspends, keys that request suggestions without retrieving any. The default limit is 3,000 suggestion requests per 5 minutes for each key and IP address.

## Search places
`FindPlaceAsync()` and `ResolvePlaceAsync()` work the same way for places: countries, administrative areas, capitals and other administrative seats. `FindPlaceAsync()` returns up to 10 hits, each a `PlaceSuggestion` with an `Id` and a `DescriptiveName` to show. `ResolvePlaceAsync()` turns an `Id` into a `Place`.

```csharp title="Places.cs"
var places = (await client.FindPlaceAsync(new FindPlaceParams { Query = "Alamogordo", CountryIso = "USA" })).Result.Hits;
if (places.Count > 0)
{
    var place = (await client.ResolvePlaceAsync(places[0].Id)).Result;
    Console.WriteLine($"{place.DescriptiveName}: {place.Latitude.AsString()}, {place.Longitude.AsString()}");
}
```

Place suggestions are free. Each `ResolvePlaceAsync()` costs one lookup, and the API rate limits, then suspends, integrations that search without resolving.

## Errors
An HTTP error throws `ApiException`. An unknown suggestion `Id` throws one with status `404`. See [error handling](https://docs.addresszen.com/docs/sdks/dotnet/errors) and [`RetrieveAddressAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/retrieve-address) for the parameters.
