# Config

Edit the `yadokari_hooks.conf` file generated in the server's `config` folder to specify the URL for Webhook notifications and configure which events to notify.

## Config Fields

| Field   | Type               | Description                          |
| ------- | ------------------ | ------------------------------------ |
| `hooks` | array<Hook Object> | List of webhook hook configurations. |

### Hook Object

| Field             | Type                   | Description                                                         |
| ----------------- | ---------------------- | ------------------------------------------------------------------- |
| `url`             | string                 | The Webhook URL to send notifications to.                           |
| `on-server-start` | On Server Start Object | Configuration for notifications when the server starts.             |
| `on-server-stop`  | On Server Stop Object  | Configuration for notifications when the server stops.              |
| `on-player-join`  | On Player Join Object  | Configuration for notifications when a player joins.                |
| `on-player-leave` | On Player Leave Object | Configuration for notifications when a player leaves.               |
| `on-player-chat`  | On Player Chat Object  | Configuration for notifications when a player sends a chat message. |
| `format`          | "generic" \| "discord" | Output format for the notification payload.                         |

### On Server Start Object

| Field     | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| `enabled` | true | Whether to enable notifications for this event. |

### On Server Stop Object

| Field     | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| `enabled` | true | Whether to enable notifications for this event. |

### On Player Join Object

| Field     | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| `enabled` | true | Whether to enable notifications for this event. |

### On Player Leave Object

| Field     | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| `enabled` | true | Whether to enable notifications for this event. |

### On Player Chat Object

| Field     | Type | Description                                     |
| --------- | ---- | ----------------------------------------------- |
| `enabled` | true | Whether to enable notifications for this event. |
