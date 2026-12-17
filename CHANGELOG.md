# Changelog

All notable changes to the TATU protocol are documented here.

Format: `[vMAJOR.MINOR] — YYYY-MM-DD`

---

## [v1.2] — 2026-12-16

Defines what v1.1 left open and the implementations did in different ways. Requests for a sensor by its name do not change.

### Added

- **Requests for the whole device**: in GET, FLOW and EVENT, `sensor` with the device name or absent. An EVENT of the whole device publishes only the sensors that changed.
- **Read errors**: what each method publishes when a sensor fails. A GET of the whole device returns the sensors that were read, and one error for each of the others.
- **Optional configuration key**: `actuator`, in the items of `sensors`.

### Changed

- **POST**: the document now states that the device name, or no `sensor`, produces `SENSOR_NOT_FOUND`.
- **defaultFlows**: an EVENT item no longer needs to name a sensor.

### Clarified

- **Buffer limits**: the limit of samples per window belongs to each implementation, which documents it or states that it has none.
- **Time values** (2026-12-17): `time.publish` follows the rule of `time.collect`: whole seconds, or `INVALID_PARAMS`. Implementations do not truncate or convert the value. The maximum period belongs to each implementation, which documents it or states that it has none.

---

## [v1.1] — 2026-12-16

Documents what the implementations already do. Methods, responses and errors do not change.

### Added

- **HEARTBEAT**: presence of the device on a retained topic, with an MQTT Last Will.
- **HEALTH**: condition of the device on a retained topic, with common fields for microcontrollers and single-board computers.
- **defaultFlows**: FLOW and EVENT tasks that the device starts by itself.
- **Optional configuration keys**: `topicHeartbeat` and `topicHealth`.
- **Conformance table**: what an implementation must support.

### Changed

- **Transport**: the topic table now states QoS and retention. Requests, responses and errors stay at QoS 0, not retained.

---

## [v1.0] — 2026-09-15

First stable release. Consolidates behaviour validated across the MicroPython (ESP8266) and CPython (Raspberry Pi) implementations.

### Defined

- **Transport**: MQTT topics, QoS 0, JSON encoding.
- **GET**: one-shot sensor read; device name reads all sensors.
- **FLOW**: periodic collection with drift-free deadlines; `publish` ≥ `collect`.
- **EVENT immediate** (`publish=0`): publishes initial value on creation; subsequent publishes on each value change.
- **EVENT windowed** (`publish>0`): buffers only changed values; publishes batch every `publish` seconds; skips publish if buffer empty.
- **POST**: actuator write returning the applied value.
- **STOP**: requires `sensor` field; `INVALID_PARAMS` if absent; `STOP_NOT_FOUND` if task not running.
- **Error codes**: `SENSOR_NOT_FOUND`, `INVALID_PARAMS`, `UNKNOWN_METHOD`, `STOP_NOT_FOUND`, `SENSOR_READ_ERROR`.
- **Concurrency rule**: same (method, device, sensor) triple replaces the existing task.
- **Buffer limit**: 30 samples, drop-newest.
- **Timing model**: drift-free deadline advancement.
