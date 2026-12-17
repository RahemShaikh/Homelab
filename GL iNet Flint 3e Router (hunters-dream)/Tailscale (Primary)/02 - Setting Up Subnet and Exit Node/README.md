# 02 - Setting Up Subnet and Exit Node

## Overview

Connect the Flint 3e to my tailnet and configure it to advertise my LAN and serve as an exit node.

## Binding the Router

After enabling Tailscale in the router's administration interface, I used **The Device Bind Link** to sign in and link the router to my Tailscale account.

Once the router was linked, the **Bind Account** field displayed my account and **Router Virtual IP** displayed the router's Tailscale address.

![Tailscale account bound to the Flint 3e](../Images/binding_tailscale.png)

## Subnet Route Configuration

In the Tailscale admin console, I opened **Network -> Machines** and located the router under its machine name, `hunters-dream`.

I opened **Edit subnet routes** and selected the LAN subnet advertised by the router.

| Setting | Configuration |
|---|---|
| Machine | `hunters-dream` |
| Advertised Subnet | `192.168.8.0/24` |
| Subnet Mask | `255.255.255.0` |

![LAN subnet selected for approval](../Images/subnet.png)

Selecting **Save** approves the route. This allows authorized devices on my tailnet to reach the LAN through `hunters-dream`.

## Exit Node Configuration

For the same machine, I opened **Edit exit node settings** and selected **Allow exit node routing for hunters-dream**.

![Exit node routing selected for hunters-dream](../Images/exit-node.png)

After saving this setting, I can select `hunters-dream` as the exit node on any authorized client that I want to use my home internet connection.

### Key Expiry

The admin console displayed a warning that key expiry was enabled. If the router's key expires, traffic routed through it may be interrupted until I reauthenticate the router.

## What I Learned

- How to link the Flint 3e to my Tailscale account.
- How to approve a LAN subnet advertised by the router.
- Why exit node routing requires a separate approval.
- How key expiry can affect remote access to my homelab.
