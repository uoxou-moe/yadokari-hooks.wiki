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

| Field   | Type                                                  | Description         |
| ------- | ----------------------------------------------------- | ------------------- |
| `event` | `"server_start"`                                      | Type of event       |
| `data`  | [Server Start Data Object](#server-start-data-object) | Event-specific data |

### Server Start Data Object

| Field            | Type                                              | Description                             |
| ---------------- | ------------------------------------------------- | --------------------------------------- |
| `version`        | string                                            | Minecraft version                       |
| `host`           | string                                            | Server host address                     |
| `port`           | number                                            | Server port number                      |
| `implementation` | [Plugin Metadata Object](#plugin-metadata-object) | Metadata of the implementation platform |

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

| Field   | Type                                                | Description         |
| ------- | --------------------------------------------------- | ------------------- |
| `event` | `"server_stop"`                                     | Type of event       |
| `data`  | [Server Stop Data Object](#server-stop-data-object) | Event-specific data |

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
    "player": {
      "name": "Steve",
      "uuid": "8667ba71-b85a-4004-af54-457a9734eed7"
    }
  },
  "timestamp": "2020-01-01 08:31"
}
```

**Extends:** [Common Event Format](#common-event-format)

| Field   | Type                                                | Description         |
| ------- | --------------------------------------------------- | ------------------- |
| `event` | `"player_join"`                                     | Type of event       |
| `data`  | [Player Join Data Object](#player-join-data-object) | Event-specific data |

### Player Join Data Object

| Field    | Type                            | Description        |
| -------- | ------------------------------- | ------------------ |
| `player` | [Player Object](#player-object) | Player information |

---

## Player Leave Event

**Example:**

```json
{
  "event": "player_leave",
  "data": {
    "player": {
      "name": "Steve",
      "uuid": "8667ba71-b85a-4004-af54-457a9734eed7"
    }
  },
  "timestamp": "2020-01-01 08:32"
}
```

**Extends:** [Common Event Format](#common-event-format)

| Field   | Type                                                  | Description         |
| ------- | ----------------------------------------------------- | ------------------- |
| `event` | `"player_leave"`                                      | Type of event       |
| `data`  | [Player Leave Data Object](#player-leave-data-object) | Event-specific data |

### Player Leave Data Object

| Field    | Type                            | Description        |
| -------- | ------------------------------- | ------------------ |
| `player` | [Player Object](#player-object) | Player information |

---

## Player Chat Event

**Example:**

```json
{
  "event": "player_chat",
  "data": {
    "player": {
      "name": "Steve",
      "uuid": "8667ba71-b85a-4004-af54-457a9734eed7"
    },
    "message": "Hello, world!"
  },
  "timestamp": "2020-01-01 08:33"
}
```

**Extends:** [Common Event Format](#common-event-format)

| Field   | Type                                                | Description         |
| ------- | --------------------------------------------------- | ------------------- |
| `event` | `"player_chat"`                                     | Type of event       |
| `data`  | [Player Chat Data Object](#player-chat-data-object) | Event-specific data |

### Player Chat Data Object

| Field     | Type                            | Description        |
| --------- | ------------------------------- | ------------------ |
| `player`  | [Player Object](#player-object) | Player information |
| `message` | string                          | Chat message       |

---

## Plugin Metadata Object

| Field     | Type   | Description    |
| --------- | ------ | -------------- |
| `name`    | string | Plugin name    |
| `version` | string | Plugin version |

---

## Player Object

| Field  | Type   | Description        |
| ------ | ------ | ------------------ |
| `name` | string | Player name        |
| `uuid` | string | Player UUID string |
