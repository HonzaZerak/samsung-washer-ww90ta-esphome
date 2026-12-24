# Samsung washer WW90TA → Home Assistant (ESPHome, read-only)

Reads the internal serial line of a **Samsung WW90TA046AE** washing machine (no SmartThings needed) with a D1 mini.
Tap point: the service/**HASS** connector – pin 2 TEST_TXD (frames from the main board to the panel).

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Entities
Washing state (washing / paused / ready / finished / off), program, remaining time, progress %, temperature,
spin speed, rinse count, display text, error code (4C, 5C, dE, UE …), **door locked**, **door open (estimate)**, bus OK.
_Entity names are in Czech in the YAML – rename them as you like._

## Wiring (D1 mini + BSS138 level shifter)
| From | To |
|---|---|
| HASS pin 2 TEST_TXD | level shifter HV1 → LV1 → **D7 (GPIO13)** |
| HASS pin 4 GND | shifter GND + D1 mini G |
| shifter HV / LV | D1 mini 5V / 3V3 |
**Do not connect** HASS 5V, TEST_RXD or BOOT. Power the D1 mini from a USB charger.

## Protocol
* 9600 8N1, frames start with `5A A5`. Board→panel frame is 32 bytes (`5A A5 8C …` / `5A A5 80 …`).
* byte 4/6/8 = 7-segment digits (bits a6 b5 c4 g3 f2 e1 d0, bit7 = colon) → remaining time / error codes
* byte 5 bit0 = door lock · byte 12 = spin (01 1400, 02 1200, 04 800, 08 400) · byte 14 = rinses · byte 16 = temperature (01 90°, 02 60°, 04 40°, 08 30°, 10 20°, 00 cold)
* byte 18/20 = program LED (blinking = running) · byte 23 = beep code (`0B` = door closed; 07, 13–18 = keys)
* Door **opening** is not sent on the line – only the close beep, so "door open" is an estimate (unlocked after a cycle → open; close beep → closed).

## ⚠️ Safety & disclaimer

* Mains-powered appliance – **unplug it / switch off the breaker** before opening it. Boards may not be isolated from mains.
* The ESP only **listens** (RX); nothing is sent to the appliance.
* Opening the appliance voids the warranty. **You do this at your own risk.**
* Not affiliated with the manufacturer; brand names are used only to describe compatibility.

## Author

**ZetorX** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).

---
### 🇨🇿 Česky
Odposlech pračky Samsung WW90TA přes servisní konektor HASS a D1 mini. Stav praní, program, zbývající čas,
teplota, otáčky, chybové kódy a zámek dvířek do HA. Jen poslouchá. Zásah na vlastní riziko.
