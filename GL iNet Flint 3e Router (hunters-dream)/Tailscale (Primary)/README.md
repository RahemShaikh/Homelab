# Tailscale (Primary) Homelab Project

## Overview

This project documents how I configured **Tailscale** on my GL.iNet Flint 3e router to access my homelab while away from home.

I wanted to reach devices on my LAN using their local IP addresses, even if they don't run Tailscale. I configured the router as both a subnet router and an exit node so I could use these features independently.

This instance of Tailscale acts as my primary subnet router. 

## Objectives

- Link the Flint 3e to my private Tailscale network (tailnet).
- Advertise my home LAN without advertising the apartment complex's upstream network.
- Configure the Flint 3e as my primary exit node.
- Review connected devices and routing settings in the Tailscale admin console.
- Learn how to verify subnet routing and exit node routing separately.

**Network Overview:**

![Tailscale Network Topology](./Images/tailscale_topology.png)

### Network Configuration

| Component | Configuration |
|---|---|
| Router | GL.iNet Flint 3e running OpenWrt |
| Tailscale Machine Name | `hunters-dream` |
| Advertised LAN Subnet | `192.168.8.0/24` |
| Advertise WAN Subnets | Off |
| Run Exit Node | On |
| Custom Exit Node | Off |
| IP Masquerading | Off |

## Project Structure

The project is organized into separate sections documenting each stage of the setup.

```text
Tailscale (Primary)/
│
├── README.md
│
├── 01 - Exploring Options/
│   └── README.md
│
├── 02 - Setting Up Subnet and Exit Node/
│   └── README.md
│
├── 03 - Using Tailscale/
│   └── README.md
│
└── Images/
    └── ...
```

## Documentation

| Section | Description |
|---|---|
| [01 - Exploring Options](01%20-%20Exploring%20Options/README.md) | Comparing subnet routers and exit nodes and choosing which networks to advertise. |
| [02 - Setting Up Subnet and Exit Node](02%20-%20Setting%20Up%20Subnet%20and%20Exit%20Node/README.md) | Linking the router to my account, approving the LAN route, and allowing exit node routing. |
| [03 - Using Tailscale](03%20-%20Using%20Tailscale/README.md) | Reviewing connected devices and planning separate tests for LAN access and internet routing. |

## Technologies & Tools

- **Hardware:** GL.iNet Flint 3e
- **Router Operating System:** OpenWrt
- **VPN Software:** Tailscale
- **Networking:** IPv4, subnet routing, exit nodes
- **Administration:** GL.iNet web interface, Tailscale admin console

## What I Learned

- How a subnet router provides access to LAN devices that does not run Tailscale.
- How to advertise a route on the Flint 3e and approve it in the Tailscale admin console.
- Why I can reach my home LAN while continuing to use my current internet connection.
- How selecting an exit node on my PC changes the public IP address websites see.

## Future Improvements

- Explore more Tailscale Features on the web client.
- Measure the effect of routing traffic through my home connection on download speed and latency.
