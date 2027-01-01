# 433mhz-ceiling-fan-esp32

[![GitHub Activity](https://img.shields.io/github/commit-activity/y/tonymyatt/433mhz-ceiling-fan-esp32)](https://github.com/tonymyatt/433mhz-ceiling-fan-esp32/commits/main)
[![License](https://img.shields.io/github/license/tonymyatt/433mhz-ceiling-fan-esp32)](LICENSE)
![Project Maintenance](https://img.shields.io/badge/maintainer-%40tonymyatt-blue)

ESPHome based smart ceiling fan and light control via 433Mhz radio in Home Assistant.

## How it works

An ESP32 with a CC1101 433 MHz radio module acts as a gateway between Home Assistant and the ceiling fan. It emulates the fan's handheld remote, so there is no modification to the fan and no mains wiring. The original remote keeps working.

```
Home Assistant <--Wi-Fi--> ESP32 + CC1101  433.92MHz--> Fan and Light
                           Handheld remote 433.92MHz--> Controller
```

- **Sending:** the ESP32 builds the same code the remote would send and transmits it through the CC1101.
- **Listening:** when idle, the radio receives presses from the handheld remote so Home Assistant stays in step.
- **State:** the fan sends nothing back, so light and fan state are assumed. Resync buttons are in HA to correct them if they drift. The light is assumed off at 3 am.

### Hardware

- ESP32 development board
- CC1101 433 MHz radio module with antenna
- Tested with a DCL45I01L DC motor controller and YK02 remote (Bayside Archer)

### Wiring

| CC1101 pin | Signal | ESP32 |
|---|---|---|
| 1 | GND | GND |
| 2 | VCC | 3V3 (not 5 V) |
| 3 | GDO0 (transmit) | GPIO21 |
| 4 | CSN | GPIO5 |
| 5 | SCK | GPIO18 |
| 6 | MOSI | GPIO23 |
| 7 | MISO | GPIO19 |
| 8 | GDO2 (receive) | GPIO22 |

Pin numbering varies between CC1101 modules, so check yours before powering it.

## TODO

- [ ] Finalise this readme
- [ ] Publish ESPHome yaml
- [ ] Move hardware off prototyping board
- [ ] Design 3d printed enclosure

## Find me

- MakerWorld: [@tonymyatt](https://makerworld.com/en/@tonymyatt)
- Home Assistant Community: [tonymyatt](https://community.home-assistant.io/u/tonymyatt/)

## Licence

MIT License. See [LICENSE](LICENSE).
