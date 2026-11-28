# Launch an EC2 instance

EC2 provides virtual machines in AWS. An Amazon Machine Image (AMI) determines the initial operating system; the instance type determines compute and memory capacity.

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/) and open **EC2**. Select the region agreed with your instructor.
2. Choose **Launch instances** and name your instance `discord-bot-workshop`.
3. Select **Amazon Linux 2023** (64-bit x86).
4. Choose a small allowed instance type, for example `t3.micro` if available and approved. Verify the displayed pricing and your account's credit or lab eligibility. Do not assume it is free.
5. Create or select an SSH key pair. For a new key pair, use RSA and `.pem` for OpenSSH. Save the private key securely; AWS does not let you download that private key again.
6. Under network settings, use a lab-approved public subnet with internet access and a public IPv4 address for this SSH-based exercise. Create a security group allowing SSH (TCP 22) from **My IP** only, or the instructor-approved source. Keep outbound internet connectivity available for package installation and Discord.
7. Keep a small default root volume unless your lab requires otherwise. Confirm the root volume will be deleted on termination.
8. Review the settings and launch the instance.

Wait for the instance state to become **Running** and status checks to pass. Select the instance and note its public IPv4 address or public DNS name.

## Checkpoint

You have a Linux virtual machine running in AWS. You do not need inbound ports 80, 443 or any custom bot port. A security group is a virtual firewall; inbound and outbound rules are separate.
