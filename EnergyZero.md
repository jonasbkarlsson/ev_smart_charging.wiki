To use the [EnergyZero](https://www.home-assistant.io/integrations/energyzero)  integration, the following template sensor can be used to create the price input. 

WARNING: This template sensor has not yet been tested. Please report success or issues [here](https://github.com/jonasbkarlsson/ev_smart_charging/issues/260).

```yaml
template:
  - sensor:
      - name: "EnergyZero template price sensor"
        unique_id: energy_zero_template_price_sensor
        unit_of_measurement: "€/kWh"
        state: "{{ states('sensor.energy_zero_prices') }}"
        availability: "{{ 'sensor.energy_zero_prices' | has_value }}"
        attributes:
            prices_today: >
                {%- set forecast_data = state_attr('sensor.energy_zero_prices', 'prices') %}
                {%- set time_key = 'timestamp' %}
                {%- set price_key = 'price' %}
                {%- set ns = namespace(data=[]) %}
                {%- for i in forecast_data | default([], true) if as_local(as_datetime(i[time_key])).date() == now().date() %}
                  {%- set ns.data = ns.data + [dict(time = as_local(as_datetime(i[time_key])).isoformat(), price = i[price_key])] %}
                {%- endfor %}
                {{ ns.data }}
            prices_tomorrow: >
                {%- set forecast_data = state_attr('sensor.energy_zero_prices', 'prices') %}
                {%- set time_key = 'timestamp' %}
                {%- set price_key = 'price' %}
                {%- set ns = namespace(data=[]) %}
                {%- for i in forecast_data | default([], true) if as_local(as_datetime(i[time_key])).date() == (now()+timedelta(days=1)).date() %}
                  {%- set ns.data = ns.data + [dict(time = as_local(as_datetime(i[time_key])).isoformat(), price = i[price_key])] %}
                {%- endfor %}
                {{ ns.data }}
```