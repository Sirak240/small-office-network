# Small Office Network Lab (Cisco Packet Tracer)

A segmented, secured network for a small office, built and tested in Cisco Packet Tracer. Staff, guests and servers each get their own VLAN. Guests can use the internet but can't reach anything inside the office, and only staff can manage the network devices.

![Network topology](screenshots/topology.png)

## What it does

- **VLANs:** separate networks for Staff (VLAN 10), Guests (VLAN 20), Servers (VLAN 30) and Management (VLAN 99)
- **Inter-VLAN routing:** one router (R1) routes between the VLANs over a single 802.1Q trunk (router-on-a-stick)
- **DHCP:** R1 hands out IP addresses automatically to staff and guest devices
- **DNS:** the office server resolves `intranet.office.local` and `www.sirak.com`
- **NAT/PAT:** all office devices share one public IP to reach the internet
- **Guest isolation:** an access control list (ACL) blocks guests from staff PCs, servers and network management
- **Device hardening:** SSH-only remote access (staff subnet only), port security, encrypted passwords, unused ports shut down

## Network design

| Device | Model | Role |
|---|---|---|
| R1 | Cisco 2911 | Office router: routing, DHCP, NAT, ACLs |
| SW1 | Cisco 2960 | Access switch: VLANs, trunk, port security |
| ISP | Cisco 2911 | Simulated internet provider |
| PC-Staff1, PC-Staff2 | PC | Staff devices |
| Guest1, Guest2 | Laptop | Guest devices |
| SRV-Office | Server | DNS and intranet web server |
| SRV-Internet | Server | Public web server (`www.sirak.com`) |

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | STAFF | 192.168.10.0/24 | 192.168.10.1 |
| 20 | GUEST | 192.168.20.0/24 | 192.168.20.1 |
| 30 | SERVERS | 192.168.30.0/24 | 192.168.30.1 |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 |
| 999 | BLACKHOLE | Unused ports and native VLAN | none |

| Link | Addresses |
|---|---|
| R1 ↔ ISP | 203.0.113.2 ↔ 203.0.113.1 (/30) |
| ISP ↔ SRV-Internet | 198.51.100.1 ↔ 198.51.100.10 (/24) |

## Testing

| # | Test | Result |
|---|---|---|
| 1 | Staff PC pings the office server across VLANs | ✅ Replies (TTL 127, one router hop) |
| 2 | Staff PC opens `intranet.office.local` | ✅ Page loads (DNS + HTTP working) |
| 3 | Staff PC opens `www.sirak.com` on the "internet" | ✅ Page loads (NAT + routing working) |
| 4 | Guest pings a staff PC and the office server | ✅ Blocked: "Destination host unreachable" from R1 |
| 5 | Guest opens `www.sirak.com` | ✅ Page loads (guests still get internet) |
| 6 | SSH to SW1 from a staff PC | ✅ SW1 accepts the SSH session and shows its login prompt |

Screenshots of each test are in the [`screenshots`](screenshots/) folder.

## Troubleshooting notes

- **First ping times out:** the first packet is lost while devices learn MAC addresses (ARP). Later pings succeed.
- **Website didn't load on the first try:** pinged each hop (R1 → ISP → SRV-Internet) to confirm the path, then retried. It loaded once ARP had resolved.
- **Router setup wizard:** pasting commands at the "initial configuration dialog" prompt sends them to the wizard instead of the CLI. Answering `no` first fixes it.

## What I'd change in production

- Use a Layer 3 switch or firewall instead of router-on-a-stick to remove the single point of failure
- Authenticate admins through a central RADIUS/TACACS+ server instead of local accounts
- Put guests on a separate wireless SSID with client isolation
- Add DHCP snooping and Dynamic ARP Inspection
- Send logs to a syslog server or SIEM and sync time with NTP

## Files

- `Small-Office-Network.pkt`: the Packet Tracer project (open with Cisco Packet Tracer 8.2+)
- `Small-Office-Network-Configs.txt`: full CLI configs for R1, SW1 and ISP
- `screenshots/`: topology and test results

## Skills demonstrated

VLANs · 802.1Q trunking · inter-VLAN routing · DHCP · DNS · NAT/PAT · extended ACLs · SSH · port security · network troubleshooting with ping · Cisco IOS CLI

*Lab passwords in the config file are placeholders for practice only.*
