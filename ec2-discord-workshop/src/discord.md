# Create a Discord application

1. Open the [Discord Developer Portal](https://discord.com/developers/applications).
2. Choose **New Application**, give it a name such as `EC2 Workshop Bot`, and create it.
3. Open the **Bot** page. If needed, create the bot user.
4. Under **Privileged Gateway Intents**, enable **Message Content Intent** and **Server Members Intent**. Save the changes. Presence Intent is not needed.
5. In the token section, use **Reset Token** if necessary and keep the generated token private. You will enter it on EC2 later. Resetting an existing token invalidates the old one.

## Install the bot in your server

Use the application's **Installation** settings or **OAuth2 URL Generator**, depending on the portal layout. Select Guild Install (server installation) and the `bot` scope. The `applications.commands` scope is optional for this workshop; the supplied bot uses text-prefix commands rather than slash commands.

Choose these bot permissions:

- View Channels
- Send Messages

Do not grant Administrator. Make sure the chosen test channel also permits the bot to view and send messages.

Open the generated installation URL, select your own test server and authorise the bot. You need the appropriate server management permissions.

## Checkpoint

The bot should appear in your server, typically offline until the Python program connects. Enabling gateway intents is distinct from granting server permissions: the former controls which events and data the bot receives, the latter controls what it can do in the server.
