# Adding Extra Temperature Sources

It's possible to add additional sensors as temperature sources. The `temperature_source` select component has a variable `sources` that takes a list of IDs defined in the ESPHome configuration. Note that all sensors must return values in **degrees Celsius** - conversion may be necessary for some sensors.

:::tip
If an MHK2 is connected [and configured](thermostat.md), it will automatically add itself as a valid temperature source.
:::

:::note
If an update from the sensor is not received after 7 min, the component will switch back to using the heat pump's 
internal temperature sensor. Ensure any sensors report at least every 7 minutes.

The heat pump itself will revert back to the internal sensor after approximately 10 minutes without an update, and this
component enforces that check. Some units revert much sooner (around a minute), which can cause unexpected timeouts even during an ESP32 reboot/update; see
[Dealing with Infrequent Sensor Updates](infrequent-sensors.md).
:::

```yml
sensor:
  - platform: homeassistant
    id: office_temperature
    name: "Office Temperature Sensor"
    entity_id: sensor.office_air_temperature
    filters:
      - lambda: return ((x - 32.0) * (5.0 / 9.0));  # Remember to convert F to C!

select:
  - platform: mitsubishi_itp
    temperature_source:
      name: "Temperature Source"
      sources:
        - office_temperature

climate:
  - platform: mitsubishi_itp
    name: "Climate"
    uart_heatpump: hp_uart
    # ...
```

The sensor name as defined in ESPHome will also display in the Home Assistant UI for the temperature selector.

## Keeping the temperature source after a restart

After an ESP restart (firmware update, restart, power blip) there is no remote temperature to send until the selected
source reports again. A connected MHK2 needs about a minute to reconnect, and a Home Assistant sensor only arrives once
the API reconnects. Units that revert quickly may fall back to their internal sensor in the meantime.

Set `restore_on_boot` to have MITP save the last temperature it sent to the heat pump, and re-send it as soon as the heat
pump reconnects after a restart (every 20 seconds) until the selected source reports again:

```yml
select:
  - platform: mitsubishi_itp
    temperature_source:
      name: "Temperature Source"
      sources:
        - office_temperature
      echo_interval: 20s
      restore_on_boot: true
      restore_timeout: 3min
```

| Option | Default | Description |
|---|---|---|
| `restore_on_boot` | `false` | Save the last remote temperature and re-send it after a restart until the selected source reports. Not used when "Internal" is selected. |
| `restore_timeout` | `3min` | The longest time the saved temperature is used if the selected source never reports (20 s to 60 min, and no longer than `timeout`). After that, the normal timeout applies and the unit returns to its internal sensor. |

:::note
The value is saved on every clean restart, and while running only when it changes by at least 0.5 °C (at most every
10 minutes), so flash wear is minimal. After a long power outage the saved value may be out of date. It's only used
until the selected source reports, and never longer than `restore_timeout`.
:::
