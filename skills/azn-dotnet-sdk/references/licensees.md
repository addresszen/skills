# Licensees

A licensee is one of your customers using AddressZen through your key. Sub-licensing lets a platform serve many customers from one account and one bill while tracking each customer's usage separately. The licensee methods create, list, update and cancel them.

Your key must be enabled for sub-licensing; [contact us](https://addresszen.com/contact) to switch one over. Every method needs a [Management Key](https://docs.addresszen.com/docs/sdks/dotnet/setup#management-key).

## Add a licensee
Call `CreateLicenseeAsync()` with the client's legal name and address. The result carries the licensee's own key, beginning `sl_`, in `Key`. The other methods identify the licensee by that key.

```csharp title="Create.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test", Environment.GetEnvironmentVariable("ADDRESSZEN_MANAGEMENT_KEY"));

var licensee = (await client.CreateLicenseeAsync("ak_test", new CreateLicenseeBody
{
    Name = "Acme Inc",
    Address = "1010 Cauthen Ln, Alamogordo, NM",
    Postcode = "88310",
    Whitelist = ["https://www.example.com"],
})).Result;

Console.WriteLine(licensee.Key);
```

`Postcode` takes the customer's ZIP or postal code, whatever their country. `Whitelist` lists the URLs the licensee's key may be used from.

## List licensees
`ListLicenseesAsync()` returns 10 per call by default and up to 100 with `Limit`, oldest first, without canceled ones. `Query` filters by name. To fetch the next page, set `StartingAfter` to the last licensee's `Id`. `HasMore` says whether another page exists.

```csharp title="List.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test", Environment.GetEnvironmentVariable("ADDRESSZEN_MANAGEMENT_KEY"));

var query = new ListLicenseesParams { Limit = 100 };
LicenseesResult page;

do
{
    page = (await client.ListLicenseesAsync("ak_test", query)).Result;
    foreach (var licensee in page.Licensees)
    {
        Console.WriteLine($"{licensee.Name}: {licensee.Daily.Count} lookups today");
        query.StartingAfter = licensee.Id;
    }
} while (page.HasMore);
```

## Change or cancel
Pass your key and the licensee's `sl_` key:

- `UpdateLicenseeAsync()` changes the `Address`, `Postcode`, allowed URLs (`Whitelist`) or `Daily` limit. The name is fixed at creation: the API ignores a new one
- `RegenerateLicenseeKeyAsync()` issues a new `sl_` key. The old one stops working at once
- `DeleteLicenseeAsync()` cancels the licensee. Its key stops working. Contact us to reverse it

`RetrieveLicenseeAsync()` returns one licensee by its `sl_` key.

## Licensee usage
Set `Licensee` on `KeyUsageParams` or `KeyLogsParams`. See [API keys](https://docs.addresszen.com/docs/sdks/dotnet/keys#usage-export).

To send requests on a licensee's behalf, create a client with its `sl_` key in place of your API key.

See [`CreateLicenseeAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/create-licensee) and [`ListLicenseesAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/list-licensees) for the body and parameters.
