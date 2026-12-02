# Multi-Site Network — VLANs, Routing & Telnet Management

A complete, fully working network built in **Cisco Packet Tracer**: two LAN sites interconnected through routers, with **VLAN segmentation** on the switches and **Telnet remote management** enabled — every switch and PC in the network can be reached and pinged end to end.

![Topology](images/topology.png)

## Design Overview

The topology models two separate LANs joined by a routed WAN link:

- **Site A (left)** — three Catalyst 3650-24PS switches (SW1, SW2, SW3) serve PC1–PC5. Two legacy hubs (Hub1, Hub2) extend a couple of segments, as still found in older installations.
- **Routed link** — Site A's SW1 connects to router **R1** (PT8200), which links across to router **R2** (PT8200) at the second site. The routers forward traffic between the two sites' networks.
- **Site B (right)** — two Catalyst 3650-24PS switches (SW4, SW5) plus Hub3 serve PC6–PC10.

## Key Features

### VLANs
Traffic on the switches is segmented with **VLANs**, keeping different groups of hosts in separate broadcast domains on the same physical switching hardware.

### Telnet remote management
All switches have **Telnet enabled on their VTY lines**, so each switch can be administered remotely over the network — no console cable needed. From any PC you can Telnet into a switch's management address and configure or troubleshoot it, exactly as done in real network operations.

### Full end-to-end connectivity
The network is complete and verified: **any PC can ping any other PC or switch** across both sites, including across the R1–R2 routed link.

## Device Inventory

| Device | Model / Type | Qty | Role |
|---|---|---|---|
| Switches | Cisco Catalyst 3650-24PS (SW1–SW5) | 5 | Access/distribution switching, VLANs, Telnet management |
| Routers | PT8200 (R1, R2) | 2 | Inter-site routing |
| Hubs | Hub-PT (Hub1, Hub2, Hub3) | 3 | Legacy segment extension |
| PCs | PC-PT (PC1–PC10) | 10 | End hosts across both sites |

## Technologies & Concepts Practised

- Multi-site LAN design and inter-site routing
- VLAN segmentation on Cisco Catalyst switches
- Remote device management via Telnet (VTY lines)
- End-to-end connectivity testing (ping across routed networks)
- Mixed switch/hub topologies

## Files

- `multi-site-network.pkt` — the Packet Tracer project file (open with Cisco Packet Tracer)
- `images/` — topology screenshot

---
*Built as a hands-on networking lab to practise VLANs, routing and remote switch management.*
