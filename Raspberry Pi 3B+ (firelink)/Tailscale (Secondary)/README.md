# Tailscale Homelab Project - Secondary Subnet Router

## Overview

I installed **Tailscale** on my Raspberry Pi 3B+ (`firelink`) to give remote devices a second way to reach my home network.

My GL.iNet Flint 3e (`hunters-dream`) already advertises `192.168.8.0/24` to my tailnet. The goal is to keep LAN services accessible through the Pi if Tailscale stops running on the Flint 3e.

## Objectives

- Install Tailscale on the Raspberry Pi and connect it to my existing tailnet.
- Verify the connection through the admin console and Linux terminal.
- Advertise the same LAN subnet from both devices.
- Test access to a LAN service while one subnet router is offline.

**Network Overview:**

![Tailscale Network Topology](Images/tailscale-topology.png)

### Network Configuration

| Component | Configuration |
|---|---|
| Primary Subnet Router | GL.iNet Flint 3e (`hunters-dream`) |
| Secondary Subnet Router | Raspberry Pi 3B+ (`firelink`) |
| Operating System | Raspberry Pi OS Lite |
| LAN Subnet | `192.168.8.0/24` |
| Exit Node | `hunters-dream` |

## Project Structure

The project is organized into separate sections documenting each stage of the setup.

```text
Tailscale (Secondary)/
│
├── README.md
│
├── 01 - Installation and Verification/
│   └── README.md
│
├── 02 - Subnet Router/
│   └── README.md
│
└── Images/
    └── ...
```

## Documentation

| Section | Description |
|---|---|
| [01 - Installation and Verification](01%20-%20Installation%20and%20Verification/README.md) | Installing Tailscale, authenticating the Pi, and checking its connection. |
| [02 - Subnet Router](02%20-%20Subnet%20Router/README.md) | Checking IPv4 forwarding, advertising the LAN subnet, approving the route, and testing failover. |

The [primary Tailscale project](../../GL%20iNet%20Flint%203e%20Router%20%28hunters-dream%29/Tailscale%20%28Primary%29/README.md) covers the Flint 3e's subnet router and exit node configuration.

## Technologies & Tools

- **Hardware:** Raspberry Pi 3B+
- **Operating System:** Raspberry Pi OS Lite
- **VPN Software:** Tailscale
- **Networking:** IPv4 forwarding, subnet routing, failover
- **Administration:** SSH, Tailscale CLI, Tailscale admin console

## What I Learned

- How to compare the local Tailscale status with the Machines page.
- Why both subnet routers need to advertise the same network prefix for failover.
- How a shared internet connection limits what a second subnet router can protect against.

## Future Improvements

- Measure how long it takes to regain access to a LAN service during failover.
- Repeat the test after rebooting the Pi to verify that its settings persist.
