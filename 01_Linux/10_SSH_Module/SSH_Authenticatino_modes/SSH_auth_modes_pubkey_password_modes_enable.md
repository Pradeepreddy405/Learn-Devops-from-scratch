# SSH Authentication Mechanisms

SSH supports two primary authentication methods:

## 1. Password Authentication

Controls whether users can log in using their Linux account password.

```bash
PasswordAuthentication yes   # Enable
PasswordAuthentication no    # Disable
```

## 2. Public Key Authentication

Controls whether users can authenticate using SSH public/private key pairs.

```bash
PubkeyAuthentication yes     # Enable
PubkeyAuthentication no      # Disable
```

- **Private Key:** Stored on the client machine.
- **Public Key:** Stored on the server in `~/.ssh/authorized_keys`.

## 3. Authentication Combinations

| Password Authentication | Public Key Authentication | Result |
|---|---|---|
| yes | yes | Both methods enabled |
| yes | no | Password only |
| no | yes | Public key only |
| no | no | Both methods disabled |

## 4. SSH Configuration File

Configuration file:

```bash
/etc/ssh/sshd_config
```

Edit configuration:

```bash
sudo vi /etc/ssh/sshd_config
```

Validate configuration:

```bash
sudo sshd -t
```

Reload SSH service:

```bash
sudo systemctl reload sshd
```

Check effective configuration:

```bash
sudo sshd -T | grep -E 'passwordauthentication|pubkeyauthentication'
```

**Best Practice:** For production EC2 instances, prefer public-key authentication and disable password authentication.

**Note:** Keep your existing SSH session open while testing a new connection to avoid accidental lockout.