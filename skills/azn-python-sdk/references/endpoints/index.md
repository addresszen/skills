# Endpoints

Each API operation is one method on `AddressZen`. Operations are grouped by resource. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

- [`address_verify`](https://docs.addresszen.com/docs/sdks/python/endpoints/address-verify): Verifies an address against the USPS Coding Accuracy Support System (CASS) and returns it standardized and corrected.
- [`find_address`](https://docs.addresszen.com/docs/sdks/python/endpoints/find-address): Returns address suggestions for a partial address, ranked by relevance.
- [`retrieve_address`](https://docs.addresszen.com/docs/sdks/python/endpoints/retrieve-address): Returns the full address for an autocomplete suggestion id.

## Keys

- [`key_availability`](https://docs.addresszen.com/docs/sdks/python/endpoints/key-availability): Returns public information on an API Key: whether it can be used right now (`available`), the search contexts the key is licensed for (`contexts`) and the context that best matches the caller's IP address (`context`).
- [`key_details`](https://docs.addresszen.com/docs/sdks/python/endpoints/key-details): Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve.
- [`update_key_details`](https://docs.addresszen.com/docs/sdks/python/endpoints/update-key-details): Updates a key's settings and returns its private details.
- [`key_usage`](https://docs.addresszen.com/docs/sdks/python/endpoints/key-usage): Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown.
- [`key_logs`](https://docs.addresszen.com/docs/sdks/python/endpoints/key-logs): Returns a CSV of the charged lookups made on a key, one row per request.

## Licensees

- [`list_licensees`](https://docs.addresszen.com/docs/sdks/python/endpoints/list-licensees): Returns a key's licensees, oldest first, up to 100 per request.
- [`create_licensee`](https://docs.addresszen.com/docs/sdks/python/endpoints/create-licensee): Creates a licensee on a key and returns it with its generated `sl_` key.
- [`delete_licensee`](https://docs.addresszen.com/docs/sdks/python/endpoints/delete-licensee): Cancels a licensee.
- [`retrieve_licensee`](https://docs.addresszen.com/docs/sdks/python/endpoints/retrieve-licensee): Returns a licensee by its `sl_` key.
- [`update_licensee`](https://docs.addresszen.com/docs/sdks/python/endpoints/update-licensee): Updates a licensee's address, postcode, allowed URLs and daily limit.
- [`regenerate_licensee_key`](https://docs.addresszen.com/docs/sdks/python/endpoints/regenerate-licensee-key): Regenerates a licensee's key and returns the licensee with the new key.

## Configs

- [`list_configs`](https://docs.addresszen.com/docs/sdks/python/endpoints/list-configs): Returns every configuration stored against a key, oldest first.
- [`create_config`](https://docs.addresszen.com/docs/sdks/python/endpoints/create-config): Creates a named configuration on a key and returns it.
- [`delete_config`](https://docs.addresszen.com/docs/sdks/python/endpoints/delete-config): Permanently deletes a configuration object.
- [`retrieve_config`](https://docs.addresszen.com/docs/sdks/python/endpoints/retrieve-config): Returns a configuration by name.
- [`update_config`](https://docs.addresszen.com/docs/sdks/python/endpoints/update-config): Replaces a configuration's payload and returns the updated configuration.

## Emails

- [`email_validation`](https://docs.addresszen.com/docs/sdks/python/endpoints/email-validation): Validates an email address and reports whether it is deliverable.

## Phone Numbers

- [`phone_number_validation`](https://docs.addresszen.com/docs/sdks/python/endpoints/phone-number-validation): Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to.

## Place Search

- [`find_place`](https://docs.addresszen.com/docs/sdks/python/endpoints/find-place): Returns place suggestions for a query, ranked by relevance.
- [`resolve_place`](https://docs.addresszen.com/docs/sdks/python/endpoints/resolve-place): Returns the full place for a place ID taken from a `/places` suggestion.
