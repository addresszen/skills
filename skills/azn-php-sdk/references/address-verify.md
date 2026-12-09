# Address verification

`addressVerify()` checks a US address against the USPS Coding Accuracy Support System (CASS). It returns the address corrected and standardized, with its ZIP+4 code and USPS delivery data.

```php title="verify.php"
use AddressZen\AddressZen;
use AddressZen\Types\UsaCassVerifiedAddress;
use AddressZen\Types\UsaVerifyMatch;

$client = AddressZen::client('ak_test');
$result = $client->addressVerify(['query' => '1010 Cauthen Ln, Alamogordo, NM 88310'])->result;

if (! $result instanceof UsaVerifyMatch) {
    echo 'No match: ', $result->matchInformation, PHP_EOL;
} elseif ($result->match instanceof UsaCassVerifiedAddress) {
    echo $result->zipCode, ' dpv=', $result->match->dpv, ' rdi=', $result->match->rdi, PHP_EOL;
} else {
    echo $result->zipCode, ' ', $result->match->dataset, PHP_EOL;
}
```

The address goes in the first argument, the request body. Query parameters, such as `context` and `tags`, go in an optional second array. Your key needs address verification enabled, or the call throws `ApiException` with status `401`.

## Read a match

A match is a `UsaVerifyMatch`. The standardized address is at the top level, in `addressLineOne`, `addressLineTwo`, `city`, `state` and `zipCode`. The full USPS record behind it is in `match`, a `UsaCassVerifiedAddress`. The ZIP+4 is in the top-level `zipCode`, such as `88310-5631` for the example above. Read it there, not from `match->zipPlus4Code`, which can be `null` on a match. The [API reference](https://docs.addresszen.com/docs/api/address-verify) lists every field, including county, congressional district, time zone and coordinates.

## Check deliverability

Check `match->dpv`, the USPS Delivery Point Validation result. `Y` means USPS confirms the address as a delivery point. `D` means the apartment or suite number is missing, `S` means it is extra or incorrect and `N` means USPS does not confirm the address.

`confidence` measures something else, how well your input matched an address. Neither implies the other, so check both. See [Use at checkout](#use-at-checkout) for what to do with each value.

## Handle no match

An address that cannot be verified still returns successfully, as a `UsaVerifyNoMatch` with `match` set to `null`, a `count` of `0`, empty address fields and the reason in `matchInformation`, such as `Address not found` or `House number not valid for this street`. The wording may change, so do not parse it. CASS corrects what it can first: an address with the wrong city or state for its ZIP code still verifies, with the corrected values.

## Fit and confidence

Both run from 0 to 1, and a `confidence` of 1 is a full match. `fit` compares only the parts you sent with the matched address. `confidence` scores the match as a whole. For most queries the two are equal: `1010 Cauthen Ln` with a ZIP code scores 1 on both, and `1600 Pennsylvania Avenue` in Washington, DC scores 0.8 on both. Base decisions on `confidence`.

## Use at checkout

Verification returns one candidate. CASS fills in a missing directional or street segment where it can, so a free-text address can verify as a different real address. `1600 Pennsylvania Avenue` in Washington, DC returns `1600 Pennsylvania Ave SE`, ZIP+4 `20003-3228`, with a `dpv` of `D` and a `confidence` of `0.8`. Add the `NW` directional and it returns `1600 Pennsylvania Ave NW`, `20500-0005`, with a `dpv` of `Y` and a `confidence` of `1`. A rule that reads `dpv` alone would ask this customer for an apartment number at the wrong building.

For a US match, apply the first row that fits:

| Check | Action |
| --- | --- |
| `match->dpv` is `N` or empty | Reject: USPS does not confirm a delivery point |
| `confidence` below 1, or `addressLineOne` differs from the line the customer typed | Show the corrected address and ask the customer to confirm it |
| `match->dpv` is `S` | Ask the customer to correct the apartment or suite number |
| `match->dpv` is `D` | Ask for the apartment or suite number |
| `match->dpvNoStat` is `Y` | Accept with a warning: USPS lists the address as vacant, receiving mail through a drop or not yet receiving mail |
| `match->dpv` is `Y` | Accept |

A correction does not always lower `confidence`: `1010 Cawthen Ln, Alamogordo NM 88310` verifies as `1010 Cauthen Ln` with a `confidence` of 1, so compare the street line too. A plain comparison also flags standardized abbreviations, such as Avenue to Ave, which costs the customer one confirmation.

When a building has several units and the input names none, CASS returns the building's default ZIP+4 rather than the unit's own. `matchInformation` then reads `Address verified (default ZIP+4, missing unit details)` and `match->dpvFootnotes` includes `N1`: the street address is valid but the unit is missing. The [API reference](https://docs.addresszen.com/docs/api/address-verify) lists every footnote code.

`matchInformation` is set on a match as well as on a no match. It is written for people, so it is safe to show the customer. Do not parse it: the wording may change.

```php title="checkout.php"
use AddressZen\AddressZen;
use AddressZen\Types\UsaCassVerifiedAddress;
use AddressZen\Types\UsaVerifyMatch;
use AddressZen\Types\UsaVerifyNoMatch;

// $typed is the first address line the customer entered.
function checkoutAction(UsaVerifyMatch|UsaVerifyNoMatch $result, string $typed): string
{
    $match = $result->match;
    if (! $match instanceof UsaCassVerifiedAddress) {
        return 'reject'; // no US match
    }
    if ($match->dpv === 'N' || $match->dpv === '') {
        return 'reject';
    }
    $changed = strtolower($result->addressLineOne) !== strtolower(trim($typed));
    if ($result->confidence < 1 || $changed) {
        return 'confirm';
    }
    return match (true) {
        $match->dpv === 'S' => 'fix-unit',
        $match->dpv === 'D' => 'ask-unit',
        $match->dpvNoStat === 'Y' => 'warn',
        default => 'accept',
    };
}

$client = AddressZen::client('ak_test');
$typed = '1600 Pennsylvania Avenue';
$result = $client->addressVerify(['query' => $typed, 'city' => 'Washington', 'state' => 'DC'])->result;
echo checkoutAction($result, $typed), ' ', $result->matchInformation, PHP_EOL;
```

This prints `confirm` and the `matchInformation` for the Pennsylvania Avenue input above.

## Send the address in parts

Put the street line in `query` and add `zip_code`, or `city` and `state`.

```php title="verify-parts.php"
$result = $client->addressVerify(['query' => '1010 Cauthen Ln', 'zip_code' => '88310'])->result;
```

`zip_code` accepts `88310-5631`, `883105631` or `88310`. `state` takes the two-letter abbreviation.

## Verify outside the United States

Pass `context` with the country's ISO 3166-1 alpha-3 code in the second array. Outside the United States `match` is an `Address`, the same class `retrieveAddress()` returns, with a `dataset` and a `native` record from that country's source. The result is a `UsaVerifyMatch` or `UsaVerifyNoMatch` in every country, despite the name, and `match` holds the address from that country's dataset.

```php title="verify-elsewhere.php"
use AddressZen\Types\Address;
use AddressZen\Types\UsaVerifyMatch;

$result = $client->addressVerify(['query' => '10 Downing Street, London, SW1A 2AA'], ['context' => 'GBR'])->result;

if ($result instanceof UsaVerifyMatch && $result->match instanceof Address) {
    echo $result->match->line1, ' ', $result->match->dataset, PHP_EOL;
}
```

See [responses](https://docs.addresszen.com/docs/sdks/php/responses) for every class a result can take.

## Cost

Every verification the CASS engine answers costs one lookup, matched or not. A query that cannot be parsed into an address costs nothing. A verification still running after 9.5 seconds throws `ApiException` with status `429`.

See [`addressVerify()`](https://docs.addresszen.com/docs/sdks/php/endpoints/address-verify) for the parameters.
