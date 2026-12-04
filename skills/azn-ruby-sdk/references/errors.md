# Error handling

An HTTP error raises `AddressZen::ApiError`. A failed connection raises `AddressZen::TransportError`. Every error the SDK raises inherits from `AddressZen::Error`.

## ApiError

`ApiError` carries the HTTP status, the API error code and the decoded body.

| Reader | Contents |
| --- | --- |
| `status` | HTTP status, such as `401` |
| `code` | API error code, such as `4010`. `nil` when the body carries none |
| `message` | API error message, or `HTTP <status>` when the body carries none |
| `body` | Decoded JSON body as a hash, or the raw text when it is not JSON |

```ruby title="errors.rb"
require "addresszen"

client = AddressZen::Client.new(api_key: "ak_test")

begin
  result = client.address_verify(query: "1010 Cauthen Ln, Alamogordo, NM 88310").result
rescue AddressZen::ApiError => e
  if e.status == 401
    puts "Check the key, and that address verification is enabled on it"
  else
    puts "#{e.status} #{e.code} #{e.message}"
  end
end
```

The message and body can echo the address you sent, so treat them as personal data when you log them. The [error codes guide](https://docs.addresszen.com/docs/guides/error-codes) lists each code and how to fix it.

## Other errors

| Error | When |
| --- | --- |
| `TransportError` | No response arrived: DNS, connection, TLS or timeout failure. The original exception is `cause` |
| `UnserializableResponseError` | A success response whose body is not a JSON object. `response` holds it |
| `MissingManagementKeyError` | A key, licensee or configuration operation on a client with no Management Key. Raised before any request is sent |

A keyword the method does not take raises Ruby's own `ArgumentError`, before any request.

## Catch every SDK error

Rescue `AddressZen::Error`. Every SDK error inherits from it, so one `rescue` covers API errors, transport failures and configuration mistakes.

```ruby title="catch_all.rb"
begin
  client.find_address(query: "1010 Cauthen Ln")
rescue AddressZen::Error => e
  warn e.message
end
```

## Retries

The SDK adds no retries of its own, but Net::HTTP, which sends its requests, re-sends an idempotent request (`GET`, `PUT` or `DELETE`) once after a connection or read failure, including a read timeout. Billable lookups such as `retrieve_address` and `email_validation` are `GET` requests, so one that timed out after the server processed it can be sent, and charged, twice. `POST` requests such as `address_verify` are never re-sent.

Any further retry is yours. Retry an `ApiError` with status `429` or `5xx`, and a `TransportError`, with a bounded number of attempts.

To turn the Net::HTTP retry off, pass a [transport](https://docs.addresszen.com/docs/sdks/ruby/setup#custom-transport) that sets `max_retries: 0`:

```ruby title="no_retry.rb"
require "addresszen"

transport = lambda do |request|
  uri = URI(request.url)
  response = Net::HTTP.start(uri.host, uri.port, use_ssl: uri.scheme == "https",
                                                 max_retries: 0) do |http|
    http.send_request(request.http_method, uri.request_uri, request.body, request.headers)
  end
  AddressZen::Response.new(status: response.code.to_i, headers: response.each_header.to_h,
                           body: response.body.to_s)
end

client = AddressZen::Client.new(api_key: "ak_test", transport: transport)
```

This transport raises Net::HTTP's own errors, such as `Net::ReadTimeout`, rather than `TransportError`, and uses Net::HTTP's default timeouts rather than `timeout:`.

## Timeouts and connection failures

Both raise `TransportError`. Check its `cause`: a timeout is a `Net::OpenTimeout` or `Net::ReadTimeout`, and a refused connection an `Errno::ECONNREFUSED`.
