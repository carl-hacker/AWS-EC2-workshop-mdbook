# Troubleshooting

Work through one problem at a time. Read the terminal output before changing settings.

| Symptom | What to check |
| --- | --- |
| SSH times out | Instance is running, public IP is correct, route to internet exists, and SSH security group allows your current IP. |
| SSH permission denied | Correct private key, key permissions and `ec2-user` username. |
| `ModuleNotFoundError` | Use `.venv/bin/python` and install packages inside that virtual environment. |
| Token missing | Ensure `.env` is in the repository and the code calls `load_dotenv()`. |
| `LoginFailure` | Use the current bot token, not the client ID or public key. |
| `PrivilegedIntentsRequired` | Enable both required intents in the Developer Portal and restart. |
| Bot online but silent | Check Message Content Intent in the portal and code, `!` prefix, channel permissions and terminal errors. |
| Welcome message absent | Enable Server Members Intent and configure a system messages channel. |
| Duplicate replies | Stop extra bot processes and use only one session for this token. |
| Screen session not found | Run `screen -ls`; the bot may have exited or the instance restarted. |

Useful diagnostics on EC2:

```bash
pwd
ls -la
.venv/bin/python -m pip show discord.py
screen -ls
pgrep -af 'python.*bot.py'
```

These commands do not need to display the token. If asking for help, share the relevant error with any credentials removed.
