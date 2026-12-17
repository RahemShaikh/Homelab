# 02 - WISP and Upstream Connectivity

## Overview

The apartment provides building managed internet through a dedicated AP within each unit. Since administrative access to the upstream router is unavailable, WISP (Wireless Internet Service Provider) mode was used to establish internet connectivity for the homelab.

This allows the router to utilize an existing wireless network as its WAN connection while maintaining an independent LAN.

## Network Limitations

The apartment's networking infrastructure presented several limitations:

- No administrative access to the upstream router.
- Inactive Ethernet wall ports.
- No control over upstream DHCP assignments.
- Limited control over firewall and routing configurations.

WISP mode was the best solution to work around these limitations.

![WISP WiFi Selection](../Images/joining_network.png)

## Network Topology

```text
Internet
    |
Building Network
    |
Apartment Access Point
    |
    | Wireless (WISP)
    |
GL.iNet Flint 3E
    |
    | Private LAN
    |
    +-- Gaming PC
    +-- Proxmox Server
    +-- Raspberry Pi
    +-- NAS
    +-- Other Wireless Devices
```

## WISP Configuration

The Repeater feature within the router's admin panel was used to connect to the apartment's AP.

### Configuration

| Setting | Configuration |
|---|---|
| Operating Mode | Router |
| WAN Connection | Repeater (WISP) |
| WAN IP Assignment | DHCP |
| Upstream Network | `10.50.x.x` |
| Upstream Subnet Mask | `/25` |
| Local Network | `192.168.8.x` |
| Local Subnet Mask | `/24` |
| NAT | Enabled |


![WISP Configuration](../Images/network_mode.png)

## Network Isolation

The apartment network and the homelab network operate on separate private subnets.

The router receives an upstream IP address through DHCP while assigning its own IP addresses to locally connected devices.

This configuration provides:

- Independent DHCP management.
- Control over local IP address assignments.
- Local communication between homelab devices.
- Separation from the building's broadcast domain.
- Reduced risk of IP address conflicts.

## Double NAT

Because the apartment uses a private upstream IP address range, additional NAT is expected to occur upstream of the router.

This may result in double NAT, which can introduce limitations when hosting publicly accessible services or configuring inbound port forwarding.

Tailscale can be used to remotely access homelab services without requiring upstream port forwarding.

## Verification

The following commands were used to verify connectivity:

| Command | Purpose |
|---|---|
| `ipconfig /all` | Verify local IP address and default gateway |
| `ping 192.168.8.1` | Verify connectivity to the local router |
| `ping 8.8.8.8` | Verify external IP connectivity |
| `nslookup google.com` | Verify DNS resolution |
| `tracert 8.8.8.8` | Examine the upstream routing path |

## What I Learned

- How WISP mode provides wireless WAN connectivity.
- How a router can function as both a wireless client and an access point.
- How NAT translates traffic between separate networks.
- How independent DHCP servers operate across separate broadcast domains.
- How subnet separation prevents overlapping address ranges.
- The limitations of double NAT for externally accessible services.
