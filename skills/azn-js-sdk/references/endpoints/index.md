# Endpoints

Each API operation is one function. Operations are grouped by resource. Examples use the `ak_test` key and placeholder identifiers; replace them with your own before running.

## Address Search

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`addressVerify`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/address-verify) | `POST /verify/addresses` | API key | Verifies an address against the USPS Coding Accuracy Support System (CASS) and returns it standardized and corrected. |
| [`findAddress`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/find-address) | `GET /autocomplete/addresses` | API key | Returns address suggestions for a partial address, ranked by relevance. |
| [`retrieveAddress`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/retrieve-address) | `GET /autocomplete/addresses/{address}/usa` | API key | Returns the full address for an autocomplete suggestion id. |

## Keys

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`keyAvailability`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/key-availability) | `GET /keys/{key}` | Key in path | Returns public information on an API Key: whether it can be used right now (`available`), the search contexts the key is licensed for (`contexts`) and the context that best matches the caller's IP address (`context`). |
| [`keyDetails`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/key-details) | `GET /keys/{key}/details` | Management Key | Returns private data on a key: remaining lookups, licensed datasets, usage limits, notification settings and the search contexts the key can serve. |
| [`updateKeyDetails`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/update-key-details) | `PUT /keys/{key}/details` | Management Key | Updates a key's settings and returns its private details. |
| [`keyUsage`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/key-usage) | `GET /keys/{key}/usage` | Management Key | Reports the number of lookups a key consumed over a date range, as a total and a daily breakdown. |
| [`keyLogs`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/key-logs) | `GET /keys/{key}/lookups` | Management Key | Returns a CSV of the charged lookups made on a key, one row per request. |

## Licensees

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`listLicensees`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/list-licensees) | `GET /keys/{key}/licensees` | Management Key | Returns a key's licensees, oldest first, up to 100 per request. |
| [`createLicensee`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/create-licensee) | `POST /keys/{key}/licensees` | Management Key | Creates a licensee on a key and returns it with its generated `sl_` key. |
| [`deleteLicensee`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/delete-licensee) | `DELETE /keys/{key}/licensees/{licensee}` | Management Key | Cancels a licensee. |
| [`retrieveLicensee`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/retrieve-licensee) | `GET /keys/{key}/licensees/{licensee}` | Management Key | Returns a licensee by its `sl_` key. |
| [`updateLicensee`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/update-licensee) | `POST /keys/{key}/licensees/{licensee}` | Management Key | Updates a licensee's address, postcode, allowed URLs and daily limit. |
| [`regenerateLicenseeKey`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/regenerate-licensee-key) | `POST /keys/{key}/licensees/{licensee}/regenerate-key` | Management Key | Regenerates a licensee's key and returns the licensee with the new key. |

## Configs

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`listConfigs`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/list-configs) | `GET /keys/{key}/configs` | Management Key | Returns every configuration stored against a key, oldest first. |
| [`createConfig`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/create-config) | `POST /keys/{key}/configs` | Management Key | Creates a named configuration on a key and returns it. |
| [`deleteConfig`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/delete-config) | `DELETE /keys/{key}/configs/{config}` | Management Key | Permanently deletes a configuration object. |
| [`retrieveConfig`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/retrieve-config) | `GET /keys/{key}/configs/{config}` | Key in path | Returns a configuration by name. |
| [`updateConfig`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/update-config) | `POST /keys/{key}/configs/{config}` | Management Key | Replaces a configuration's payload and returns the updated configuration. |

## Emails

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`emailValidation`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/email-validation) | `GET /emails` | API key | Validates an email address and reports whether it is deliverable. |

## Phone Numbers

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`phoneNumberValidation`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/phone-number-validation) | `GET /phone_numbers` | API key | Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to. |

## Place Search

| Function | Endpoint | Auth | Description |
| -------- | -------- | ---- | ----------- |
| [`findPlace`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/find-place) | `GET /places` | API key | Returns place suggestions for a query, ranked by relevance. |
| [`resolvePlace`](https://docs.addresszen.com/docs/sdks/typescript/endpoints/resolve-place) | `GET /places/{place}` | API key | Returns the full place for a place ID taken from a `/places` suggestion. |
