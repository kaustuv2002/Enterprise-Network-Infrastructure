# Secure Enterprise Network Infrastructure

A Cisco Packet Tracer portfolio project that models the headquarters of a fictional enterprise in Seattle. The project demonstrates how a business network is designed, configured, expanded, monitored and troubleshot using Cisco IOS and centralized network services.

**Project status:** Headquarters LAN and core network services operational; configuration backup and security hardening in progress/planned.

## Table of contents

- [Business scenario](#business-scenario)
- [Network architecture](#network-architecture)
- [Equipment and interfaces](#equipment-and-interfaces)
- [VLAN and IP addressing](#vlan-and-ip-addressing)
- [Enterprise services](#enterprise-services)
- [How the network works](#how-the-network-works)
- [Troubleshooting case study](#troubleshooting-case-study)
- [Validation](#validation)
- [Security considerations](#security-considerations)
- [Project roadmap](#project-roadmap)
- [Running the lab](#running-the-lab)

For a detailed explanation of the configuration, traffic flows, protocols and testing procedures, see the [Technical Guide](TECHNICAL-GUIDE.md).

## Business scenario

The organization operates a four-floor headquarters with Information Technology, Human Resources, Finance and Sales departments. Employees from each department may be located on different floors. The network must provide:

- Logical separation of departmental traffic without requiring a separate physical switch for each department.
- Automatic assignment of IP addresses, subnet masks, default gateways and DNS server settings.
- Communication between departments and access to centralized corporate resources.
- A company intranet accessible using a local domain name.
- Dedicated management addressing for network infrastructure.
- Consistent network device clocks and centralized system logging.
- A foundation for configuration backup, security policy enforcement and future network expansion.

## Network architecture

The design uses a **collapsed core/distribution architecture**. A Cisco Catalyst 9200L multilayer switch aggregates four Cisco 2960 access switches and performs inter-VLAN routing. Each access switch represents a floor and carries multiple departmental VLANs. Centralized servers are connected directly to the core switch in VLAN 50.

```mermaid
flowchart TD
    R["PT8200 Edge Router<br/>External routing planned"]
    C["SEA-HQ-CORE-01<br/>C9200L multilayer switch<br/>Inter-VLAN routing / DHCP relay"]
    R ---|"Gi1/0/5"| C
    C ---|"Gi1/0/1"| A1["ACCESS-01<br/>Floor 1"]
    C ---|"Gi1/0/2"| A2["ACCESS-02<br/>Floor 2"]
    C ---|"Gi1/0/3"| A3["ACCESS-03<br/>Floor 3"]
    C ---|"Gi1/0/4"| A4["ACCESS-04<br/>Floor 4"]
    A1 --- P1["Departmental endpoints"]
    A2 --- P2["Departmental endpoints"]
    A3 --- P3["Departmental endpoints"]
    A4 --- P4["Departmental endpoints"]
    C ---|"Gi1/0/6"| D["DHCP · .10"]
    C ---|"Gi1/0/7"| N["DNS · .20"]
    C ---|"Gi1/0/8"| W["Web · .30"]
    C ---|"Gi1/0/9"| T["NTP · .50"]
    C ---|"Gi1/0/10"| L["Syslog · .40"]
    C -.-|"Proposed Gi1/0/11"| B["TFTP backup · .60<br/>Pending verification"]
```

The four switch uplinks are 802.1Q trunks carrying VLANs 10, 20, 30, 40 and 99. Server addresses shown in shortened form are in the 192.168.50.0/24 network. The router is physically connected but its external Layer 3 routing is not yet implemented in this documented stage.

## Equipment and interfaces

| Equipment | Quantity | Role |
|---|---:|---|
| Cisco Catalyst 9200L | 1 | Layer 3 core/distribution, VLAN gateways and DHCP relay |
| Cisco 2960 | 4 | Layer 2 access switching |
| Cisco PT8200 router | 1 | Future WAN and internet connectivity |
| Packet Tracer servers | 5 operational roles; 1 proposed | DHCP, DNS, web, NTP, Syslog and planned TFTP backup |
| End-user PCs | Test endpoints | Departmental client connectivity |

### Core switch interface allocation

| Interface | Connected device / function | Mode |
|---|---|---|
| Gi1/0/1–4 | Four access-switch uplinks | Trunk |
| Gi1/0/5 | Edge router | Future routed uplink |
| Gi1/0/6 | DHCP server | Access VLAN 50 |
| Gi1/0/7 | DNS server | Access VLAN 50 |
| Gi1/0/8 | Web server | Access VLAN 50 |
| Gi1/0/9 | NTP server | Access VLAN 50 |
| Gi1/0/10 | Syslog server | Access VLAN 50 |
| Gi1/0/11 | Proposed backup server | Planned access VLAN 50 |

### Standard access switch port allocation

The same policy is used across the four access switches.

| Port | Assignment | VLAN |
|---|---|---:|
| Fa0/1 | Uplink to core | 10, 20, 30, 40, 99 (trunk) |
| Fa0/2–6 | IT endpoints | 10 |
| Fa0/7–11 | HR endpoints | 20 |
| Fa0/12–16 | Finance endpoints | 30 |
| Fa0/17–21 | Sales endpoints | 40 |
| Fa0/22–24, Gi0/1–2 | Reserved | Harden in a future phase |

This gives 80 configured departmental access ports across four switches. It is a port-capacity figure, not a claim that 80 PCs have been deployed. An ordinary endpoint inherits the data VLAN of its access port; DHCP then supplies an address appropriate for that VLAN.

## VLAN and IP addressing

All listed networks use a /24 mask (255.255.255.0).

| VLAN | Name | Subnet | Gateway | Address assignment |
|---:|---|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 | DHCP |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 | DHCP |
| 30 | Finance | 192.168.30.0/24 | 192.168.30.1 | DHCP |
| 40 | Sales | 192.168.40.0/24 | 192.168.40.1 | DHCP |
| 50 | Servers | 192.168.50.0/24 | 192.168.50.1 | Static |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 | Static |

The DHCP pool design starts at host address .100 with 100 leases per employee subnet (.100–.199). DNS server 192.168.50.20 is distributed to clients. The management and server networks use predictable static addresses, so they do not require DHCP pools.

### Network management addresses

| Device | Address |
|---|---|
| Core switch management SVI | 192.168.99.1 |
| Access switch 1 | 192.168.99.11 |
| Access switch 2 | 192.168.99.12 |
| Access switch 3 | 192.168.99.13 |
| Access switch 4 | 192.168.99.14 |

The access switches use 192.168.99.1 as their default gateway for traffic generated by the switches themselves.

## Enterprise services

| Service | Address | Protocol / destination port | Status |
|---|---|---|---|
| DHCP | 192.168.50.10 | UDP 67/68 | Operational |
| DNS | 192.168.50.20 | UDP/TCP 53 | Operational |
| Corporate intranet | 192.168.50.30 | TCP 80/443 | Operational |
| Centralized Syslog | 192.168.50.40 | UDP 514 | Operational |
| NTP | 192.168.50.50 | UDP 123 | Operational |
| TFTP configuration backup | 192.168.50.60 | UDP 69 (initial request) | Planned / not yet confirmed |

All servers use subnet mask 255.255.255.0 and default gateway 192.168.50.1. The DNS namespace uses the reserved testing suffix `.test`.

## How the network works

### 1. VLANs and switching

Physical switches are organized by floor, while VLANs are organized by department. The access switch classifies an untagged Ethernet frame into the VLAN associated with its access port. A trunk carries traffic for multiple VLANs over one physical uplink using IEEE 802.1Q tagging. MAC address tables determine where the switch forwards frames.

Two computers in VLAN 10 on separate floors communicate through the switching infrastructure without routing between IP subnets.

### 2. Inter-VLAN routing

The core switch has a Switch Virtual Interface (SVI) for each VLAN. Each SVI provides the default gateway for its subnet. The `ip routing` command enables the core to forward packets between these networks.

When an IT computer communicates with a Finance computer, it sends the packet to 192.168.10.1. The core switch consults its routing table and forwards the packet through VLAN 30 to the destination.

### 3. Centralized DHCP and DHCP relay

A newly connected client broadcasts DHCP Discover. The broadcast cannot cross a routed VLAN boundary on its own, so the employee VLAN SVI uses `ip helper-address 192.168.50.10` to relay the request to the DHCP server. The server identifies the client subnet using the relay's gateway information and selects the appropriate pool. The Discover, Offer, Request and Acknowledgment exchange (DORA) provides IP configuration automatically.

### 4. DNS and intranet access

When an employee visits `http://intranet.company.test`, the computer first asks the DNS server at 192.168.50.20 for the domain's IPv4 address. DNS returns 192.168.50.30. The client then establishes a TCP connection to the web server and sends an HTTP request. The web server returns the actual HTML content, which the browser displays.

DNS resolves names; it does not host the web page. The intranet can also be accessed directly by IP for troubleshooting.

### 5. Management VLAN, NTP and Syslog

VLAN 99 gives each Layer 2 access switch an IP interface for its own administrative communications. The switches still forward employee traffic in their other VLANs normally. NTP synchronizes device clocks to provide consistent timestamps. Syslog forwards system events to the centralized logging server, providing visibility into interface status changes and configuration events.

### 6. Configuration backup (next implementation)

Local startup configuration preserves the switch settings across a reboot. A separate TFTP server is planned to store independent configuration backups for disaster recovery. Backup and restore must be tested before marking this service complete.

## Troubleshooting case study

**Incident:** Departmental clients could not obtain DHCP addresses.

**Investigation:**

1. Used CDP to identify the physical switch connections.
2. Checked VLAN membership, access ports and trunks.
3. Enabled routing and verified directly connected routes.
4. Confirmed successful core-to-DHCP-server ping (5/5 replies).
5. Reviewed DHCP relay addresses and server IP configuration.

**Root cause:** The DHCP server's default gateway was missing (0.0.0.0). Although the core could ping the server in the directly connected VLAN 50 subnet, the server could not reliably return relayed DHCP traffic to the other VLANs.

**Resolution:** Configured the server's default gateway as 192.168.50.1 and retried DHCP. Automatic addressing was reported working.

**Lesson:** Successful local-subnet connectivity does not prove end-to-end routed service connectivity. Troubleshooting should verify both the forward and return paths.

## Validation

| Check | Method | Evidence/status |
|---|---|---|
| Physical neighbor discovery | `show cdp neighbors` | Observed four access switches and router |
| Core trunks | `show interfaces trunk` | Four operational trunks observed for VLANs 10–40 |
| Connected networks | `show ip route` | VLANs 10–50 directly connected routes observed |
| DHCP server reachability | `ping 192.168.50.10` from core | 100% success (5/5) observed |
| DHCP allocation | Client DHCP refresh and `ipconfig` | Reported working after gateway fix |
| Access switch deployment | Standard access-port policy | All four switches reported configured |
| DNS and intranet | Name resolution and browser access | Reported completed |
| Management connectivity and NTP | Management IPs and clock checks | Reported completed |
| Syslog | Central server log reception | Reported working |
| Configuration recovery | TFTP file verification and restore test | Pending verification |
| ACL enforcement / failover | Positive and negative tests | Planned |

The exact command outputs and screenshots for each final test should be added to the repository as they are captured. Status reflects the documented lab work and user confirmations, not an independent automated audit of the current Packet Tracer file.

## Security considerations

The current network is functional, segmented and centrally monitored, but **VLAN separation alone is not a security access policy**. Inter-VLAN routing presently allows routed communication unless explicitly restricted.

Planned controls:

- Extended ACLs to restrict unauthorized interdepartmental traffic and server access.
- Management-plane access restrictions and SSH-based administration.
- Switch port security and shutdown of unused ports.
- DHCP snooping and Dynamic ARP Inspection where supported.
- BPDU Guard on endpoint-facing ports.
- Edge firewall, NAT and site-to-site connectivity.
- Redundancy, security testing and documented incident investigation.

Traditional Syslog and TFTP are unencrypted; TFTP also lacks authentication. They are used here for isolated educational purposes. Secure alternatives and protected backup storage are required in a production design. The lab should not contain real credentials or sensitive company data.

## Project roadmap

| Phase | Scope | Status |
|---|---|---|
| 1 | VLANs, trunks, inter-VLAN routing, DHCP | Complete |
| 2 | Four-floor expansion | Configured |
| 3 | DNS, HTTP/HTTPS, NTP, management, Syslog | Operational |
| 3.5 | TFTP configuration backup and recovery | Next / unverified |
| 4 | Network security controls | Planned |
| 5 | Secure management and AAA | Planned |
| 6 | WAN, edge routing and internet simulation | Planned |
| 7 | Multi-site routing and VPN | Planned |
| 8 | High availability and recovery | Planned |
| 9 | Security monitoring and incident exercises | Planned |
| 10 | Final validation and portfolio documentation | Ongoing |

## Running the lab

1. Install Cisco Packet Tracer.
2. Add the latest working `.pkt` file to this repository (for example, at `packet-tracer/enterprise-hq.pkt`).
3. Open that file in Packet Tracer.
4. Allow the links and spanning tree to converge.
5. Confirm departmental test PCs are configured for DHCP.
6. Test the default gateway, DNS and corporate intranet.
7. Inspect the management IPs, NTP status and centralized Syslog messages.

See the [Technical Guide](TECHNICAL-GUIDE.md) for additional configuration examples and diagnostic steps.

### Suggested repository layout

```text
enterprise-network-security-infrastructure/
├── README.md
├── TECHNICAL-GUIDE.md
├── packet-tracer/
│   └── enterprise-hq.pkt
├── configurations/
├── diagrams/
├── screenshots/
├── test-results/
└── incident-reports/
```

The last six entries are a suggested structure for the project file and future evidence, rather than files included in this documentation package.

## Skills demonstrated

- Enterprise network design and Cisco IOS CLI
- IPv4 subnetting, SVIs and inter-VLAN routing
- VLAN segmentation, IEEE 802.1Q trunking and MAC address learning
- DHCP relay, centralized DNS and corporate web services
- Management-plane addressing, NTP and centralized Syslog
- Packet flow analysis, service troubleshooting and root cause analysis
- Network documentation and security planning

## Limitations

Cisco Packet Tracer is a simulation environment. Its device models and supported IOS commands differ from production hardware. This design also currently has a single core switch and single instances of critical services. Access uplinks use FastEthernet in the current topology; gigabit uplinks and redundancy are future improvements. The design is a learning and portfolio lab, not a production-ready network.

---

**Author:** Kaustuv Rimal  
**Project type:** Personal network engineering and cybersecurity portfolio  
**Environment:** Cisco Packet Tracer (isolated simulation)
