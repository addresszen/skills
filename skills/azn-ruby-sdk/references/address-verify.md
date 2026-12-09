# Address verification

`address_verify` checks a US address against the USPS Coding Accuracy Support System (CASS). It returns the address corrected and standardized, with its ZIP+4 code and USPS delivery data.

```ruby title="verify.rb"
require "addresszen"

client = AddressZen::Client.new(api_key: "ak_test")
result = client.address_verify(query: "1010 Cauthen Ln, Alamogordo, NM 88310").result

if !result.is_a?(AddressZen::Types::UsaVerifyMatch)
  puts "No match: #{result.match_information}"
elsif result.match.is_a?(AddressZen::Types::UsaCassVerifiedAddress)
  puts "#{result.zip_code} dpv=#{result.match.dpv} rdi=#{result.match.rdi}"
else
  puts "#{result.zip_code} #{result.match.dataset}"
end
```

Every argument is a keyword: `query:` and the address parts go in the request body, and `context:`, `tags:` and `remove_firm:` in the query string. Your key needs address verification enabled, or the call raises `AddressZen::ApiError` with status `401`.

## Read a match

A match is a `UsaVerifyMatch`. The standardized address is at the top level, in `address_line_one`, `address_line_two`, `city`, `state` and `zip_code`. The full USPS record behind it is in `match`, a `UsaCassVerifiedAddress`. The example above returns ZIP+4 `88310-5631`. The [API reference](https://docs.addresszen.com/docs/api/address-verify) lists every field, including county, congressional district, time zone and coordinates.

## Check deliverability

Check `match.dpv`, the USPS Delivery Point Validation result. `Y` means USPS confirms the address as a delivery point. `D` means the apartment or suite number is missing, `S` means it is extra or incorrect and `N` means USPS does not confirm the address.

`confidence` measures something else, how well your input matched an address. Neither implies the other, so check both. See [Use at checkout](#use-at-checkout) for what to do with each value.

## Handle no match

An address that cannot be verified still returns successfully, as a `UsaVerifyNoMatch` with `match` set to `nil`, a `count` of `0`, empty address fields and the reason in `match_information`, such as `Address not found` or `House number not valid for this street`. The wording may change, so do not parse it. CASS corrects what it can first: an address with the wrong city or state for its ZIP code still verifies, with the corrected values.

## Fit and confidence

Both run from 0 to 1, and a `confidence` of 1 is a full match. `fit` compares only the parts you sent with the matched address. `confidence` scores the match as a whole. For most queries the two are equal: `1010 Cauthen Ln` with a ZIP code scores 1 on both, and `1600 Pennsylvania Avenue` in Washington, DC scores 0.8 on both. Base decisions on `confidence`.

## Use at checkout

Verification returns one candidate. CASS fills in a missing directional or street segment where it can, so a free-text address can verify as a different real address. `1600 Pennsylvania Avenue` in Washington, DC returns `1600 Pennsylvania Ave SE`, ZIP+4 `20003-3228`, with a `dpv` of `D` and a `confidence` of `0.8`. Add the `NW` directional and it returns `1600 Pennsylvania Ave NW`, `20500-0005`, with a `dpv` of `Y` and a `confidence` of `1`. A rule that reads `dpv` alone would ask this customer for an apartment number at the wrong building.

For a US match, apply the first row that fits:

| Check | Action |
| --- | --- |
| `match.dpv` is `N` or empty | Reject: USPS does not confirm a delivery point |
| `confidence` below 1, or `address_line_one` differs from the line the customer typed | Show the corrected address and ask the customer to confirm it |
| `match.dpv` is `S` | Ask the customer to correct the apartment or suite number |
| `match.dpv` is `D` | Ask for the apartment or suite number |
| `match.dpv_no_stat` is `Y` | Accept with a warning: USPS lists the address as vacant, receiving mail through a drop or not yet receiving mail |
| `match.dpv` is `Y` | Accept |

A correction does not always lower `confidence`: `1010 Cawthen Ln, Alamogordo NM 88310` verifies as `1010 Cauthen Ln` with a `confidence` of 1, so compare the street line too. A plain comparison also flags standardized abbreviations, such as Avenue to Ave, which costs the customer one confirmation.

When a building has several units and the input names none, CASS returns the building's default ZIP+4 rather than the unit's own. `match_information` then reads `Address verified (default ZIP+4, missing unit details)` and `match.dpv_footnotes` includes `N1`: the street address is valid but the unit is missing. The [API reference](https://docs.addresszen.com/docs/api/address-verify) lists every footnote code.

`match_information` is set on a match as well as on a no match. It is written for people, so it is safe to show the customer. Do not parse it: the wording may change.

```ruby title="checkout.rb"
require "addresszen"

# typed is the first address line the customer entered.
def checkout_action(result, typed)
  match = result.match
  return "reject" unless match.is_a?(AddressZen::Types::UsaCassVerifiedAddress) # no US match
  return "reject" if ["N", ""].include?(match.dpv)
  changed = result.address_line_one.downcase != typed.strip.downcase
  return "confirm" if result.confidence < 1 || changed
  return "fix-unit" if match.dpv == "S"
  return "ask-unit" if match.dpv == "D"
  return "warn" if match.dpv_no_stat == "Y"
  "accept"
end

client = AddressZen::Client.new(api_key: "ak_test")
typed = "1600 Pennsylvania Avenue"
result = client.address_verify(query: typed, city: "Washington", state: "DC").result
puts "#{checkout_action(result, typed)} #{result.match_information}"
```

This prints `confirm` and the `match_information` for the Pennsylvania Avenue input above.

## Send the address in parts

Put the street line in `query:` and add `zip_code:`, or `city:` and `state:`.

```ruby title="verify_parts.rb"
result = client.address_verify(query: "1010 Cauthen Ln", zip_code: "88310").result
```

`zip_code:` accepts `88310-5631`, `883105631` or `88310`. `state:` takes the two-letter abbreviation.

## Verify outside the United States

Pass `context:` with the country's ISO 3166-1 alpha-3 code. Outside the United States `match` is an `Address`, the same class `retrieve_address` returns, with a `dataset` and a `native` record from that country's source. The result is a `UsaVerifyMatch` or `UsaVerifyNoMatch` in every country, despite the name, and `match` holds the address from that country's dataset.

```ruby title="verify_elsewhere.rb"
result = client.address_verify(query: "10 Downing Street, London, SW1A 2AA", context: "GBR").result

if result.is_a?(AddressZen::Types::UsaVerifyMatch) && result.match.is_a?(AddressZen::Types::Address)
  puts result.address_line_one # "Prime Minister & First Lord Of The Treasury", the organization
  puts result.address_line_two # "10 Downing Street"
  puts "#{result.city} #{result.zip_code}" # "London SW1A 2AA"
  puts result.match.dataset # "paf"
end
```

See [responses](https://docs.addresszen.com/docs/sdks/ruby/responses) for every class a result can take.

## Cost

Every verification the CASS engine answers costs one lookup, matched or not. A query that cannot be parsed into an address costs nothing. A verification still running after 9.5 seconds raises `AddressZen::ApiError` with status `429`.

See [`address_verify`](https://docs.addresszen.com/docs/sdks/ruby/endpoints/address-verify) for the keywords.
