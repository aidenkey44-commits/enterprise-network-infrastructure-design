# Network Security Architecture

## Security Overview

The proposed network incorporates multiple layers of security to protect administrative resources, residential users, network infrastructure, and authentication services.

## Network Segmentation

VLANs separate network traffic according to user roles and operational requirements:

- Administrative and employee networks
- Residential wired and wireless networks
- Guest wireless networks
- VoIP services
- Server infrastructure
- Network management

This segmentation reduces broadcast domain size and supports controlled communication between network segments.

## Access Control Policies

Access Control Lists (ACLs) at the distribution layer are proposed to enforce the following restrictions:

| Source | Destination | Policy |
|---|---|---|
| Residents | Administrative networks | Deny |
| Residents | Management network | Deny |
| Guests | Internal networks | Deny |
| Guests | Internet | Allow |
| Authorized IT administrators | Management network | Allow |
| Authorized clients | Required DNS, DHCP and authentication services | Allow as required |

## Wireless Security

Employee and resident wireless networks utilize the following proposed security mechanisms:

- WPA2-Enterprise encryption and authentication
- IEEE 802.1X port-based authentication
- RADIUS through Network Policy Server (NPS)
- Active Directory integration
- Separate employee and resident SSIDs

Guest wireless access is restricted to internet connectivity, with wireless client isolation enabled.

## Perimeter Security

A Cisco Firepower 1120 next-generation firewall is positioned between the building router and distribution switch.

The firewall provides a proposed security boundary between the building infrastructure and upstream campus network.

## Physical Security and Availability

- Secured Main Distribution Frame (MDF)
- Locked network equipment cabinets
- Uninterruptible Power Supply (UPS) protection
- Daily server backups
- Off-site backup storage
- Restricted physical access to network equipment

## Future Security Enhancements

The following improvements are recommended for subsequent design revisions:

- Implement redundant firewalls with high availability.
- Develop and validate detailed ACL configurations.
- Introduce centralized logging and SIEM monitoring.
- Implement DHCP snooping and Dynamic ARP Inspection.
- Evaluate migration to WPA3-Enterprise.
- Conduct vulnerability assessments and network security testing.

## Implementation Status

This document describes the proposed security architecture of an academic network design. Security controls have not been deployed or validated in a production environment.
