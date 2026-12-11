# `client.phone_number_validation`

Validates a phone number and returns its country, its national and international formats, and the network it was originally assigned to.

Requires an API Key licensed for phone validation.

Every query other than the test numbers below decrements your lookup balance, including a number that fails to parse and a number reported as invalid.

Use a test number to test your integration. Each always returns the same response, costs no lookup and needs no phone validation licence.

| Test number | Response |
| --- | --- |
| `+447700900000` | A valid UK mobile number |
| `+12025550100` | A valid US mobile number |

Any format of a test number is accepted, such as `447700900000`, `00447700900000` or `+1 (202) 555-0100`. In a URL, encode the `+` as `%2B`.

## Endpoint

`GET /phone_numbers`

See the [API reference](https://docs.addresszen.com/docs/api/phone-number-validation) for this endpoint.

## Signature

```ruby
def phone_number_validation(query:, current_carrier: nil, tags: nil)
```

## Arguments

Path parameters are positional. Names ending in `:` are keyword arguments, sent as query parameters or, for a request body, as JSON body fields. A keyword left out or `nil` is not sent.

| Name | Type | Required | Description |
| ---- | ---- | -------- | ----------- |
| `query:` | `String` | yes | Specifies the phone number to validate. Phone number must include a country code in an acceptable format. For instance, US phone numbers should be prefixed with `+1`, `1` or `001`. |
| `current_carrier:` | `Boolean, String` | no | When set to `true`, the API retrieves and populates the current network of the phone number. |
| `tags:` | `String, Array<String>` | no | A comma separated list of tags to query over. |

## Response

`AddressZen::Responses::PhoneNumberResponse`. Read fields with readers named as the API names them, such as `response.result`, or with `response["result"]`. `to_h` returns the decoded body.

## Result fields

`result` holds these fields, named as the API sends them.

| Name | Description |
| ---- | ----------- |
| `valid` | One of `true`, `false`. |
| `national_format` | Phone number formatted to local standard. |
| `international_format` | Phone number formatted to international standard. |
| `iso_country` | Country code in 3 letter ISO format. |
| `iso_country_2` | Country code in 2 letter ISO format. |
| `country` | Full country name. |
| `current_carrier` | Representation of current phone carrier information like network code, name, country, network type. |
| `original_carrier` | Representation of original phone carrier information like network code, name, country, network type. |

## Errors

An HTTP error raises `AddressZen::ApiError` with the HTTP `status`, the API error `code` and the decoded `body`. A transport failure raises `AddressZen::TransportError`. See [error handling](https://docs.addresszen.com/docs/sdks/ruby/errors).

## Example

```ruby title="phone-number-validation.rb"
require "addresszen"

client = AddressZen::Client.new(api_key: "ak_test")

response = client.phone_number_validation(query: "+1 202 555 0123")

result = response.result

if result.is_a?(AddressZen::Types::PhoneNumber)
  puts "#{result.international_format} (#{result.country})"
else
  puts "Invalid phone number"
end
```
