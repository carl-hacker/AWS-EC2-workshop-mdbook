# Keep the bot running

A foreground process may stop when the SSH session closes. GNU Screen creates a terminal session that can remain active when you disconnect.

On EC2, start a named session:

```bash
screen -S discord-bot
```

Inside the session, run:

```bash
cd ~/AWS-EC2-workshop-Discord-Bot
.venv/bin/python bot.py
```

Detach without stopping the bot: press Ctrl+A, release the keys, then press D.

List sessions and disconnect:

```bash
screen -ls
exit
```

Try `!ping` in Discord again. The bot should still respond, because its process runs on EC2 rather than on your laptop.

## Reconnect and stop

SSH back into the instance using the command from chapter 3, then run:

```bash
screen -r discord-bot
```

To stop the bot, press Ctrl+C. To end the screen session, run `exit`.

Screen is useful for a short lab but does not automatically restart the bot after a crash or instance reboot. For a longer-lived service, investigate systemd and logging. Do not leave workshop resources running without approval.
