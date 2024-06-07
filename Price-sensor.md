Definition of Price sensor

In addition to supporting the price integration [Nordpool](https://github.com/custom-components/nordpool), [Energi Data Service](https://github.com/MTrab/energidataservice) and [Entso-e](https://github.com/JaccoR/hass-entso-e), the integration can also read price information from a template sensor or any integration providing a sensor corresponding to the following format.

```
template:
  - sensor:
      - name: "my_price_sensor"
        state: 123.45
        attributes:
          prices_today: >
            [
              {
                "time": "2023-12-30 00:00:00+01:00",
                "price": 120.00
              },
              {
                "time": "2023-12-30 01:00:00+01:00",
                "price": 121.00
              },
              ...
              {
                "time": "2023-12-30 23:00:00+01:00",
                "price": 143.00
              }
            ]
          prices_tomorrow: >
            [
              {
                "time": "2023-12-31 00:00:00+01:00",
                "price": 120.00
              },
              {
                "time": "2023-12-31 01:00:00+01:00",
                "price": 121.00
              },
              ...
              {
                "time": "2023-12-31 23:00:00+01:00",
                "price": 143.00
              }
            ]
```

`state` shall be a `float `object.

`prices_today` shall be an `array` of `time/price dictionary` or `None` if there is no valid prices today. An array with 12 or fewer elements is considered to be invalid. The elements in the array shall be sorted by time, with the earliest element first.

`prices_tomorrow` shall be an `array` of `time/price dictionary` or `None` if there is no valid prices tomorrow. An array with 12 or fewer elements is considered to be invalid. The elements in the array shall be sorted by time, with the earliest element first.

The last element in the `prices_today` array shall have a time that is earlier than the time of the first element in the `prices_tomorrow` array.

The `time` element in the `time/price dictionary` shall be a `datetime` object or a `str` object, and shall represent the local time and include time zone information.

The `price` element in the `time/price dictionary` shall be a `float` object.

The current version of this integration only supports one price value per hour. Future versions will also support one price value per 15 minutes.

OPEN ISSUE: To what degree is it needed to require the elements of `prices_today` and `prices_tomorrow` to only include elements corresponding to today or tomorrow in local time? It should be ok if `prices_today` contains some prices from yesterday or for tomorrow, and it should be ok if `prices_tomorrow` contains some prices from today or for the day after tomorrow.