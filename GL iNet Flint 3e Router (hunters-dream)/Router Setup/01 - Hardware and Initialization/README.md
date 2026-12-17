# 01 - Hardware and Initialization

## Overview

The GL.iNet Flint 3E serves as the primary router for my homelab. Its purpose is to establish an independent private network while utilizing the apartment's existing wireless infrastructure for internet connectivity.

## Hardware

- **Device:** GL.iNet Flint 3E (GL-BE6500)
- **Hostname:** hunters-dream
- **Wireless Standard:** Wi-Fi 7
- **Firmware:** GL.iNet (OpenWrt-based)
- **Internet Connection:** Wireless (WISP)
- **Local Network:** Ethernet and Wi-Fi

## Initial Setup

The router was powered on and accessed through its web-based administration interface.

### Configuration

| Setting | Configuration |
|---|---|
| Hostname | `hunters-dream` |
| Network Mode | Router |
| Internet Connection | Repeater (WISP) |
| WAN IP Assignment | DHCP |
| LAN Address Range | `192.168.8.0/24` |
| DHCP Server | Enabled |
| NAT | Enabled |
| Wireless Bands | 2.4 GHz and 5 GHz |

## Initial Access

The router was accessed from a Windows machine using its default web administration address.

**Default Administration Address:**

`http://192.168.8.1:8080`

The administration interface provides access to network settings, wireless configuration, connected clients, firewall settings, and firmware management.

![GL.iNet Administration Panel](../Images/admin_panel.png)

## Network Environment

The apartment provides each unit with a wireless access point connected to a building-managed network. The upstream network utilizes the `10.50.x.x` private address range with a `/25` subnet mask.

The GL.iNet router operates independently using WISP mode, allowing homelab devices to communicate through a separate private network without requiring administrative access to the building's networking equipment.

![GL.iNet WAN Options](../Images/wan_options.png)

## Verification

The following checks were performed to verify the initial setup:

| Verification | Purpose |
|---|---|
| Administration panel | Verify access to router settings |
| WAN IP address | Verify upstream network connectivity |
| LAN IP address | Verify private network configuration |
| DHCP | Verify automatic IP address assignment |
| Internet connectivity | Verify external network access |

## What I Learned

- How to initialize and configure an OpenWrt-based router.
- How to access a router through its web administration interface.
- The difference between WAN and LAN interfaces.
- How WISP mode allows a router to utilize an existing wireless network.

