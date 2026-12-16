# soft-iot-tatu-spec

Canonical specification of the **TATU protocol** — a lightweight IoT protocol built on top of MQTT for reading sensors and writing actuators on embedded and single-board computer devices.

This repository is the single source of truth for the protocol. All implementations must conform to it.

## Contents

- [PROTOCOL.md](PROTOCOL.md) — full protocol specification (v1.2)
- [SENSOR-NAMING.md](SENSOR-NAMING.md) — camelCase sensor naming convention and taxonomy
- [CHANGELOG.md](CHANGELOG.md) — version history

## Current version

**v1.2** — stable.

## Implementations

| Platform | Version | Repository |
|---|---|---|
| CPython (Raspberry Pi, Linux SBC) | v1.2 | [soft-iot-tatu-python](https://github.com/WiserUFBA/soft-iot-tatu-python) |
| MicroPython (Raspberry Pi Pico W) | v1.2 | [soft-iot-tatu-upython](https://github.com/WiserUFBA/soft-iot-tatu-upython) |
| MicroPython (ESP8266) | v1.1 | [soft-iot-tatu-upython](https://github.com/WiserUFBA/soft-iot-tatu-upython) |

## Contributing

Protocol changes require updating this spec **and** all active implementations simultaneously. Open an issue here to propose a change before modifying any implementation repository.
