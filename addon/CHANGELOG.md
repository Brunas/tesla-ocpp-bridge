# Changelog

## 0.1.5

- Updated the OCPP library to 2.2.0.
- Added a separate Home Assistant package for solar and low-price charging,
  with English and Lithuanian dashboard views in `ha/solar_charging/`.
- Ruff now handles Python formatting and linting.

## 0.1.4

- The app has its own icon and logo in Home Assistant.
- The documentation explains that chargers other than the Wall Connector Gen 3
  may work too, if they are on the local network and answer the same local API
  (`/api/1/vitals`, `/api/1/lifetime`). Only the Gen 3 has been tested.
- The code was reformatted with a 120-column line length.

## 0.1.3

- When the backend first answers "Pending" and then asks for a new
  BootNotification, the app no longer sends a duplicate one and no longer
  waits for the retry interval before starting to report.
- The Wall Connector gets 10 seconds to answer instead of 5.
- A single failed Wall Connector poll, common over weak Wi-Fi, no longer
  fills the log with warnings: it is logged at debug level. If the next poll
  fails too, a warning is logged, and the recovery message says how long the
  outage lasted.

## 0.1.2

- The ID tag option is now labelled "CircleLink station name" on the
  Configuration tab, in English and Lithuanian. It must exactly match the
  station name you gave the charger in the CircleLink app. The default is
  still `TESLA`.

## 0.1.1

- The app now has its own AppArmor profile. It may only read its own code,
  read and write `/data`, and make network connections. This raises its
  security rating in Home Assistant from 7 to 8.

## 0.1.0

- First version. Reports Wall Connector charging sessions, energy and status
  to an OCPP 1.6J backend such as CircleLink.
