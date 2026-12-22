# 02 - Subnet Router

## Overview

Configure `firelink` to advertise the same LAN subnet as `hunters-dream`. If either device loses its Tailscale connection, the other can provide a route to my LAN.

## Network Configuration

| Setting | Configuration |
|---|---|
| Subnet Routers | `hunters-dream`, `firelink` |
| LAN Subnet | `192.168.8.0/24` |
| Subnet Mask | `255.255.255.0` |
| Accept Routes on the Pi | Disabled |

I use *primary* and *secondary* to describe the roles I planned for these devices. The names don't force Tailscale to prefer one router. Both devices need to advertise the same prefix and have their routes approved.

## IPv4 Forwarding

The Pi needs to forward packets between Tailscale and my LAN. I can check the current Linux setting with the following command.

```bash
sysctl net.ipv4.ip_forward
```

A value of `1` means IPv4 forwarding is enabled, otherwise a value of `0` means it is disabled.

Since, mine was disabled initially, I had to run the command:

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
```

![IPv4 Forwading](../Images/ipv4_forwarding.png)

## Advertising the LAN Subnet

**Command:**

```bash
sudo tailscale set --advertise-routes=192.168.8.0/24
```

This tells Tailscale that `firelink` can route traffic to my home network. The `/24` matches the route advertised by the Flint 3e.

## Route Approval

![Route Approval](../Images/route_approval.png)

### Testing Failover

This Test was conducted with Tailscale disabled on the Flint 3e.

| Tailscale Connected Over 5G | Remote Router Access |
| :---: | :---: |
| <img src="../Images/vpn_connection.png" width="250" /> | <img src="../Images/verification.png" width="250" /> |

## What I Learned

- Why Linux needs IPv4 forwarding to route traffic between interfaces.
- How advertising a subnet on the Pi and approving it in the admin console work together.

