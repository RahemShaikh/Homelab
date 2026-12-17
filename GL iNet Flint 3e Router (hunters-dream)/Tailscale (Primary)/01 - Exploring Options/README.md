# 01 - Exploring Options

## Overview

Explore the Tailscale settings on my GL.iNet Flint 3e router and decide how I want to access my homelab while away from home.

I wanted to reach devices on my LAN using their local IP addresses. I also wanted the option to browse the internet through my home connection.

## Subnet Router

My private Tailscale network is called a **tailnet**. Devices running Tailscale can communicate with each other using their Tailscale addresses, as long as my access rules allow it.

Some devices on my LAN don't need to run Tailscale. By using the Flint 3e as a [subnet router](https://tailscale.com/docs/features/subnet-routers), I can reach those devices through the router using their existing addresses on the `192.168.8.0/24` network.

## Exit Node

An [exit node](https://tailscale.com/docs/features/exit-nodes) gives me the option to route internet traffic through another device on my tailnet.

For example, if I select my home router as the exit node while using public Wi-Fi, Tailscale encrypts the traffic between my Windows PC and the router. Websites then see the public IP address of my home internet connection.

## Router Configuration

I reviewed the following options in the router's Tailscale settings.

| Setting | Configuration | Purpose |
|---|---|---|
| Custom Exit Node | Off | Use the router's own internet connection |
| Run Exit Node | On | Make the Flint 3e available as my primary exit node |
| Advertise WAN Subnets | Off | Keep the apartment complex's upstream network out of the advertised routes |
| Advertise LAN Subnets | On | Advertise my home network to the tailnet |
| IP Masquerading | Off | Leave the router's source address translation option disabled |


![Tailscale options on the Flint 3e](../Images/router_options.png)

## What I Learned

- How a subnet router lets me reach LAN devices that aren't running Tailscale.
- Why I can access my homelab without routing all of my internet traffic through it.
- The difference between using another device as an exit node and offering my router as one.
