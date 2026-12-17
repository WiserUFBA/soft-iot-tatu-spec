# TATU Protocol Specification

**Version:** 1.2  
**Status:** Stable

---

## Overview

TATU is a lightweight IoT protocol built on top of MQTT. It allows a gateway, broker client, or application to:

- Read sensor values on demand (GET)
- Stream periodic sensor readings (FLOW)
- Subscribe to value-change notifications (EVENT)
- Write to actuators (POST)
- Stop ongoing streaming operations (STOP)
- Know which devices are connected (HEARTBEAT) and in what condition (HEALTH)

All communication is JSON over MQTT. The device subscribes to a request topic and publishes responses, errors, presence and health to separate topics.

---

## Transport

### Topic structure

| Direction | Topic | Purpose | QoS | Retained |
|---|---|---|---|---|
| → device | `{prefix}{device}{reqSuffix}/#` | Requests (device subscribes) | 0 | no |
| device → | `{prefix}{device}{resSuffix}` | Responses | 0 | no |
| device → | `{prefix}{device}{errSuffix}` | Errors | 0 | no |
| device →, broker → | `{prefix}{device}{heartbeatSuffix}` | [Presence](#presence-heartbeat) (v1.1) | see below | yes |
| device → | `{prefix}{device}{healthSuffix}` | [Health](#health-health) (v1.1) | 0 | yes |

Default suffixes: `topicReq = /REQ`, `topicRes = /RES`, `topicErr = /ERR`, `topicHeartbeat = /HEARTBEAT`, `topicHealth = /HEALTH`, `topicPrefix = dev/`. In the device configuration, `topicHeartbeat` and `topicHealth` are optional.

**Example** for device `esp8266-01`:
- Subscribe: `dev/esp8266-01/REQ/#`
- Publish responses: `dev/esp8266-01/RES`
- Publish errors: `dev/esp8266-01/ERR`
- Publish presence: `dev/esp8266-01/HEARTBEAT`
- Publish health: `dev/esp8266-01/HEALTH`

### QoS

Requests, responses, errors and health use QoS 0. The protocol does not depend on delivery guarantees.

The presence Last Will uses QoS 1. The `ok` that the device publishes may use QoS 0 or 1: some embedded MQTT clients block while they wait for the QoS 1 acknowledgement.

---

## Message format

All messages are UTF-8 encoded JSON objects.

### Request

```json
{
  "method": "<METHOD>",
  "sensor": "<sensorName>",
  "time": { "collect": <seconds>, "publish": <seconds> },
  "target": "<METHOD>",
  "value": <any>
}
```

Fields vary by method — see per-method sections below.

### Response

```json
{
  "header": {
    "method": "<METHOD>",
    "device": "<deviceName>",
    "sensor": "<sensorName>",
    "time": { "collect": <seconds>, "publish": <seconds> }
  },
  "payload": {
    "sensors": [
      { "<sensorName>": [<value>, ...] }
    ]
  }
}
```

The `time` field in the header is present only for FLOW and EVENT. GET and POST use a simplified header (see per-method sections).

### Requests for the whole device

*Defined in v1.2.*

In GET, FLOW and EVENT, `sensor` with the device name, or absent, covers the whole device: one request for all its sensors. In the response, `sensor` in the header is the device name, and `payload.sensors` has one entry per sensor.

In the device configuration, an item of `sensors` may carry the optional key `actuator`:

```json
"sensors": [
  {"type": "float", "name": "temperatureSensor"},
  {"type": "bool", "name": "ledActuator", "actuator": true}
]
```

- An item with `"actuator": true` is left out of the requests for the whole device. It only answers to its own name.
- Without the key, a request for the whole device also calls the actuator function, with no value.
- If no sensor is left to read, the request produces a `SENSOR_NOT_FOUND` error.
- POST never covers the whole device: with the device name, or without `sensor`, it produces a `SENSOR_NOT_FOUND` error.
- To stop a task of the whole device, send STOP with the device name in `sensor`.

### Read errors

*Defined in v1.2.*

An exception in a sensor function produces a `SENSOR_READ_ERROR`, with the sensor name at the start of `message`. It never ends a FLOW or EVENT task.

| Method | Errors | Data |
|---|---|---|
| GET | one per failing sensor | The response carries the sensors that were read. If none was read, there is no response |
| FLOW | one per failing sensor per window | The sample is discarded. A sensor with no sample in the window has an empty array |
| EVENT | one per failing sensor, until its next successful read | The sample is discarded, and the sensor keeps its last value. If its first read failed, the first successful read counts as a change |

---

## Methods

### GET — one-shot read

Reads the current value of one sensor (or all sensors on the device) and returns it immediately.

**Request:**
```json
{"method": "GET", "sensor": "temperatureSensor"}
```

- `sensor`: sensor function name. With the device name, or absent, reads [all sensors](#requests-for-the-whole-device) at once.

**Response:**
```json
{
  "header": {"method": "GET", "device": "esp8266-01", "sensor": "temperatureSensor"},
  "payload": {"sensors": [{"temperatureSensor": [24.2]}]}
}
```

Each sensor value is wrapped in a single-element array for consistency with FLOW and EVENT responses.

---

### FLOW — periodic streaming

Collects sensor values every `collect` seconds and publishes accumulated batches every `publish` seconds. Runs until a STOP command is received.

**Constraints:**
- `collect` and `publish` must be [whole seconds](#time-values), greater than 0.
- `publish` must be ≥ `collect`.
- Violating any constraint produces an `INVALID_PARAMS` error and the task is not created.

**Request:**
```json
{"method": "FLOW", "sensor": "temperatureSensor", "time": {"collect": 5, "publish": 30}}
```

- `sensor`: sensor name. With the device name, or absent, covers [all sensors](#requests-for-the-whole-device).
- `time.collect`: collection interval in seconds.
- `time.publish`: publish interval in seconds. Defaults to `collect` if omitted.

**Response** (published every `publish` seconds):
```json
{
  "header": {
    "method": "FLOW", "device": "esp8266-01", "sensor": "temperatureSensor",
    "time": {"collect": 5, "publish": 30}
  },
  "payload": {"sensors": [{"temperatureSensor": [24.2, 24.5, 24.5, 24.8, 24.5, 24.5]}]}
}
```

All values collected in the window are published, even if repeated. The array length equals the number of successful collections in the window, up to the [buffer limit](#buffer-limits) of the implementation, if it has one.

---

### EVENT — change detection

Polls the sensor every `collect` seconds and publishes only when the value changes. The current value is published immediately on creation as a reference baseline for the consumer.

**Constraints:**
- `collect` must be [whole seconds](#time-values), greater than 0.
- `publish` (if provided) must be whole seconds: `0`, or ≥ `collect`.
- Violating any constraint produces an `INVALID_PARAMS` error and the task is not created.

#### Immediate mode (`publish` omitted or `0`)

Publishes a single-value response as soon as any change is detected.

**Request:**
```json
{"method": "EVENT", "sensor": "lightSensor", "time": {"collect": 1}}
```

**Response on creation (initial value):**
```json
{
  "header": {"method": "EVENT", "device": "esp8266-01", "sensor": "lightSensor", "time": {"collect": 1, "publish": 0}},
  "payload": {"sensors": [{"lightSensor": [842]}]}
}
```

**Response on each subsequent change** (same header format, updated value).

`sensor` follows the same rule as in FLOW: with the device name, or absent, it covers [all sensors](#requests-for-the-whole-device). The initial response then carries every sensor that was read, and each subsequent response carries **only the sensors that changed**:

```json
{
  "header": {"method": "EVENT", "device": "esp8266-01", "sensor": "esp8266-01", "time": {"collect": 1, "publish": 0}},
  "payload": {"sensors": [{"lightSensor": [901]}]}
}
```

#### Windowed mode (`publish` > 0)

Buffers only the values that changed within the window and publishes them as a batch every `publish` seconds. If no change occurred in the window, the publish is skipped.

**Request:**
```json
{"method": "EVENT", "sensor": "lightSensor", "time": {"collect": 1, "publish": 30}}
```

**Response every `publish` seconds (only if changes occurred):**
```json
{
  "header": {"method": "EVENT", "device": "esp8266-01", "sensor": "lightSensor", "time": {"collect": 1, "publish": 30}},
  "payload": {"sensors": [{"lightSensor": [842, 901, 876]}]}
}
```

For the whole device, each response carries only the sensors that changed in the window, each one with its own changes.

**Comparison with FLOW:**

| | FLOW | EVENT (immediate) | EVENT (windowed) |
|---|---|---|---|
| Publishes repeated values | yes | no | no |
| Publish trigger | timer | value change | timer (if changed) |
| Initial value on creation | no | yes | yes |

---

### POST — actuator write

Writes a value to an actuator function and returns the result.

**Request:**
```json
{"method": "POST", "sensor": "ledActuator", "value": true}
```

- `sensor`: actuator function name.
- `value`: value passed to the actuator function. Type depends on the actuator.

**Response:**
```json
{
  "header": {"method": "POST", "device": "esp8266-01", "sensor": "ledActuator", "value": true},
  "payload": {"value": true}
}
```

`value` in the header and payload is the value returned by the actuator function after applying the write.

---

### STOP — stop an ongoing operation

Stops a running FLOW or EVENT task.

**Request:**
```json
{"method": "STOP", "sensor": "temperatureSensor", "target": "FLOW"}
```

- `sensor`: **required**. Must match the sensor name used when the task was created. Omitting it produces an `INVALID_PARAMS` error.
- `target`: method to stop — `"FLOW"` or `"EVENT"`. Defaults to `"FLOW"` if omitted.

If the target task is not currently running, produces a `STOP_NOT_FOUND` error.

STOP produces no response on success — silence confirms the task was stopped.

---

## Presence (HEARTBEAT)

*Added in v1.1.*

Tells whether a device is connected to the broker and can receive requests.

**After each connection**, once subscribed to the request topic, the device publishes, retained:

```json
{"device": "esp8266-01", "status": "ok"}
```

**Before each connection**, the device registers a Last Will on the same topic, retained and with QoS 1. The broker publishes it when the connection ends without DISCONNECT (device hung, process killed, no power or no network):

```json
{"device": "esp8266-01", "status": "error", "reason": "offline"}
```

| Field | Required | Meaning |
|---|---|---|
| `device` | yes | Device name |
| `status` | yes | `ok`; `degraded`: connected, with a problem that the device itself detected; `error`: disconnected or, without `reason`, connected with a critical failure |
| `reason` | when disconnected | `offline`: the connection was lost (published by the broker); `shutdown`: the device disconnected on purpose |
| `ts` | no | ISO 8601 time with UTC offset, on devices with a clock. In a Last Will it is the time of the connection, not of the failure |

**Rules for the device:**

- The Last Will must belong to the MQTT connection that receives the requests. Otherwise the device could look present without being able to answer.
- A device that sends DISCONNECT must first publish `status: "error"` with `reason: "shutdown"`, retained. The broker discards the Last Will after a DISCONNECT, and the retained `ok` would stay.
- The recommended keepalive is 60 s. The broker then publishes the Last Will at most 90 s after the device disappears, or at once if the socket is closed.
- The device may publish again while connected, for example when `status` changes.

**Rules for the consumer:**

- Subscribe to `{prefix}+{heartbeatSuffix}`. Because the messages are retained, the last state of every device arrives right after the subscription.
- A device with no retained message has an unknown state: it may never have connected, or it implements v1.0.
- To clear the state of a device taken out of service, publish an empty retained message to its presence topic, and another to its health topic.

---

## Health (HEALTH)

*Added in v1.1.*

Describes the condition of the device: network link, temperature, memory, last reset. It does not carry sensor readings.

The device publishes one JSON object, retained, after each connection and then periodically. Recommended interval: 1 minute on single-board computers and 5 minutes on microcontrollers.

Only `device` is required. A value that the device cannot read is `null` or absent, and consumers must ignore fields they do not know. New fields do not require a new version of this document, as long as the fields below keep their names and units.

**Any device:**

| Field | Type | Meaning |
|---|---|---|
| `device` | string | Device name |
| `sinal` | integer | WiFi signal, in dBm |
| `ap` | string | BSSID of the access point |
| `freq` | integer | Frequency of the WiFi channel, in MHz |
| `temp` | number | Temperature of the processor, in °C |
| `ligado_h` | number | Hours since boot |

**Microcontrollers:**

| Field | Type | Meaning |
|---|---|---|
| `heap_livre` | integer | Free heap, in bytes |
| `conexoes` | integer | Broker connections since boot (1 = no reconnection) |
| `reset` | integer | Cause of the last boot: 1 hardware watchdog, 2 fatal exception, 3 software watchdog, 4 restart by software, 5 wake-up from deep sleep, 6 power or reset pin |
| `watchdog` | string | Why the TATU watchdog restarted the device: `parado` (the main loop stopped) or `sem_broker` (too long without a broker). `null` if it did not |
| `fase` | string | What the device was doing when the last reset happened. The values depend on the implementation |

**Single-board computers:**

| Field | Type | Meaning |
|---|---|---|
| `ts` | string | Time of the measurement, ISO 8601 with UTC offset |
| `carga` | array | Load average over 1, 5 and 15 minutes |
| `mem_livre_mb` | integer | Available memory, in MB |
| `disco` | integer | Disk in use, in % |
| `throttled` | string | Undervoltage and throttling flags of the Raspberry Pi, in hexadecimal |
| `taxa` | number | WiFi transmit bit rate, in Mbit/s |
| `tatu` | string | State of the TATU service, as reported by systemd (`active`, `inactive`, `failed`) |
| `wifi` | string | In place of `sinal`, `ap`, `freq` and `taxa` when there is no link data: `desconectado` or `iw_sem_resposta` |

**Example, microcontroller:**
```json
{"device": "pico-w01", "sinal": -45, "ap": "02:00:00:00:aa:09", "freq": 2437, "temp": 34.5, "heap_livre": 166192, "ligado_h": 12.4, "conexoes": 1, "reset": 6, "watchdog": null, "fase": null}
```

**Example, single-board computer:**
```json
{"device": "rpi4-p01", "ts": "2026-12-16T14:11:00-03:00", "temp": 47.2, "throttled": "0x0", "carga": [0.1, 0.08, 0.09], "mem_livre_mb": 7588, "disco": 15, "sinal": -39, "ap": "02:00:00:00:aa:0a", "freq": 5260, "taxa": 390.0, "tatu": "active", "ligado_h": 166.8}
```

**Presence and health together.** On microcontrollers, TATU publishes both. On single-board computers, HEALTH may come from another process and another MQTT connection, which is why the two topics are separate:

| HEARTBEAT | HEALTH | Meaning |
|---|---|---|
| `ok` | arriving | Device in service |
| `offline` | arriving | Device on and connected to the network, TATU stopped |
| `offline` | stopped | Device without power or without network, or hung |

To know whether HEALTH is still arriving, use the arrival time, not `ts`: a device may publish before its clock is set, and a retained message may be old.

---

## Default flows

*Added in v1.1.*

A device may start FLOW and EVENT tasks by itself, without waiting for a request. The tasks are listed in `defaultFlows`, in the device configuration. Each item is a request payload:

```json
"defaultFlows": [
  {"method": "FLOW", "time": {"collect": 10, "publish": 60}},
  {"method": "EVENT", "sensor": "flameSensor", "time": {"collect": 1}}
]
```

- The tasks start once, after the first successful connection since TATU started. Reconnections do not restart or duplicate them.
- Only FLOW and EVENT are accepted. Items with another method are ignored.
- An item without `sensor` covers the [whole device](#requests-for-the-whole-device).
- Validation is the same as for a request: an invalid item produces the usual error on the error topic, and the other items still start.
- Responses are identical to those of a requested task. The consumer cannot tell them apart, and does not need to.
- The [task identity](#concurrency-and-task-identity) is also the same: a request for the same method and sensor replaces the default task, and STOP ends it. Both last until TATU starts again.
- Without `defaultFlows`, nothing starts until a request arrives.

---

## Error responses

Errors are published to the `/ERR` topic as JSON:

```json
{"code": "<ERROR_CODE>", "message": "<human-readable detail>"}
```

| Code | Produced by | Cause |
|---|---|---|
| `SENSOR_NOT_FOUND` | GET, FLOW, EVENT, POST | Sensor name not registered on this device; POST without `sensor` or with the device name |
| `INVALID_PARAMS` | FLOW, EVENT, STOP | `time` fields that are not whole seconds or are out of range; STOP without `sensor` |
| `UNKNOWN_METHOD` | any | Unrecognised `method` value |
| `STOP_NOT_FOUND` | STOP | Target task is not currently running |
| `SENSOR_READ_ERROR` | GET, FLOW, EVENT, POST | Exception raised by the sensor/actuator function |

The `message` field is optional and carries implementation-specific detail. Consumers must not depend on its content — use `code` for programmatic handling.

---

## Validation rules summary

| Rule | Methods | Error |
|---|---|---|
| `sensor` field, if present, must match a registered sensor or the device name | GET, FLOW, EVENT | `SENSOR_NOT_FOUND` |
| `sensor` field is required and must match a registered actuator or sensor | POST | `SENSOR_NOT_FOUND` |
| `time.collect` must be a positive integer | FLOW, EVENT | `INVALID_PARAMS` |
| `time.publish` must be an integer ≥ `time.collect`; in EVENT, also `0` | FLOW, EVENT | `INVALID_PARAMS` |
| `time.collect` and `time.publish` must be within the [maximum period](#time-values) of the implementation, if it has one | FLOW, EVENT | `INVALID_PARAMS` |
| `sensor` field is required | STOP | `INVALID_PARAMS` |
| `method` must be one of GET, FLOW, EVENT, POST, STOP | any | `UNKNOWN_METHOD` |

---

## Concurrency and task identity

Each (method, device, sensor) triple identifies one task. Sending a new FLOW or EVENT request for the same triple replaces the existing task — the old one is stopped and the new one starts immediately.

---

## Time values

`time.collect` and `time.publish` are JSON numbers with an integer value, in seconds. `5.0` is the integer 5. An implementation must refuse any other value with `INVALID_PARAMS`, and must not truncate or convert it: a fraction (`1.9`), a string (`"5"`), a boolean, `null`.

The maximum period belongs to each implementation: the clock of a microcontroller may wrap around after a few days. An implementation must document its maximum, or that it has none, and refuse a longer period with `INVALID_PARAMS`. A refused request does not change a task that is already running, and a refused item of [`defaultFlows`](#default-flows) does not prevent the others from starting.

---

## Buffer limits

The limit belongs to each implementation: one that runs on a device with little memory may impose a maximum number of samples per sensor per window in FLOW and EVENT (windowed), and one with enough memory does not need to. An implementation must document its limit, or that it has none.

Where there is a limit:

- The recommended value is 30 samples per sensor per window.
- Values collected beyond the limit are dropped (drop-newest policy), and the message does not say that this happened.

To receive every sample from any implementation that follows the recommended limit, keep `time.publish` at or below 30 times `time.collect`.

---

## Timing model

All intervals are in seconds. Implementations must use drift-free deadline advancement: each deadline is advanced from its previous value, not from the current time, so accumulated delays do not shift the schedule. Missed deadlines are skipped in O(1).

---

## Protocol versioning

This document describes **v1.2**. Each version keeps what the previous one defined:

| Version | What it adds |
|---|---|
| v1.0 | methods, responses and errors |
| v1.1 | presence, health and default flows |
| v1.2 | rules for what v1.1 left open: requests for the whole device and read errors |

To conform to v1.2, an implementation must support:

| Feature | Since | Requirement |
|---|---|---|
| Methods, responses and errors | v1.0 | required |
| HEARTBEAT with Last Will | v1.1 | required |
| `defaultFlows` | v1.1 | required |
| HEALTH | v1.1 | recommended |
| Requests for the whole device, with the `actuator` key | v1.2 | required |
| Read errors | v1.2 | required |

An implementation that stays in an earlier version must say so in its documentation, with the rules that it does not follow.

Future versions increment the minor version for backwards-compatible additions and the major version for breaking changes. Breaking changes require coordinated updates across all implementations.
