# For Discord Usage

This document explains how to configure yadokari-hooks to send webhook events to Discord using the optimized Discord format.

## Overview

yadokari-hooks supports sending events in a format tailored for Discord webhooks. By setting the format to `discord` in your configuration, messages will be sent as Discord embeds, providing rich formatting, colors, and player icons.

## How to Enable Discord Format

1. **Obtain a Discord Webhook URL:**
	- In your Discord server, go to the channel settings.
	- Navigate to **Integrations** > **Webhooks** and create a new webhook.
	- Copy the webhook URL.

2. **Configure yadokari-hooks:**
	- Open your configuration file (e.g., `config.conf`).
	- Add or update a webhook entry with the copied URL and set the format to `discord`.

	```hocon
	hooks = [
		{
			url = "YOUR_DISCORD_WEBHOOK_URL"
			format = "discord"
		}
	]
	```

## Example Output

With the Discord format enabled, events such as server start, player join, and chat messages will be sent as Discord embed objects, making them visually appealing and easy to read.

---

For more information, refer to the API documentation and configuration guide.
