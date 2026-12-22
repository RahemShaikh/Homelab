# 01 - Installation and Verification

## Overview

Install Tailscale on my Raspberry Pi 3B+ and verify that `firelink` appears on the same tailnet as my primary subnet router, `hunters-dream`.

## Tailscale Installation

I connected to the Raspberry Pi through SSH and used the official Tailscale installation script.

**Command:**

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

The command downloads the installation script with `curl` and runs it using `sh` to install Tailscale on Raspberry Pi OS.

## Account Authentication

After installation, I ran the following command to connect the Pi to my tailnet.

```bash
sudo tailscale up
```

The terminal displayed a login link. I opened it in a browser and authorized the Raspberry Pi using my existing Tailscale account. The terminal then displayed `Success.`

![Tailscale login prompt and successful authentication on firelink](../Images/setup.png)

## Verification

### Tailscale Admin Console

I opened **Network -> Machines** in the [Tailscale admin console](https://login.tailscale.com/admin/machines) and confirmed that the Pi was connected.

| Setting | Value |
|---|---|
| Machine Name | `firelink` |
| Operating System | Linux |
| Tailscale Version | `1.106.6-1` |
| Last Seen | Connected |

![Connected Raspberry Pi highlighted in the Machines list](../Images/tailscale_confirmation.png)

### Command Line

I also checked the connection directly on the Raspberry Pi.

```bash
tailscale ip
tailscale status
```

| Command | Purpose |
|---|---|
| `tailscale ip` | Display the Pi's Tailscale IPv4 and IPv6 addresses |
| `tailscale status` | List the local machine, visible peers, and connection details |

![Terminal output showing firelink and its Tailscale peers](../Images/tailscale_confirmation_cli.png)

### Health Check

The terminal displayed the following message after login and again when I checked the status.

```text
Some peers are advertising routes but --accept-routes is false
```

This means the Pi isn't using subnet routes advertised by other devices. Since `firelink` already connects directly to my home LAN, it doesn't need to reach that same network through `hunters-dream`. It can still advertise its own route.

## What I Learned

- How to install and authenticate Tailscale from an SSH session.
- How to identify the Pi's Tailscale addresses and check its connection.
- The difference between accepting another device's routes and advertising my own.
