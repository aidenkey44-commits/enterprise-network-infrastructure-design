# VLAN and IPv4 Addressing Plan

## Addressing Strategy

The network utilizes private IPv4 addressing and VLAN segmentation to separate administrative, residential, voice, guest, server, and management traffic.

- User subnets: /24 (255.255.255.0)
- Routed transit links: /30 (255.255.255.252)
- User devices: Dynamic addressing through DHCP
- Servers and management devices: Static addressing

## VLAN Allocation

| VLAN | Purpose | Subnet | Default Gateway |
|---|---|---|---|
| 10 | Office PCs | 172.16.64.0/24 | 172.16.64.1 |
| 20 | VoIP | 172.16.65.0/24 | 172.16.65.1 |
| 30 | Employee Wi-Fi | 172.16.192.0/24 | 172.16.192.1 |
| 40 | Floors 1–2 Resident Wi-Fi | 172.16.193.0/24 | 172.16.193.1 |
| 50 | Guest Wi-Fi | 192.168.0.0/24 | 192.168.0.1 |
| 60 | Meeting Room Data | 172.16.66.0/24 | 172.16.66.1 |
| 90 | Servers | 172.16.127.0/24 | 172.16.127.1 |
| 99 | Management | 172.16.126.0/24 | 172.16.126.1 |
| 103 | Floor 3 Resident Wired | 172.16.70.0/24 | 172.16.70.1 |
| 104 | Floor 4 Resident Wired | 172.16.71.0/24 | 172.16.71.1 |
| 105 | Floor 5 Resident Wired | 172.16.72.0/24 | 172.16.72.1 |
| 106 | Floor 6 Resident Wired | 172.16.73.0/24 | 172.16.73.1 |
| 107 | Floor 7 Resident Wired | 172.16.74.0/24 | 172.16.74.1 |
| 108 | Floor 8 Resident Wired | 172.16.75.0/24 | 172.16.75.1 |
| 143 | Floor 3 Resident Wi-Fi | 172.16.194.0/24 | 172.16.194.1 |
| 144 | Floor 4 Resident Wi-Fi | 172.16.195.0/24 | 172.16.195.1 |
| 145 | Floor 5 Resident Wi-Fi | 172.16.196.0/24 | 172.16.196.1 |
| 146 | Floor 6 Resident Wi-Fi | 172.16.197.0/24 | 172.16.197.1 |
| 147 | Floor 7 Resident Wi-Fi | 172.16.198.0/24 | 172.16.198.1 |
| 148 | Floor 8 Resident Wi-Fi | 172.16.199.0/24 | 172.16.199.1 |

## Routed Transit Links

| Connection | Subnet | Interface A | Interface B |
|---|---|---|---|
| Router to Firewall | 172.16.125.0/30 | 172.16.125.1 | 172.16.125.2 |
| Firewall to Distribution | 172.16.125.4/30 | 172.16.125.5 | 172.16.125.6 |
| Campus Core to Building Router | 172.16.125.8/30 | 172.16.125.9 | 172.16.125.10 |

Campus transit addressing is conceptual and requires approval from university IT.

## Design Considerations

Each /24 subnet provides 254 usable host addresses, including the default gateway. Each /30 transit subnet provides two usable host addresses.

VLAN segmentation supports traffic isolation, access control, simplified administration, and broadcast domain management.

Guest and resident wireless subnet capacity should be evaluated against projected concurrent device counts before production deployment.
