
Enterprise wired and wireless network design for an eight-story residential building, featuring Cisco infrastructure, VLAN segmentation, IPv4 subnetting, enterprise authentication, and network security planning.


# Enterprise Network Infrastructure Design

## Project Overview

This project presents a comprehensive enterprise network design for an eight-story University of Houston residential building containing 162 apartments, administrative offices, and meeting rooms.

The objective was to design a scalable, secure, and cost-effective wired and wireless network supporting employees, residents, guests, and administrative services.

## Project Specifications

| Component | Specification |
|---|---|
| Building floors | 8 |
| Residential apartments | 162 |
| Access switches | 26 |
| Wireless access points | 42 |
| Cat6 cable runs | 728 |
| Fiber backbone | 10 Gbps |
| VLANs | 20 |
| Estimated implementation cost | $561,368.30 |

## Network Architecture

- Hierarchical network architecture with distribution and access layers.
- Gigabit Ethernet endpoint connectivity.
- 10 Gbps single-mode fiber backbone.
- Dual-band wireless infrastructure.
- Power over Ethernet (PoE+).
- Centralized network infrastructure within a secured Main Distribution Frame (MDF).

## Network Security

- VLAN-based network segmentation.
- Access Control Lists (ACLs).
- WPA2-Enterprise authentication.
- IEEE 802.1X authentication.
- RADIUS/NPS and Active Directory integration.
- Guest network isolation.
- Restricted administrative and management access.
- Next-generation firewall.

## Technologies and Equipment

- Cisco Catalyst 9200L access switches
- Cisco Catalyst 9500 distribution switch
- Cisco Catalyst 9115 wireless access points
- Cisco Catalyst 8300 router
- Cisco Firepower 1120 firewall
- Cisco UCS C220 M7 servers
- Microsoft Visio
- IPv4, TCP/IP, DHCP and DNS
## Network Topology Diagrams

### Building Network Architecture

![Building Network Architecture](diagrams/building-topology.png)

### Main Distribution Frame

![Main Distribution Frame](diagrams/mdf-topology.png)

### Residential Wired Infrastructure

![Residential Wired Infrastructure](diagrams/residential-wired.png)

### Residential Wireless Infrastructure

![Residential Wireless Infrastructure](diagrams/residential-wireless.png)

## Project Deliverables

- Physical and logical network diagrams
- Floor-by-floor infrastructure layouts
- Wireless channel allocation
- VLAN and IPv4 addressing tables
- Network security recommendations
- Equipment selection and cost assessment

## Limitations and Future Improvements

- Introduce distribution-layer, router and firewall redundancy.
- Validate wireless coverage through a site survey.
- Evaluate subnet capacity against projected client demand.
- Develop detailed ACL configurations.
- Simulate and validate network connectivity and failover.

## Project Status

Completed — December 2026

This project represents an academic network infrastructure design proposal. It was not deployed in a production environment.

## Author

Aiden Key

Computer Information Systems — University of Houston
