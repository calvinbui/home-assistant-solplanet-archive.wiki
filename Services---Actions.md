# Services / Actions

The integration exposes a number of services (Developer Tools → Actions).

## Battery schedule

- `solplanet.set_schedule_slots`: Add one schedule slot for a battery on a given day.
- `solplanet.clear_schedule`: Clear a day’s schedule (or all days).

## Meter power limit control (V2)

These services configure the inverter’s meter-based export control.

- `solplanet.set_meter_limit_power`
  - Enables **Limit power** mode.
  - Supports absolute (W) and percent (%) targets.

- `solplanet.set_meter_limit_current`
  - Enables **Limit current** mode.
  - `Setpoint offset (A)` is required.
  - `Communications loss current limit (A)` must be `<= Maximum export current limit (A)`.

- `solplanet.set_meter_zero_power`
  - Enables **Zero power** mode.

- `solplanet.disable_meter_power_limit`
  - Disables power limit control.

## Modbus (advanced)
- `solplanet.modbus_write_single_holding_register`
  - Writes a single Modbus holding register using the dongle’s Modbus RTU-over-HTTP bridge.
  - Intended for advanced users.
