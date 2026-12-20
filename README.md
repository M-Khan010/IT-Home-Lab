# IT Home Lab: Cisco Packet Tracer DHCP, DNS and Routing

## Summary
A routed network built in Cisco Packet Tracer with a router, two switches, a server, PCs and laptops on two separate networks (192.168.10.x and 192.168.20.x).

## What I built
- Configured the router interfaces, DHCP pools and default gateways through the command line.
- Switched client devices from static addressing to DHCP.
- Set up a DNS server and web service, with an intranet.local record and a DNS record for every device on the network.
- Tested connectivity across both networks, including pinging by device name.

## Evidence
**1. Network topology**
![Network topology](<DHCP Topology.png>)
<img src="DHCP%20Topology.png" width="400">

**2. DHCP Settings(address, subnet mask, default gateway and DNS server)**
![IP settings](<IP Config.png>)

**3. Web test: intranet.local opens the Cisco Packet Tracer welcome page**
![Web test](<Web Test.png>) 

**4. Ping across networks**
![Ping Test](<Ping Test.png>)

## Problem and fix
Pinging across the two networks failed at first because the default gateways were missing. I added a gateway to each DHCP pool, renewed the addresses and retested. The first ping lost a packet while ARP resolved the addresses, and the second was clean.

## What I learned
How DHCP, default gateways and DNS work together, and how to work through a fault step by step. DNS lets devices be reached by name instead of by IP address, which makes a network much easier to manage and troubleshoot.

The Packet Tracer file is included in this repository.
