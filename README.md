# awesome-adafruit-itsybitsy

EspHub projects and firmware examples for Adafruit ItsyBitsy ESP32 series.

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `adafruit/itsybitsy-esp32` | Adafruit ItsyBitsy ESP32 | `esp32` | 8 MB (Quad) | Quad |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `rgb-blink` | ItsyBitsy ESP32 RGB Blink | `adafruit/itsybitsy-esp32` | `1c5c3467-045f-4625-9fa4-e67a968b739e` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```
