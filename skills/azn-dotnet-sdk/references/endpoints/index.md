# Endpoints

Each API operation is one method on the client, named from its operation ID and grouped here by API area. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

- [`AddressVerifyAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/address-verify): Verifies an address against the USPS Coding Accuracy Support System (CASS) and returns it standardized and corrected.
- [`FindAddressAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/find-address): Returns address suggestions for a partial address, ranked by relevance.
- [`RetrieveAddressAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/retrieve-address): Returns the full address for an autocomplete suggestion id.

## Keys

- [`KeyAvailabilityAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/key-availability): Returns public information on an API Key: whether it can be used right now (`available`), the search contexts the key is licensed for (`contexts`) and the context that best matches the caller's IP address (`context`).
- [`KeyDetailsAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/key-details): Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve.
- [`UpdateKeyDetailsAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/update-key-details): Updates a key's settings and returns its private details.
- [`KeyUsageAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/key-usage): Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.
- [`KeyLogsAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/key-logs): Returns a CSV of the charged lookups made on a key, one row per request.

## Licensees

- [`ListLicenseesAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/list-licensees): Returns a key's licensees, oldest first, up to 100 per request.
- [`CreateLicenseeAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/create-licensee): Creates a licensee on a key and returns it with its generated `sl_` key.
- [`RetrieveLicenseeAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/retrieve-licensee): Returns a licensee by its `sl_` key.
- [`DeleteLicenseeAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/delete-licensee): Cancels a licensee.
- [`UpdateLicenseeAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/update-licensee): Updates a licensee's address, postcode, allowed URLs and daily limit.
- [`RegenerateLicenseeKeyAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/regenerate-licensee-key): Regenerates a licensee's key and returns the licensee with the new key.

## Configs

- [`ListConfigsAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/list-configs): Returns every configuration stored against a key, oldest first.
- [`CreateConfigAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/create-config): Creates a named configuration on a key and returns it.
- [`RetrieveConfigAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/retrieve-config): Returns a configuration by name.
- [`DeleteConfigAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/delete-config): Permanently deletes a configuration object.
- [`UpdateConfigAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/update-config): Replaces a configuration's payload and returns the updated configuration.

## Emails

- [`EmailValidationAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/email-validation): Validates an email address and reports whether it is deliverable.

## Phone Numbers

- [`PhoneNumberValidationAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/phone-number-validation): Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to.

## Place Search

- [`FindPlaceAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/find-place): Returns place suggestions for a query, ranked by relevance.
- [`ResolvePlaceAsync()`](https://docs.addresszen.com/docs/sdks/dotnet/endpoints/resolve-place): Returns the full place for a place ID taken from a `/places` suggestion.
