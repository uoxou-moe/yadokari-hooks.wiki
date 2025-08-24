# API

## Common Event Format

| Field       | Type     | Description       |
| ----------- | -------- | ----------------- |
| `event`     | string   | Type of event     |
| `timestamp` | datetime | Event timestamp   |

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
	"data": {
	},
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

