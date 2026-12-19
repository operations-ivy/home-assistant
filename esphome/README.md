# ESPHome devices

Three devices: the lamp proxy and two CYD panels (below). All build with
`esphome` here, ESPHome pinned in Docker, and share `secrets.yaml`.

## The lamp proxy

An M5Stack Atom Lite (ESP32-PICO-D4) running ESPHome as a Bluetooth proxy
(home-assistant#20). It sat in the bedroom beside `light.lamp2` (Philips
Hue BLE) until 2026-12-18 and is out of the bedroom now, powered by a USB
wall charger. Its button did toggle lamp2; that automation is gone (someone
may be asleep in the bedroom: nothing may switch lamp2 on).
Home Assistant reaches lamp2 through it over Wi-Fi instead of through
brick2000's onboard radio, which shares the Pi's chip and antenna with its
Wi-Fi. Since 2026-12-05 it is HA's only Bluetooth scanner, for every bulb
(`light.living_room_lamp3` too): brick2000's adapter leaked host D-Bus
connections and is disabled in HA (#30). A second proxy for the living
room is #23.

- `lamp-proxy.yaml`: the config. Bluetooth proxy (active, 3 connection
  slots), the IR LED on GPIO12 (no commands yet) and the button on GPIO39.
  The RGB LED (GPIO27) is deliberately left out of the firmware, so it
  never lights: the proxy may sit where someone is asleep.
- `esphome`: ESPHome pinned (2026.9.1) in Docker; usage in its header.
- `secrets.yaml` (gitignored, mode 600): Wi-Fi, and each device's API
  encryption key and OTA password, sealed in brick-k8s-secrets as
  `home-assistant/lamp-proxy-esphome-sealedsecret.yaml` (the name predates
  the panels; reseal the whole file with the cluster's public cert,
  `brick-k8s-config/secrets/sealed-secrets-public-cert.pem`);
  `secrets.example.yaml` lists the keys. Generate the API
  key with `openssl rand -base64 32`.

### Flashing

The first flash is over USB-C from the laptop: the Atom shows up as an
FT232 (`0403:6001`, `/dev/serial/by-id/usb-Hades2001_M5stack_*`) on
`/dev/ttyUSB0`. A charge-only cable powers it but shows no serial
port. ESPHome's 460800 baud upload fails on this board; it retries at
115200 by itself (about 75 s).

    esphome/esphome run lamp-proxy.yaml --device /dev/ttyUSB0

After that, over Wi-Fi (`lamp-proxy.local`):

    esphome/esphome run lamp-proxy.yaml --device lamp-proxy.local
    esphome/esphome logs lamp-proxy.yaml --device lamp-proxy.local

### In Home Assistant

Settings > Devices & services: HA discovers `lamp-proxy` (zeroconf; the pod
uses the host network). Configure it with the value of `api_key` from
`secrets.yaml`, without the `api_key:` prefix or quotes (pasting the whole
line fails with `Malformed PSK (length=55)`). The Bluetooth integration
then lists it as a scanner, and each lamp's connection shows which adapter it goes through.

lamp2 is in a bedroom: never switch it on to test the proxy. Check the
link by reading (HA's Bluetooth panel, the proxy's logs).

## The CYD panels

Two ESP32 touch screens with the same four pages for Home Assistant: the
both lying sideways (landscape).

| File | Board | Screen | Name |
| --- | --- | --- | --- |
| `cyd-panel.yaml` | ESP32-2432S028R "Cheap Yellow Display" | 2.8" 240x320 ILI9341 | `cyd-panel` |
| `cyd-panel-35.yaml` | LCDwiki E32R35T (sold as Hosyond), ESP32-32E | 3.5" 480x320 ST7796U | `cyd-panel-35` |

Both: XPT2046 resistive touch, no PSRAM, a CH340 for USB.
`cyd-panel.yaml` is self-contained, its pages laid out in pixels for
320x240 (the user kept the 2.8" as it is, 2026-12-01). `cyd-panel-35.yaml`
holds only its board (pins, screen, touch, name, keys, and substitutions for
font sizes and row and button heights) and includes `cyd-common.yaml`:
Home Assistant's sensors, the scripts, the fonts and the pages, each page
one flex column sized from those substitutions and percentages, so they
fit the screen either way round (CLIMATE's HEAT and COOL stack when tall,
sit side by side when wide: `sp_col_w`). The two copies of the pages are
separate: a change to one isn't on the other. A green terminal look: VT323 and
Silkscreen pixel fonts at 1 bit per pixel, square corners. Four pages, from
the bar at the bottom:

- **STATUS** (at boot): the clock and each calendar's next event, soonest
  first.
- **CLIMATE**: inside (the ecobee), bedroom and outside temperature and
  humidity, the weather, and `climate.thermostat`'s heat and cool
  setpoints and mode. Changes stay inside the guardrails
  (`input_number.thermostat_setpoint_min` / `_max`), keep heat and cool
  5 °F apart in heat_cool, go out 1.5 s after the last tap, and are refused
  while `input_select.lcars_panel_lock` is `hard_locked` or Home Assistant
  isn't connected. No PIN, unlike the LCARS panel.
- **LIGHTS**: on/off and brightness for `light.lamp`, `light.lamp2`
  (bedroom) and `light.living_room_lamp3`.
- **SHOP**: the shopping list's open items (the first 10, from
  `sensor.shopping_list_items`, `k8s_config/ha/shopping.yaml`). Tap an item
  once it's in the cart: it's checked off in HA, and so on the ha-shopping
  page (operations-ivy/ha-shopping). **+ ADD** opens a line and an on-screen
  keyboard; the check mark or Enter adds what's typed (`todo.add_item`),
  CLOSE goes back. The keyboard's keys use LVGL's built-in Montserrat, the
  only font here with its symbols (backspace, OK, close).

The screen dims to 15% after 2 minutes untouched; the first tap after that
only wakes it. Each backlight is also a light in HA
(`light.cyd_panel_backlight`, `light.cyd_panel_3_5_backlight`).

### Flashing

The first flash is over USB (the CH340 on `/dev/ttyUSB0`); after that, over
Wi-Fi:

    esphome/esphome run cyd-panel.yaml --device /dev/ttyUSB0
    esphome/esphome upload cyd-panel.yaml --device <its address>
    esphome/esphome logs cyd-panel.yaml --device <its address>

(`cyd-panel-35.yaml` the same. Use the address, from the router or HA's
device page: `.local` names don't resolve from the Docker container here.) Opening the USB serial port resets
the board. Within 60 s of an OTA update that counts as a failed boot, and
ESPHome rolls back to the previous firmware: read logs over Wi-Fi after an
update, not USB.

The 3.5" may refuse esptool at first ("No serial data received"):
unplugging and replugging it fixed that; its buttons sit under the case.
Its stock firmware is backed up on the laptop (`~/backups/cyd35/`). Reads
at 460800 baud broke off; 115200 worked.

### Screens

- **2.8"**: the `ESP32-2432S028` model preset; LVGL rotates it to
  landscape (`rotation: 90`).
- **3.5"**: ESPHome's generic `ST7796`, then LCDwiki's power and gamma
  settings for this IPS panel (their `ST7796_Init.txt`) as
  `init_sequence`. The screen and touch share one SPI bus (GPIO12-14). A
  whole 480x320 frame is 300 KB with no PSRAM, so LVGL draws in strips
  (`buffer_size: 12%`). LVGL rotates it sideways (`rotation: 90`; it stood
  tall for its first afternoon). The speaker amplifier (GPIO4) is held off and the
  RGB LED kept dark.

### Touch

Both are polled every 50 ms (the IRQ line never fired on the 2.8"), and
calibrated from corner presses near the edges:

- **2.8"** (2026-11-20): in the panel's native portrait frame (LVGL
  rotates touches with the screen), `mirror_x`, because the panel mirrors x.
- **3.5"** (2026-12-01): in the native tall frame too (LVGL rotates
  touches with the screen), `mirror_y`, because its raw y grows upward;
  threshold 250, as its corners read as low as 400. To check a panel's
  touch, log `touch.x`/`touch.y` from `on_touch` and tap the page bar: a
  flipped axis lands taps on the wrong edge.

### In Home Assistant

Each is added through the ESPHome integration with its key from
`secrets.yaml` (`cyd_api_key`, `cyd35_api_key`), then its options: **Allow
the device to perform Home Assistant actions** on. Without that, taps
change nothing.
