# Campus Network Design — Cisco Packet Tracer

A multi-floor campus network designed and built in **Cisco Packet Tracer**, modelling a real institutional network: dual-ISP internet edge, a perimeter firewall, a Layer-3 core, a central server farm (Active Directory + CCTV NVRs), controller-based wireless, and separate office segments for the HOD, Admin and Faculty areas.

![Topology overview](images/topology-overview.png)

## Design Overview

The network follows a classic **core / distribution / access** structure:

- **Internet edge** — two Cisco 2911 routers provide redundant internet connectivity from two different ISPs (Wateen and OriginNet). Both links pass through a **Sophos firewall (5506-X)** before reaching the LAN, so all inbound/outbound traffic is filtered at one perimeter point.
- **Core** — a Cisco Catalyst **3650-24PS** multilayer switch forms the core, connecting the server segment, the floor switches and the wireless controller.
- **Backbone cabling** — short in-room runs use copper; the **long inter-switch links are fibre** (shown in red in the topology), used wherever the distance between switches/floors exceeds what copper handles reliably.
- **PoE** — the 3650-24PS switches provide Power over Ethernet for the wireless access points.

## Segments

### Server segment
A Catalyst 2960-24TT switch connects the central servers:
- **Domain Controller** (Active Directory)
- **ServerA / ServerB** — general-purpose servers
- **NVR-1 to NVR-4** — network video recorders for the CCTV system, with a dedicated **NVR-PC** for monitoring/playback

### Wireless
A Cisco **WLC-3504 Wireless LAN Controller** manages the lightweight access points (**3702i LAPs**). The controller broadcasts **multiple SSIDs** (e.g. separate networks for staff/faculty/students), and the LAPs across the floors broadcast those SSIDs — configuration is centralised on the WLC rather than on each AP.

### Ground floor
- **GF-AP** and **GF-DP** (Catalyst 3650-24PS) switches serve the ground floor.
- **HOD office** — a Catalyst 2960 switch with 7 PCs, the HOD laptop and a dedicated office printer.

### First floor
![First floor topology](images/topology-first-floor.png)

The **FF-AP** (Catalyst 3650-24PS) switch feeds two access switches:
- **Admin office** — Catalyst 2960, 8 PCs (PC8–PC15) and a shared printer
- **Faculty office** — Catalyst 2960, 8 PCs (PC16–PC23) and a shared printer

## Device Inventory

| Device | Model / Type | Role |
|---|---|---|
| ISP routers ×2 | Cisco 2911 | Dual-ISP internet edge (Wateen, OriginNet) |
| Firewall | Sophos 5506-X | Perimeter security |
| Core switch | Cisco Catalyst 3650-24PS | Core / distribution |
| Floor switches ×3 | Cisco Catalyst 3650-24PS (GF-AP, GF-DP, FF-AP) | Distribution + PoE for APs |
| Access switches ×4 | Cisco Catalyst 2960-24TT | Server farm, HOD, Admin, Faculty |
| Wireless controller | Cisco WLC-3504 | Centralised WLAN management, multiple SSIDs |
| Access point | Cisco Aironet 3702i (LAP) | Lightweight AP broadcasting the WLC SSIDs |
| Servers ×7 | Domain Controller, ServerA, ServerB, NVR-1–4 | AD, general services, CCTV recording |
| End devices | 23 PCs, 1 laptop, 3 printers, 1 NVR-PC | Office endpoints |

## Technologies & Concepts Practised

- Hierarchical network design (core / distribution / access)
- Dual-ISP redundancy and perimeter firewalling
- Fibre uplinks for long-distance inter-switch links
- Controller-based wireless (WLC + lightweight APs, multiple SSIDs)
- PoE switching for access points
- Centralised server segment (Active Directory, NVR/CCTV)

## Files

- `campus-network.pkt` — the Packet Tracer project file (open with Cisco Packet Tracer)
- `images/` — topology screenshots

---
*Built as a hands-on networking lab to document and practise real-world campus network design.*
