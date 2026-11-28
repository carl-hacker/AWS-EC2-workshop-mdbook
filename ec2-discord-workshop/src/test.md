# Run and test the bot

Start the program in the foreground so you can see its output:

```bash
cd ~/AWS-EC2-workshop-Discord-Bot
.venv/bin/python bot.py
```

Expected output includes a message similar to `EC2 Workshop Bot has connected to Discord!`.

Open your Discord test server. Send these as ordinary messages in a channel the bot can access:

| Message | Expected response |
| --- | --- |
| `!ping` | `Pong! Latency: 42ms` (the number varies) |
| `!echo Hello from AWS EC2!` | `Hello from AWS EC2!` |
| `!help` | The default command help |

To test the welcome event, ask a consenting workshop participant to join the test server if appropriate. Ensure the server has a system messages channel and the bot can send messages there.

## What happened?

Discord sent a message event over the bot's existing gateway connection. The Python command framework matched the `!` prefix, called the appropriate function and sent a reply via Discord's API. `bot.latency` reflects gateway heartbeat latency, not the full time for your command to round-trip.

The echo command is for a controlled test server only; a production bot should restrict unwanted mentions and add appropriate moderation controls.

## Checkpoint

Your bot responds even though the Python process runs on a remote machine. Press Ctrl+C in the EC2 terminal to stop this foreground process before proceeding.
