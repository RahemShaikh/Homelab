# 03 - Using Tailscale

## Overview

Use the Tailscale admin console to identify the devices on my tailnet and review the routing options available on my home router.

## Machines

| Machine | Operating System | Tailscale Version | Last Seen |
|---|---|---|---|
| `hunters-dream` | OpenWrt | `1.92.5-1` | Connected |
| `raven` | Windows 11 | `1.106.6-1` | Connected |

![Tailscale Machines page showing hunters-dream and raven](../Images/tailscale_ui.png)

The router had two labels below its machine name.

- **Subnets** identifies the router as advertising a subnet route. In my setup, this is `192.168.8.0/24`.
- **Exit Node** identifies the router as offering to route internet traffic for other devices.

The **Connected** status tells me both devices were online. In this case, my pc name `raven` was the first device I connected to this Tailnet. 

## Verification

| Tailscale Connected Over 5G | Remote Router Access |
| :---: | :---: |
| <img src="../Images/vpn_connected.png" width="250" /> | <img src="../Images/router_test.png" width="250" /> |

The iPhone was disconnected from the local Wi-Fi network and connected to Tailscale over 5G. Successful access to the router's administration interface confirmed that subnet routing was functioning correctly.

## What I Learned

- Where to find each device's Tailscale version and connection status.
- Tailscale virtual IP and Subnetted IP are interchangable 
- Tailscale can also point to my pihole DNS