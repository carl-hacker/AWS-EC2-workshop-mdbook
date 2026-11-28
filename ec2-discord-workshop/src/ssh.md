# Connect with SSH

SSH (Secure Shell) provides a remote terminal on the instance. The key pair authenticates you without sending the private key to the server.

Open a terminal on your laptop. Navigate to the folder containing your downloaded key. On Linux, macOS or Git Bash, restrict permissions:

```bash
chmod 400 workshop-key.pem
```

On Windows PowerShell, use OpenSSH and ensure the key is accessible only to your user if SSH rejects its permissions. Alternatively use Git Bash or the instructor-approved connection method.

Replace the example filename and address with your own values:

```bash
ssh -i workshop-key.pem ec2-user@YOUR_PUBLIC_IPV4
```

The username `ec2-user` is the default for Amazon Linux. On first connection, verify the host fingerprint with your instructor or trusted instance information before accepting it.

Once connected, run:

```bash
whoami
hostname
cat /etc/os-release
```

You should see `ec2-user` and Amazon Linux 2023 information.

From the next chapter onwards, commands are run inside this remote shell unless stated otherwise.
