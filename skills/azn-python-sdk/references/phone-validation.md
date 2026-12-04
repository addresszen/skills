# Phone validation

`phone_number_validation` checks a phone number from any country and returns it in national and international format, with its country and the network it was assigned to.

```python title="phone_validation.py"
from addresszen import AddressZen

with AddressZen("ak_test") as client:
    phone = client.phone_number_validation(query="+12025550100")
    if phone.valid:
        print(phone.international_format, phone.iso_country)
        if carrier := phone.original_carrier:
            print(carrier.name, carrier.network_type)
```

The number must include its country code: `+1` for the US and Canada, `+44` for the UK, `+81` for Japan. Your key needs phone validation enabled.

## Result

A valid number returns `valid=True` with:

| Field | Contents |
| --- | --- |
| `national_format` | The number as dialed inside its country |
| `international_format` | The number with its country code |
| `iso_country`, `iso_country_2` | Three- and two-letter country codes, such as `USA` and `US` |
| `country` | Country name |
| `original_carrier` | The network the number was first assigned to, with `network_type` such as `mobile`, `landline` or `virtual` |

`network_type` is one of `mobile`, `landline`, `landline_premium`, `landline_tollfree`, `mobile_or_landline`, `virtual`, `pager`, `shared_cost`, `uan`, `voicemail` or `unknown`, or `None` when the network is not known. `mobile_or_landline` means the number range does not tell mobile and landline apart. US numbers can return it.

An invalid number returns `valid=False` with every other field `None`. It does not raise an error.

## Current network

Pass `current_carrier="true"` to fill `current_carrier` too. Numbers can move between networks, so `original_carrier` alone can be out of date. Without the flag, `current_carrier` is still a `Carrier`, with every field `None`. The extra check can be slow on some networks, so allow for it in your `timeout`.

## Cost

One lookup per request, including a number that is invalid or fails to parse.

Use `+12025550100` to test your integration. It always returns the same result, a valid US mobile number on `Test Network`, costs no lookup and needs no phone validation licence.

See [`phone_number_validation`](https://docs.addresszen.com/docs/sdks/python/endpoints/phone-number-validation) for the parameters.
