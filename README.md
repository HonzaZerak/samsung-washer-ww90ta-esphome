# Samsung washer WW90TA → Home Assistant (ESPHome, read-only)

Reads the internal serial line of a **Samsung WW90TA046AE** washing machine (no SmartThings needed) with a D1 mini.
Tap point: the **internal line between the control panel and the main board** (8-pin connector at the panel).
**GND is taken from the service HASS connector** (pin 4). The HASS port itself stays silent during washing – it only
answers a Samsung service tool – so the data comes from the panel line.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Entities
Washing state (washing / paused / ready / finished / off), program, remaining time, progress %, temperature,
spin speed, rinse count, display text, error code (4C, 5C, dE, UE …), **door locked**, **door open (estimate)**, bus OK.

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities and values from my installation.*

## Wiring (D1 mini + BSS138 level shifter, 5 V → 3.3 V)
![wiring](docs/wiring.png)

![Where to connect – overview](docs/data-tap-overview.jpg)
*Overview with the top cover removed: the D1 mini and the level shifter on the counterweight, the two **data** jumpers (pin 1 violet → yellow/red wire → D5, pin 2 pink → blue/black wire → D7)
back-probed into the panel ↔ main board connector (bottom right). GND comes from the HASS service connector (photo below).*

| From | To |
|---|---|
| Panel ↔ main board connector, **pin 1 (violet)** – main board → panel, 32-byte frames `5A A5 8x …` (display, lock, program) | shifter HV2 → LV2 → **D5 (GPIO14)** |
| Panel ↔ main board connector, **pin 2 (pink)** – panel → main board, 30-byte frames `5A A5 08 …` | shifter HV1 → LV1 → **D7 (GPIO13)** |
| **HASS pin 4 GND (yellow)** | shifter GND + D1 mini G |
| shifter HV / LV | D1 mini 5V / 3V3 |

Both lines: **9600 8N1**, 5 V logic. The ESP only listens – nothing is ever sent to the washer.

### HASS service connector pinout (WW90TA)
| HASS pin | Wire | Signal | Use |
|---|---|---|---|
| 1 | sky blue | 5 V | **do not connect** |
| 2 | brown | TEST_TXD | not used (silent) |
| 3 | green | TEST_RXD | **never connect** |
| 4 | yellow | **GND** | ✅ ground for the ESP |
| 5 | white/red | BOOT | **never connect** (bootloader!) |

![HASS connector – GND taken from pin 4](docs/hass-connector-gnd.jpg)
*HASS service connector behind the top cover; the green-taped cable is my extension to the ESP (GND from the yellow wire).*

Panel-connector wire colours are from my unit and were not verified with a multimeter – **measure first**
(5 V idle on the data lines against GND). Power the D1 mini from a USB charger.

## Protocol
* 9600 8N1, frames start with `5A A5`. Board→panel frame is 32 bytes (`5A A5 8C …` / `5A A5 80 …`).
* byte 4/6/8 = 7-segment digits (bits a6 b5 c4 g3 f2 e1 d0, bit7 = colon) → remaining time / error codes
* byte 5 bit0 = door lock · byte 12 = spin (01 1400, 02 1200, 04 800, 08 400) · byte 14 = rinses · byte 16 = temperature (01 90°, 02 60°, 04 40°, 08 30°, 10 20°, 00 cold)
* byte 18/20 = program LED (blinking = running) · byte 23 = beep code (`0B` = door closed; 07, 13–18 = keys)
* Door **opening** is not sent on the line – only the close beep, so "door open" is an estimate (unlocked after a cycle → open; close beep → closed).

## Code
The complete ESPHome firmware is in **[`samsung-washer.yaml`](samsung-washer.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `samsung-washer.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pins / sensor addresses marked in the comments, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## Home Assistant examples
Notify when the wash is finished (replace `notify.mobile_app_your_phone`):
```yaml
automation:
  - alias: "Washer finished"
    triggers:
      - trigger: state
        entity_id: sensor.samsung_washer_wash_state
        to: "Finished"
    actions:
      - action: notify.mobile_app_your_phone
        data:
          title: "Washer"
          message: "Washing is finished – {{ states('sensor.samsung_washer_program') }}"
```
Dashboard card:
```yaml
type: entities
title: Washer
entities:
  - sensor.samsung_washer_wash_state
  - sensor.samsung_washer_program
  - sensor.samsung_washer_remaining
  - sensor.samsung_washer_progress
  - sensor.samsung_washer_wash_temperature
  - sensor.samsung_washer_spin_speed
  - binary_sensor.samsung_washer_door_locked
  - sensor.samsung_washer_error
```

## Troubleshooting
* **No data / "Panel line OK" off** – swap the two data jumpers (D5 ↔ D7) and check that GND is connected to HASS pin 4.
* **Garbage in "Last data (hex)"** – try another "Line mode" (select entity); the WW90TA uses 9600 8N1.
* **Wrong program names** – other WW90… models may code programs differently; open an issue with the raw data.

## ⚠️ Safety & disclaimer

* Mains-powered appliance – **unplug it / switch off the breaker** before opening it. Boards may not be isolated from mains.
* The ESP only **listens** (RX); nothing is sent to the appliance.
* Opening the appliance voids the warranty. **You do this at your own risk.**
* Not affiliated with the manufacturer; brand names are used only to describe compatibility.

## More projects by OLAF

* [bosch-oven-dbus-esphome](https://github.com/Olaf-laboratory/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [aeg-dryer-macs-esphome](https://github.com/Olaf-laboratory/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [acer-projector-rs232-esphome](https://github.com/Olaf-laboratory/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [viessmann-vitodens-opentherm-esphome](https://github.com/Olaf-laboratory/viessmann-vitodens-opentherm-esphome) – Viessmann Vitodens 111-W boiler – OpenTherm control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/Olaf-laboratory/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/Olaf-laboratory/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/Olaf-laboratory/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [wattrouter-eco-usb-reader](https://github.com/Olaf-laboratory/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/Olaf-laboratory/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)
* [tapo-c200-unbrick-uart-recovery](https://github.com/Olaf-laboratory/tapo-c200-unbrick-uart-recovery) – Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery
* [solax-ev-charger-solar-home-assistant](https://github.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant) – SolaX X3-HAC EV charger – smart solar & off-peak charging (blueprints)
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
