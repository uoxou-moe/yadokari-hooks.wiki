# Config

Edit the `yadokari_hooks.conf` file generated in the server's `config` folder to specify the URL for Webhook notifications and configure which events to notify.

## Quick Example

```hocon
hooks=[
	{
		url="https://example.com/webhooks",
		on-player-chat={
			enabled: false
		}
	},
	{
		url="https://discord.com/api/webhooks/xxx",
		format="discord"
	}
]
```

## Config Fields

| Field   | Type                               | Description                          |
| ------- | ---------------------------------- | ------------------------------------ |
| `hooks` | array<[Hook Object](#hook-object)> | List of webhook hook configurations. |

### Hook Object

| Field             | Type                                              | Description                                                         |
| ----------------- | ------------------------------------------------- | ------------------------------------------------------------------- |
| `url`             | string                                            | The Webhook URL to send notifications to.                           |
| `on-server-start` | [On Server Start Object](#on-server-start-object) | Configuration for notifications when the server starts.             |
| `on-server-stop`  | [On Server Stop Object](#on-server-stop-object)   | Configuration for notifications when the server stops.              |
| `on-player-join`  | [On Player Join Object](#on-player-join-object)   | Configuration for notifications when a player joins.                |
| `on-player-leave` | [On Player Leave Object](#on-player-leave-object) | Configuration for notifications when a player leaves.               |
| `on-player-chat`  | [On Player Chat Object](#on-player-chat-object)   | Configuration for notifications when a player sends a chat message. |
| `format`          | `"generic"` \| `"discord"`                        | Output format for the notification payload.                         |

### On Server Start Object

| Field     | Type    | Description                                     |
| --------- | ------- | ----------------------------------------------- |
| `enabled` | boolean | Whether to enable notifications for this event. |

### On Server Stop Object

| Field     | Type    | Description                                     |
| --------- | ------- | ----------------------------------------------- |
| `enabled` | boolean | Whether to enable notifications for this event. |

### On Player Join Object

| Field     | Type    | Description                                     |
| --------- | ------- | ----------------------------------------------- |
| `enabled` | boolean | Whether to enable notifications for this event. |

### On Player Leave Object

| Field     | Type    | Description                                     |
| --------- | ------- | ----------------------------------------------- |
| `enabled` | boolean | Whether to enable notifications for this event. |

### On Player Chat Object

| Field     | Type    | Description                                     |
| --------- | ------- | ----------------------------------------------- |
| `enabled` | boolean | Whether to enable notifications for this event. |
