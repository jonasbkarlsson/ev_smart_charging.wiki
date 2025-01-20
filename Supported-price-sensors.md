# Supported price sensors
## Native support
A large range of price integration are natively supported, including (HACS) [Nordpool](https://github.com/custom-components/nordpool) , [Energi Data Service](https://github.com/MTrab/energidataservice), [Entso-e](https://github.com/JaccoR/hass-entso-e) and [TGE](https://github.com/PiotrMachowski/Home-Assistant-custom-components-TGE) integrations.

Any integration having an entity with the following attribute(s) is supported.
* Either having separate attributes for today's and tomorrow's prices, named `prices_today` and `prices_tomorrow` or `raw_today` and `raw_tomorrow`.
* Or having a single attribue for both today's and tomorrow's prices, named `prices`, `data` or `forecast`.
* Prices shall be provided with either the key `price` or `value`.
* Starting time for each price shall be provided with either the key `time`, `start` or `hour`.
* Price information shall be given either with 15 minutes or with 60 minutes intervals.

## Using sensor template
