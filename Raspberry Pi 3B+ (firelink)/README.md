# Change Log

| Date | Change |
|---|---|
| November 13, 2026 | Changed the device hostname from `pihole` to `firelink`. |
| November 13, 2026 | Reinstalled Raspberry Pi OS Lite (due to corruption). |
| December 13, 2026 | Resolved SSH host key conflict following OS reinstallation.. |

# Troubleshooting

## SSH Host Key Conflict

After reflashing Raspberry Pi OS Lite, attempting to connect through SSH resulted in the following error:

![Login Error](./Images/ssh_problem.png)

### Cause

Reinstalling the operating system generated a new SSH host key. The Windows client still stored the previous host key in its `known_hosts` file, causing a mismatch.

### Resolution

After verifying the identity of the Raspberry Pi, the previous host key was removed using:

```bash
ssh-keygen -R firelink
```

The SSH connection was then reestablished:

```bash
ssh homelab@firelink
```

After verifying and accepting the new host fingerprint, SSH access was successfully restored.
