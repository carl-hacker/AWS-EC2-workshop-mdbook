# Configure the bot token

A bot token is a credential, not an application ID or public key. The repository version inspected for this workshop uses a literal placeholder in `bot.run(...)`; creating a `.env` file alone will not make it read that file.

## 1. Teach the bot to read its environment

From the repository directory, open the program:

```bash
nano bot.py
```

Add these imports near the top (if not already present):

```python
import os
from dotenv import load_dotenv
```

Replace the final `bot.run('YOUR_TOKEN_HERE')` line with:

```python
load_dotenv()
token = os.getenv('DISCORD_BOT_TOKEN')
if not token:
    raise RuntimeError('DISCORD_BOT_TOKEN is missing')
bot.run(token)
```

Keep the existing commands and intent settings unchanged. Save with Ctrl+O, Enter, then Ctrl+X.

## 2. Exclude secrets from Git

```bash
printf '\n.env\n.venv/\n__pycache__/\n' >> .gitignore
```

## 3. Enter the token privately

Run these Bash commands in the project directory. The token will not appear on screen as you paste or type it, nor be written as a literal into shell history.

```bash
umask 077
read -rsp 'Discord bot token: ' DISCORD_BOT_TOKEN
printf '\n'
printf 'DISCORD_BOT_TOKEN=%s\n' "$DISCORD_BOT_TOKEN" > .env
unset DISCORD_BOT_TOKEN
chmod 600 .env
```

Check the file exists without printing its contents:

```bash
ls -l .env
git check-ignore .env
```

The `.env` file is still plaintext on disk, so protect the instance and never commit the file. If a token is exposed, reset it in the Developer Portal immediately and update the file. Never paste a token into chat or screenshots.
