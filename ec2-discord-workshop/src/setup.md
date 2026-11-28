# Install dependencies and clone the bot

Amazon Linux 2023 uses DNF to manage operating-system packages. Run the following on EC2:

```bash
sudo dnf upgrade -y
sudo dnf install -y python3 python3-pip git screen nano
```

Confirm the tools are available:

```bash
python3 --version
git --version
```

## Retrieve the workshop code

```bash
cd ~
git clone https://github.com/carl-hacker/AWS-EC2-workshop-Discord-Bot.git
cd AWS-EC2-workshop-Discord-Bot
ls -la
```

The repository contains `bot.py`. It already enables the two gateway intents we need. It defines an online notification, a member-join event and the `!ping` and `!echo` commands.

## Create a Python virtual environment

A virtual environment keeps dependencies separate from system Python.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install discord.py python-dotenv
```

Verify installation:

```bash
python -m pip show discord.py python-dotenv
```

The shell prompt may now begin with `(.venv)`. If you reconnect later, activate it again from the repository directory, or invoke `.venv/bin/python` directly.
