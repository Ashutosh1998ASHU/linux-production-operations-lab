# Assignment 01 – Commands Reference

Commands used to configure and verify the production-ready Ubuntu EC2 server.

## 1. System Updates

```bash
sudo apt update
sudo apt upgrade -y

# Check whether a reboot is required
test -f /var/run/reboot-required && echo "Reboot required" || echo "No reboot required"

# Reboot if required
sudo reboot
```

## 2. Hostname and Timezone

```bash
sudo hostnamectl set-hostname prod-web-01
sudo timedatectl set-timezone Asia/Kolkata

hostnamectl
timedatectl
```

## 3. User and Sudo Configuration

```bash
sudo adduser devops
sudo usermod -aG sudo devops
groups devops
```

Create a dedicated sudoers configuration:

```bash
sudo visudo -f /etc/sudoers.d/devops
```

Add:

```text
devops ALL=(ALL:ALL) NOPASSWD: ALL
```

Verify:

```bash
sudo -l -U devops
sudo whoami
```

## 4. SSH Key-Based Authentication

Copy the existing public key authorization:

```bash
sudo mkdir -p /home/devops/.ssh

sudo cp /home/ubuntu/.ssh/authorized_keys \
/home/devops/.ssh/authorized_keys

sudo chown -R devops:devops /home/devops/.ssh

sudo chmod 700 /home/devops/.ssh
sudo chmod 600 /home/devops/.ssh/authorized_keys
```

Create a separate MobaXterm session using:

- Username: `devops`
- Host: EC2 Elastic IP
- Authentication: Existing `.pem` private key

Verify:

```bash
whoami
sudo whoami
```

## 5. Login Banner

```bash
sudo vim /etc/motd
```

Add:

```text
Authorized access only - prod-web-01 - all activity is logged.
```

Save using `Esc`, `:wq`, and reconnect to verify.

## 6. Application Directories

```bash
sudo mkdir -p /opt/app/releases /opt/app/shared /opt/app/logs

sudo chown -R devops:devops /opt/app

ls -l /opt/app
```

## 7. Important Linux Locations

```bash
# SSH server configuration
ls /etc/ssh/sshd_config

# System logs
ls /var/log | head

# Local user database
tail -3 /etc/passwd
```

## 8. Server Information Report

Define the destination:

```bash
F=/opt/app/shared/server-info.txt
```

Collect system information:

```bash
hostname > $F
grep PRETTY_NAME /etc/os-release >> $F
uname -r >> $F
nproc >> $F
free -h >> $F
df -h / >> $F
hostname -I >> $F
```

Inspect the report:

```bash
cat $F
```

**Redirection:**
- `>` creates or overwrites a file.
- `>>` appends output to an existing file.

## 9. EC2 Stop/Start Verification

Performed through AWS Console:

1. Stop the EC2 instance.
2. Leave Skip OS shutdown unchecked.
3. Wait for the Stopped state.
4. Start the instance.
5. Reconnect through the saved `devops` SSH session.

Verify:

```bash
hostname
timedatectl
whoami
sudo whoami

ls -l /opt/app
cat /opt/app/shared/server-info.txt
```

Also verify the Elastic IP association in the EC2 Console.