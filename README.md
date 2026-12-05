# awesome-adafruit-itsybitsy

EspHub projects and firmware examples for Adafruit ItsyBitsy ESP32 series.

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards.

- **Board pages:** [Adafruit ItsyBitsy ESP32](https://esphub.ai/boards/adafruit/itsybitsy-esp32)
- **Browse:** [All Adafruit boards](https://esphub.ai/boards/adafruit) · [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `adafruit/itsybitsy-esp32` | Adafruit ItsyBitsy ESP32 | `esp32` | 8 MB (Quad) | Quad |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## Return to EspHub Bootloader

Hold the listed button while powering on the board. Keep it pressed until the application samples it at startup.

| Board | Button |
|---|---|
| `adafruit/itsybitsy-esp32` | BUTTON / SW_I35 |

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
