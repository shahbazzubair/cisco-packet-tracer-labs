# Cisco Packet Tracer Labs

A collection of network designs I have built in **Cisco Packet Tracer** to practise and document real-world networking — campus LAN design, switching, wireless, and network services. Each lab lives in its own folder with the `.pkt` project file, topology screenshots, and a README explaining the design.

## Labs

| Lab | Description |
|---|---|
| [Campus Network](campus-network/) | Multi-floor campus network: dual-ISP edge with a Sophos firewall, Catalyst 3650 core, fibre backbone uplinks, central server farm (Domain Controller + CCTV NVRs), WLC-3504 controller-based wireless with multiple SSIDs, and separate HOD / Admin / Faculty office segments. |
| [Multi-Site Network](multi-site-network/) | Two LAN sites interconnected through routers (PT8200), with VLAN segmentation and Telnet remote management enabled on all Catalyst 3650 switches — full end-to-end connectivity, every PC and switch pingable across both sites. |

## Skills Demonstrated

- Hierarchical LAN design (core / distribution / access)
- Cisco Catalyst switching (3650, 2960) and Cisco routing (2911)
- Fibre vs copper media selection for inter-switch links
- Wireless LAN controllers and lightweight access points
- Network services: Active Directory, NVR/CCTV, shared printing
- Perimeter security with a firewall and dual-ISP redundancy

## How to Use

1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (free with a NetAcad account).
2. Download a lab's `.pkt` file and open it in Packet Tracer.
3. Explore the topology in Logical view; check device configs under each device's Config/CLI tab.

## Author

**Muhammad Shahbaz** — IT Support / System & Network Support, moving toward System & Network Administration and Cloud/DevOps.
GitHub: [github.com/shahbazzubair](https://github.com/shahbazzubair)
