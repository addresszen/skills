# `$client->deleteLicensee()`

Cancels a licensee. Its key stops working and it drops out of the licensee list. Contact us to reverse it.

## Endpoint

`DELETE /keys/{key}/licensees/{licensee}`

See the [API reference](https://docs.addresszen.com/docs/api/delete-licensee) for this endpoint.

This operation needs a Management Key. Pass it as the second argument to `AddressZen::client()`, which sends it in the `Authorization` header. See [setup](https://docs.addresszen.com/docs/sdks/php/setup).

## Signature

```php
public function deleteLicensee(string $key, string $licensee): DeleteLicenseeResponse
```

## Arguments

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `$key` | `string` | yes | The API Key. Begins `ak_`. |
| `$licensee` | `string` | yes | Uniquely identifies a licensee. |

## Query parameters

_None._

## Response

`AddressZen\Responses\DeleteLicenseeResponse`. Read fields as properties, such as `$response->result`, or as an array with the API's field names. `toArray()` returns the decoded body.

## Errors

An HTTP error throws `ApiException` with the HTTP status, the API error code from `getCode()` and the decoded body. A transport failure throws `TransporterException`. See [error handling](https://docs.addresszen.com/docs/sdks/php/errors).

## Example

```php title="delete-licensee.php"
<?php

declare(strict_types=1);

use AddressZen\AddressZen;

require 'vendor/autoload.php';

$client = AddressZen::client('ak_test', getenv('ADDRESSZEN_MANAGEMENT_KEY') ?: null);

$response = $client->deleteLicensee('ak_test', 'YOUR_LICENSEE_KEY');

echo 'Deleted: ', $response->result->deleted, PHP_EOL;
```
