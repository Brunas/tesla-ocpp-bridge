# Tesla solar and cheap-price charging for Home Assistant

A Home Assistant package that charges a Tesla in two ways:

- **Solar:** by day, from surplus solar power. The current follows the
  surplus, and the home battery fills first.
- **Cheap price:** whenever the published Nord Pool price is at or below
  your maximum, at any time of day. Cheaper prices later do not delay charging.

It controls the **car**, through a Tesla car integration. A Tesla Wall
Connector Gen 3 has no controls: its local API is read-only, so the Wall
Connector is only used to read whether the car is plugged in and how much
power it draws.

| File | Goes to |
|---|---|
| `solar_charging.yaml` | `/config/packages/solar_charging.yaml` |
| `solar_charging.jinja` | `/config/custom_templates/solar_charging.jinja` |
| `dashboard_en.yaml` | English view, pasted using *Edit in YAML* |
| `dashboard_lt.yaml` | Lithuanian view, pasted using *Edit in YAML* |
| `number_control.yaml` | merged into the dashboard's raw configuration |

## What you need

- **Tesla car integration**: Tesla Fleet, Teslemetry or Tessie. The car's
  device must have a **Charge** switch, a **Charge current** number, a
  **Battery level** sensor and a **Charge limit** number.
- **Tesla Wall Connector** integration (phase currents and voltages,
  "vehicle connected").
- **foxess_modbus** (HACS) for the FoxESS inverter and home battery. The
  FoxESS cloud integration updates too slowly to follow clouds.
- **Nord Pool**, the integration built into Home Assistant. The HACS
  `nordpool` custom integration works differently and is not supported
  without changes.
- **Your price macro**: `/config/custom_templates/electricity.jinja` with
  `calculate_electricity_price(raw_price, dt)`, which turns Nord Pool €/MWh
  into a final €/kWh with VAT and the day/night grid fee.
- **ApexCharts Card** (HACS → Frontend), for the dashboard charts.
- **Button Card**, **Mushroom** and **Card Mod**, for numeric controls with
  direct entry, −/+ buttons and the compact measured-current display.

## Install

1. **Turn on packages**, if you haven't already. In `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. **Copy the files**: `solar_charging.yaml` to `/config/packages/` and
   `solar_charging.jinja` to `/config/custom_templates/` (next to
   `electricity.jinja`). The File editor or Studio Code Server app is the
   easiest way.

3. **Fill in your entity IDs.** Every line marked `EDIT` in
   `solar_charging.yaml` holds a guessed or placeholder ID. Find yours in
   **Developer tools → States**. Some IDs appear twice (in `availability`
   and in `state`, or in `variables` and a trigger), so change both copies.

   | What | Placeholder in the file | Where it comes from |
   |---|---|---|
   | Nord Pool config entry (3×) | `01JXXXXXXXXXXXXXXXXXXXXXXX` | See below |
   | Solar power | `sensor.pv_power` | foxess_modbus |
   | Grid export / import | `sensor.feed_in`, `sensor.grid_consumption` | foxess_modbus |
   | Home battery charge / discharge | `sensor.battery_charge`, `sensor.battery_discharge` | foxess_modbus |
   | Home battery level | `sensor.battery_soc` | foxess_modbus |
   | Car charging power | `sensor.tesla_wall_connector_total_power` | Wall Connector |
   | Car plugged in (2×) | `binary_sensor.tesla_wall_connector_vehicle_connected` | Wall Connector |
   | Car charging right now (2×) | `binary_sensor.tesla_wall_connector_contactor_closed` | Wall Connector |
   | Car battery level | `sensor.my_tesla_battery_level` | Tesla car |
   | Car charge limit | `number.my_tesla_charge_limit` | Tesla car |
   | Car Charge switch | `switch.my_tesla_charge` | Tesla car |
   | Car Charge current | `number.my_tesla_charge_current` | Tesla car |

   The foxess_modbus names may have a prefix or suffix, such as
   `sensor.myinverter_feed_in`, if you named the inverter. With more than one
   battery slot there may be no combined SoC sensor; use `..._battery_soc_1`.
   Power sensors can be in W or kW: both work.

   The car integration must be able to send **signed commands** (Tesla's
   "virtual key"). Tesla Fleet, Teslemetry and Tessie can. Tesla Custom
   Integration (HACS) can still read data, but Tesla rejects its commands
   with "unknown error" in Home Assistant, so it can't be used here.

   Entity IDs are created in Home Assistant's language. In English they are
   `sensor.<car>_battery_level`, `number.<car>_charge_limit`,
   `switch.<car>_charge` and `number.<car>_charge_current`. In Lithuanian,
   for example: `sensor.<car>_baterijos_lygis`, `number.<car>_ikrovimo_riba`,
   `switch.<car>_ikrauti` and `number.<car>_ikrovimo_srove`.

   The car's own data can lag by its polling interval (10 minutes by default
   in Tesla Fleet). That's why the Wall Connector's contactor sensor is also
   used to tell whether the car is charging.

   **Nord Pool config entry ID:** go to Developer tools → Actions, choose
   *Nord Pool: Get prices for date*, pick your Nord Pool entry, then switch
   to YAML mode. The long ID after `config_entry:` is the one you need.
   The price area is `LT`. If yours is different, change `areas: LT` (3×)
   and `'LT'` (3× in the price plan sensor).

4. **Check and restart.** Developer tools → YAML → *Check configuration*,
   then restart Home Assistant.

5. **Set the settings** (next section). New settings start at their
   lowest value, so set them before turning anything on.

6. **Turn off the car's own scheduled charging** in the Tesla app.
   Otherwise the car's schedule and this package will fight.

7. **Add the dashboard view.** In your dashboard's *Raw configuration
   editor*, merge `number_control.yaml` at the top level. If
   `button_card_templates` already exists, add both templates beneath it.
   Then add a view. In the view editor, open the three-dot menu, select
   *Edit in YAML*, and paste `dashboard_en.yaml` for English or
   `dashboard_lt.yaml` for Lithuanian. Both versions use the same templates
   and entity placeholders.

   Replace every occurrence of these placeholders, including inside templates.

   | What | Placeholder |
   |---|---|
   | Car charge limit | `number.my_tesla_charge_limit` |
   | Car battery level | `sensor.my_tesla_battery_level` |
   | Home battery level | `sensor.battery_soc` |
   | Car plugged in | `binary_sensor.tesla_wall_connector_vehicle_connected` |
   | Car Charge switch | `switch.my_tesla_charge` |
   | Car online status | `binary_sensor.my_tesla_online` |
   | Car Wake button | `button.my_tesla_wake` |
   | Wall Connector measured vehicle current | `sensor.tesla_wall_connector_vehicle_current` |

   The awake/asleep card uses your car integration's online status and Wake
   button. Remove that card if your integration lacks these entities.

   Tap a numeric value to type it, then press Enter/Done or tap elsewhere
   to save. Escape cancels an edit. The −/+ buttons still work; the control
   enforces each entity's minimum, maximum and step size.

## Settings

All of them are on the dashboard, or under Settings → Devices & services →
Helpers.

| Setting | Suggested | What it does |
|---|---|---|
| **Solar charging** | on | Charge from solar surplus by day. |
| **Cheap price charging** | on | Charge whenever the current price is at or below the maximum. |
| **Battery first until SoC** | 90 % | The home battery fills to this level before the car gets any surplus. Once the car is charging it keeps going until the battery is 5 % lower. 0 = car and home battery share the surplus from the start. |
| **Reserve** | 200 W | Surplus kept back for the house, so small load spikes don't pull from the grid. |
| **Charging max current** | 16 A | The single current control: a ceiling for solar and manual charging, and the current used in cheap slots. Changes apply immediately. Use your Wall Connector's configured limit; this control stops at 16 A. |
| **Car battery size** | e.g. 75 kWh | Usable capacity, used to work out how long charging takes. |
| **Charging max price** | 0 or e.g. 0.15 €/kWh | Slots above this price are never used. 0 = no limit. With a limit, the car may get less than it needs when prices are high. |

The car's own **charge limit** decides how full it gets. Set it on the
dashboard or in the Tesla app. Both automatic modes respect it. The old
ready-by helper is retained for existing installations, but is no longer
used or shown on the dashboard.

## How it behaves

- **Solar:** the car needs about **4.1 kW** of surplus to charge at all
  (6 A × 3 phases × 230 V). Surplus = grid export + power going into the
  home battery + power the car already draws − reserve. The surplus must
  last 5 minutes to start, and be gone for 10 minutes (or the sun set) to
  stop. While charging, the current follows the 3-minute average every
  2 minutes.
- **Cheap price:** charge at max current whenever the current published
  price is at or below the configured maximum. For example, 0.144 €/kWh
  starts charging with a 0.20 €/kWh maximum, even if later slots are cheaper.
  When the price rises above the maximum, this mode stops requesting
  charging. A maximum of 0 means any published price is allowed. There is
  no deadline, price ranking or use of estimated prices.
- **Charging needed:** an estimate of the hours to reach the car's charge
  limit, using battery capacity, max current and 90 % efficiency. Unknown
  car SoC or charge limit falls back to 4 hours. The estimate does not delay
  cheap-price charging or limit its eligible slots.
- **Price data:** prices refresh hourly, and tomorrow's appear around
  14:00. Only published prices permit charging; missing prices do not.
- **Both on:** cheap price charging wins and charges at max current.
- **Plugging in:** a Tesla starts charging by itself when plugged in. While
  either mode is on, the package stops that within about 2 minutes unless a
  mode wants to charge.

### Charging manually

Turn **both** toggles off. Start and stop charging manually. The package
resets the car to the configured max current when handing over, and keeps
that ceiling in effect. Changing max current also updates the car while
both modes are off. A lower current set in the car or Tesla app is allowed
until you change the dashboard maximum. Turn the modes back on when done.

## Dashboard

- Toggles for both modes.
- Car battery level, charging status and upcoming cheap slots, alongside
  the charge limit with direct value entry and − / + buttons.
- Manual charging switch and a card that shows whether the car is awake
  and lets you wake it.
- One max-current control, with the Wall Connector's measured current on
  the second line of the same card. That reading is read-only and can be
  lower than the maximum.
- The 12-hour solar chart shows solar power, charging power and
  surplus in kW. Home-battery SoC appears as a purple line on a 0–100 %
  axis, and its current percentage appears above the graph.
- **Price and charging windows** chart: every known price, from today 00:00
  to the last published slot, with bars on all remaining slots at or below
  the maximum while the car needs charging.
  Both versions use chart spans of 25 h for today's prices and 49 h when
  tomorrow's prices are available. These spans are configured for Lithuania.
  In CET, use 24 h and 48 h.
  The current-time label includes the current price and refreshes every
  30 seconds.
- Controls for battery priority, reserve, car battery size and maximum price.

## Troubleshooting

- **Entities are `unavailable`:** check the package and dashboard
  placeholders for an incorrect or missed ID. Check the entity in
  Developer tools → States.
- **Price plan shows 0 slots:** wrong Nord Pool config entry ID or area, or
  `electricity.jinja` is missing from `/config/custom_templates/`. The
  Home Assistant log shows the template error.
- **Cheap price charging never starts:** in Developer tools → States,
  check `sensor.solar_charging_hours_needed` (0 means the car is at its
  limit) and the max price. The price chart shows which slots allow charging.
- **The car keeps charging when it shouldn't:** both toggles may be off, or
  the car's own schedule is still on.
- **"Unknown error" when changing anything on the car:** the integration
  can't send signed commands (see step 3). Use Tesla Fleet, Teslemetry or
  Tessie, and add its virtual key to the car.
- **Commands to the car:** each start, stop or current change is a command
  through Tesla's servers, and Tesla charges for commands above a free
  allowance. In steady weather the current rarely changes. To change it less
  often, change `minutes: "/2"` in the automation.

