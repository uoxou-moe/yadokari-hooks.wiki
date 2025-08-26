# API

## Common Event Format

| Field       | Type     | Description     |
| ----------- | -------- | --------------- |
| `event`     | string   | Type of event   |
| `timestamp` | datetime | Event timestamp |

---

## Server Start Event

**Example:**

```json
{
  "event": "server_start",
  "data": {
    "version": "1.12.4",
    "host": "example.com",
    "port": 25565,
    "implementation": {
      "name": "SpongeVanilla",
      "version": "1.21.4-13.0.0-RC1937"
    }
  },
  "timestamp": "2020-01-01 08:30"
}
```

**Extends:** [Common Event Format](#common-event-format)

| Field   | Type                     | Description         |
| ------- | ------------------------ | ------------------- |
| `event` | `"server_start"`         | Type of event       |
| `data`  | Server Start Data Object | Event-specific data |

### Server Start Data Object

| Field            | Type                   | Description                             |
| ---------------- | ---------------------- | --------------------------------------- |
| `version`        | string                 | Minecraft version                       |
| `host`           | string                 | Server host address                     |
| `port`           | number                 | Server port number                      |
| `implementation` | Plugin Metadata Object | Metadata of the implementation platform |

---

## Server Stop Event

**Example:**

```json
{
  "event": "server_stop",
  "data": {},
  "timestamp": "2020-01-01 08:30"
}
```

**Extends:** [Common Event Format](#common-event-format)

| Field   | Type                    | Description         |
| ------- | ----------------------- | ------------------- |
| `event` | `"server_stop"`         | Type of event       |
| `data`  | Server Stop Data Object | Event-specific data |

### Server Stop Data Object

| Field | Type | Description |
| ----- | ---- | ----------- |

---

## Player Join Event

**Example:**

```json
{
  "event": "player_join",
  "data": {
    "player_name": "Steve",
    "player_uuid": "8667ba71-b85a-4004-af54-457a9734eed7"
  },
  "timestamp": "2020-01-01 08:31"
}
```

**Extends:** [Common Event Format](#common-event-format)

| Field   | Type                    | Description         |
| ------- | ----------------------- | ------------------- |
| `event` | `"player_join"`         | Type of event       |
| `data`  | Player Join Data Object | Event-specific data |

### Player Join Data Object

| Field         | Type   | Description        |
| ------------- | ------ | ------------------ |
| `player_name` | string | Player name        |
| `player_uuid` | string | Player UUID string |

---

## Player Leave Event

**Example:**

```json
{
  "event": "player_leave",
  "data": {
    "player_name": "Steve",
    "player_uuid": "8667ba71-b85a-4004-af54-457a9734eed7"
  },
  "timestamp": "2020-01-01 08:32"
}
```

**Extends:** [Common Event Format](#common-event-format)

| Field   | Type                     | Description         |
| ------- | ------------------------ | ------------------- |
| `event` | `"player_leave"`         | Type of event       |
| `data`  | Player Leave Data Object | Event-specific data |

### Player Leave Data Object

| Field         | Type   | Description        |
| ------------- | ------ | ------------------ |
| `player_name` | string | Player name        |
| `player_uuid` | string | Player UUID string |

---

## Player Chat Event

**Example:**

```json
{
  "event": "player_chat",
  "data": {
    "player_name": "Steve",
    "player_uuid": "8667ba71-b85a-4004-af54-457a9734eed7",
    "message": "Hello, world!"
  },
  "timestamp": "2020-01-01 08:33"
}
```

**Extends:** [Common Event Format](#common-event-format)

| Field   | Type                    | Description         |
| ------- | ----------------------- | ------------------- |
| `event` | `"player_chat"`         | Type of event       |
| `data`  | Player Chat Data Object | Event-specific data |

### Player Chat Data Object

| Field         | Type   | Description        |
| ------------- | ------ | ------------------ |
| `player_name` | string | Player name        |
| `player_uuid` | string | Player UUID string |
| `message`     | string | Chat message       |

---
