# AWS EC2 Workshop: Host a Discord Bot

Welcome! In this hands-on workshop, you will deploy a small Python application to an Amazon Elastic Compute Cloud (EC2) virtual machine and interact with it through Discord.

**Suggested duration:** 45–60 minutes. No previous EC2 experience is required.

## Learning outcomes

- Explain what an EC2 instance is and how it runs an application independently of your laptop.
- Launch a Linux instance and connect using SSH.
- Install Python dependencies and retrieve source code with Git.
- Keep credentials separate from application code.
- Run, test and maintain a simple cloud-hosted application.
- Remove resources to avoid continuing charges.

## Before you start

You need an authorised AWS account or workshop lab environment, permission to launch EC2 instances, a Discord account and a test server you have permission to manage, plus a terminal with an SSH client. Use instructor-provided accounts where appropriate; do not bypass account eligibility requirements. Confirm the workshop spending limit before launching resources. EC2, storage and public IPv4 addresses can incur charges.

## What we are building

```text
Your laptop ── SSH (TCP 22) ──> EC2 instance
                               Python / discord.py
                                      │
                             Outbound TLS connection
                                      │
                                      v
                               Discord Gateway
                                      │
                               Your test server
```

The instance runs the bot; Discord delivers events and messages over the connection initiated by the bot. No public web server or inbound HTTP port is needed.

The [workshop bot repository](https://github.com/carl-hacker/AWS-EC2-workshop-Discord-Bot) provides `bot.py`. We will use it rather than writing the bot from scratch.

> **Workshop rule:** Never share a bot token, SSH private key or AWS credential. Use a separate test server and avoid posting real personal information in it.
