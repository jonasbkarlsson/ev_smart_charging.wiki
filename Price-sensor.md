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

`prices_today` shall be an `array` of `time/price dictionary` or `None` if there is no valid prices today.

`prices_tomorrow` shall be an `array` of `time/price dictionary` or `None` if there is no valid prices tomorrow.

The `time` element in the `time/price dictionary` shall be a `datetime` object or a `str` object, and shall represent the local time and include time zone information.

The `price` element in the `time/price dictionary` shall be a `float` object.

The current version of this integration only supports one price value per hour. Future versions will support one price value per 15 minutes.

