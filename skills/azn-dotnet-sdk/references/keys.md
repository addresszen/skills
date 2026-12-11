# API keys

The key methods report whether a key can take requests, read or change its limits and export its usage. All of them except `KeyAvailabilityAsync()` need a [Management Key](https://docs.addresszen.com/docs/sdks/dotnet/setup#management-key), passed as the second constructor argument or as `AddressZenOptions.ManagementKey`.

## Key status
Call `KeyAvailabilityAsync()`. It needs no credentials and costs nothing, so it also works as a health check.

```csharp title="Availability.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test");

var key = (await client.KeyAvailabilityAsync("ak_test")).Result;

Console.WriteLine(key.Available);
foreach (var country in key.Contexts)
{
    Console.WriteLine(country.Iso3);
}
```

`Available` is `false` when the key has no lookups left, has hit a daily limit or is called from a URL it does not allow. `Contexts` lists the licensed countries; pass an `Iso3` code as `Context` to [`FindAddressAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/find-address).

## Remaining lookups
`KeyDetailsAsync()` returns `LookupsRemaining`, the daily, monthly and per-IP limits, allowed URLs, notification settings and datasets.

```csharp title="Details.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test", Environment.GetEnvironmentVariable("ADDRESSZEN_MANAGEMENT_KEY"));

var details = (await client.KeyDetailsAsync("ak_test")).Result;

Console.WriteLine($"{details.LookupsRemaining} lookups left, daily limit {details.DailyLimit.Limit?.ToString() ?? "none"}");
```

## Limits
Call `UpdateKeyDetailsAsync()` with only the settings to change. A property you leave unset is not sent, so its setting stays as it is. Nested settings are classes of their own, such as `UpdateKeyDetailsDailyLimit` and `UpdateKeyDetailsNotifications`.

```csharp title="Update.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test", Environment.GetEnvironmentVariable("ADDRESSZEN_MANAGEMENT_KEY"));

await client.UpdateKeyDetailsAsync("ak_test", new UpdateKeyDetailsBody
{
    DailyLimit = new UpdateKeyDetailsDailyLimit { Limit = 1000 },
    AllowedUrls = ["https://www.example.com"],
});
```

A setting the API clears with `null`, such as a daily limit or a balance threshold, is a `Scalar?`. Leave it unset to keep the setting; set it to `Scalar.Null` to send `null` and clear it. So `new UpdateKeyDetailsDailyLimit { Limit = Scalar.Null }` removes the daily limit, `AllowedUrls = []` removes the URL restriction and `Notifications = new UpdateKeyDetailsNotifications { Enabled = false }` stops notification emails. See [`UpdateKeyDetailsAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/update-key-details) for every field.

## Usage export
`KeyUsageAsync()` returns totals and a daily breakdown. `KeyLogsAsync()` returns each billable lookup as a CSV string. Both take `Start` and `End` as UNIX timestamps in milliseconds.

```csharp title="Usage.cs"
using AddressZen;

using var client = new AddressZenClient("ak_test", Environment.GetEnvironmentVariable("ADDRESSZEN_MANAGEMENT_KEY"));
var start = DateTimeOffset.UtcNow.AddDays(-7).ToUnixTimeMilliseconds();
var end = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

var usage = (await client.KeyUsageAsync("ak_test", new KeyUsageParams { Start = start, End = end })).Result;
foreach (var day in usage.DailyCount)
{
    Console.WriteLine($"{day.Date}: {day.Count}");
}

var csv = await client.KeyLogsAsync("ak_test", new KeyLogsParams { Start = start, End = end });
await File.WriteAllTextAsync("lookups.csv", csv);
```

Set `Licensee` on the same parameters to report one [licensee's](https://docs.addresszen.com/docs/sdks/dotnet/licensees) usage.
