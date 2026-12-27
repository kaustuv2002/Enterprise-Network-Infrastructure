# Enterprise HQ — Technical Architecture and Operations Guide

Companion to [README.md](README.md).

This document explains the network from a packet-forwarding perspective, records the implemented design and provides reproducible examples for testing and troubleshooting. Configuration excerpts are reconstructed from the lab's observed CLI output and the agreed configuration plan, not a complete export of every device.

## 1. Design objectives and boundaries

The Seattle headquarters has four access switches, each representing a floor. Departmental clients may be on any floor. A single multilayer core switch routes between six logical networks: four employee VLANs, a server VLAN and a management VLAN. The edge router is physically connected for later external connectivity.

The project currently uses a **collapsed core**: access switches connect directly to the Layer 3 switch, which combines aggregation and routing responsibilities. The design reduces device count and complexity for a small headquarters simulation, but the core is also a single point of failure.

| Plane | Responsibility in this lab |
|---|---|
| Data plane | Forwards user Ethernet frames and IP packets. |
| Control plane | Learns forwarding information and maintains protocols such as STP. |
| Management plane | Allows administration, device-generated NTP traffic, logging and future backups. |

Management VLAN 99 carries management-plane IP traffic over the same physical trunks as employee traffic. It is **in-band management**, not a physically independent out-of-band network.

## 2. Physical and logical topology

```text
                         [PT8200 edge router]
                                   |
                         Gi1/0/5 (reserved)
                                   |
                             [C9200L CORE]
                     /      /      |      \\
                  Gi1/0/1  /       |       Gi1/0/4
                   /   Gi1/0/2  Gi1/0/3      \\
             [2960-1] [2960-2] [2960-3] [2960-4]
                |         |         |         |
              PCs       PCs       PCs       PCs

              Core server-facing interfaces (access VLAN 50)
              Gi1/0/6  DHCP    192.168.50.10
              Gi1/0/7  DNS     192.168.50.20
              Gi1/0/8  Web     192.168.50.30
              Gi1/0/9  NTP     192.168.50.50
              Gi1/0/10 Syslog  192.168.50.40
              Gi1/0/11 Backup  192.168.50.60 (planned)
```

Every access switch uses Fa0/1 as its uplink. These links negotiate at up to 100 Mbps because the access-switch end is FastEthernet; move to GigabitEthernet uplinks in a later planned improvement.

### Why separate by department instead of switch?

A VLAN creates a logical Layer 2 broadcast domain. A department's clients can join the same network even when they are connected to different switches. For this lab, the same four VLAN IDs and subnets extend across all four floors. Larger real networks may limit the Layer 2 domain to a building or floor and use routing between those domains.

An ordinary static access port associates untagged frames with one VLAN. A PC connected to an IT port joins VLAN 10 regardless of its physical floor or employee identity. This is not authentication; later access-control mechanisms should enforce who can use a port.

## 3. Layer 2 configuration and forwarding

### Access switch template

The following example shows the standard port policy on switch 1. The other three switches use the same pattern and unique hostnames and management addresses.

```cisco
enable
configure terminal
hostname SEA-HQ-ACCESS-01
vlan 10
 name IT
exit
vlan 20
 name HR
exit
vlan 30
 name FINANCE
exit
vlan 40
 name SALES
exit
vlan 99
 name MANAGEMENT
exit

interface fastEthernet 0/1
 description UPLINK-TO-CORE
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit

interface range fastEthernet 0/2 - 6
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
exit
interface range fastEthernet 0/7 - 11
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
exit
interface range fastEthernet 0/12 - 16
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
exit
interface range fastEthernet 0/17 - 21
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
exit
end
```

An access port sends/receives ordinary untagged client frames. Trunks carry frames from multiple VLANs; the 802.1Q header identifies the VLAN. VLAN 1 remains the observed native VLAN; changing or hardening native VLAN settings is a later activity, not a claim of completed work.

PortFast lets an endpoint-facing interface enter the STP forwarding state quickly. It does not disable spanning tree. Do not use ordinary endpoint PortFast on inter-switch links.

### Example: IT PC on Floor 1 contacts IT PC on Floor 4

Assume the source is 192.168.10.100 and the destination is 192.168.10.103 (illustrative addresses).

1. The source compares the destination with its own /24 subnet and determines it is local.
2. If the destination MAC is unknown, it broadcasts an ARP request within VLAN 10.
3. The access switch forwards the broadcast within VLAN 10, including the trunk; the core switches it to other relevant trunks.
4. The destination sends an ARP reply.
5. The switches learn source MAC addresses on the ports where frames arrive.
6. The source transmits the IP packet in an Ethernet frame addressed to the destination MAC.
7. The switches forward the frame across VLAN 10.

Because both clients are in the same IP network, no inter-VLAN routing occurs. An unknown unicast may initially be flooded within the VLAN, while learned destinations use the MAC table.

## 4. Layer 3 configuration and routing

The core aggregates the four access uplinks:

```cisco
interface range gigabitEthernet 1/0/1 - 4
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit
```

The original core configuration used VLANs 10–40; VLAN 99 was added later with `switchport trunk allowed vlan add 99`. VLAN 50 is not carried on the employee uplinks in this design because the servers are directly attached to the core.

### Switch Virtual Interfaces (SVIs)

An SVI is a logical Layer 3 interface associated with a VLAN. The core's SVIs have the following addresses:

| Interface | IPv4 address | DHCP relay |
|---|---|---|
| Vlan10 | 192.168.10.1/24 | 192.168.50.10 |
| Vlan20 | 192.168.20.1/24 | 192.168.50.10 |
| Vlan30 | 192.168.30.1/24 | 192.168.50.10 |
| Vlan40 | 192.168.40.1/24 | 192.168.50.10 |
| Vlan50 | 192.168.50.1/24 | None |
| Vlan99 | 192.168.99.1/24 | None |

Ensure the VLANs exist in the VLAN database. The representative configuration is:

```cisco
ip routing
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.50.10
 no shutdown
exit
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.50.10
 no shutdown
exit
interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 ip helper-address 192.168.50.10
 no shutdown
exit
interface vlan 40
 ip address 192.168.40.1 255.255.255.0
 ip helper-address 192.168.50.10
 no shutdown
exit
interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
exit
interface vlan 99
 ip address 192.168.99.1 255.255.255.0
 no shutdown
exit
```

An SVI's operational state depends on VLAN existence and active forwarding Layer 2 connectivity. An administratively enabled SVI without an active port or forwarding trunk in its VLAN may show up/down rather than up/up. An operational Layer 3 interface contributes a connected route to the routing table when routing is enabled.

### Example: IT PC sends a packet to Finance PC

Assume source 192.168.10.100 and destination 192.168.30.100.

```mermaid
sequenceDiagram
    participant I as IT client
    participant C as C9200 core
    participant F as Finance client
    I->>C: ARP for VLAN 10 gateway
    C-->>I: Gateway MAC address
    I->>C: Ethernet frame to gateway MAC; IP destination Finance client
    Note over C: Route lookup selects VLAN 30; TTL decreases
    C->>F: ARP for destination MAC (if not cached)
    F-->>C: Destination MAC
    C->>F: New Ethernet frame in VLAN 30
```

The source and destination IP addresses normally remain the same across this routed internal hop. The Layer 2 source/destination MAC addresses change; the core reduces the packet TTL.

There is no external default route yet. The message "Gateway of last resort is not set" is compatible with the current internal-only lab. The router and external routing will be configured in a later phase.

## 5. Centralized DHCP

**Server:** 192.168.50.10/24, gateway 192.168.50.1  
**Service:** DHCP, UDP ports 67 (server) and 68 (client)

The pool design is:

| Pool | Start | End | Mask | Default gateway | DNS |
|---|---|---|---|---|---|
| IT | 192.168.10.100 | 192.168.10.199 | /24 | 192.168.10.1 | 192.168.50.20 |
| HR | 192.168.20.100 | 192.168.20.199 | /24 | 192.168.20.1 | 192.168.50.20 |
| FINANCE | 192.168.30.100 | 192.168.30.199 | /24 | 192.168.30.1 | 192.168.50.20 |
| SALES | 192.168.40.100 | 192.168.40.199 | /24 | 192.168.40.1 | 192.168.50.20 |

### DHCP relay and DORA

```mermaid
sequenceDiagram
    participant P as PC on VLAN 10
    participant R as Core DHCP relay
    participant D as DHCP server VLAN 50
    P->>R: Discover broadcast
    R->>D: Relayed Discover (giaddr 192.168.10.1)
    D-->>R: Offer from VLAN 10 pool
    R-->>P: Offer
    P->>R: Request
    R->>D: Relayed Request
    D-->>R: Acknowledgment
    R-->>P: Acknowledgment and lease settings
```

A client initially has no IPv4 address and uses a broadcast to discover servers. Routers normally do not forward this broadcast. The `ip helper-address` on each employee SVI relays it across the VLAN boundary. The relay's gateway IP (`giaddr`) identifies the client subnet. The DHCP server replies to the relay, which delivers the response to the client. The process installs the leased IP, subnet mask, default gateway and DNS settings.

VLAN 50 and VLAN 99 do not require DHCP pools because their infrastructure addresses are manually configured. A DHCP pool distributes gateway information; it does not create the gateway itself.

## 6. DNS and HTTP/HTTPS

**DNS:** 192.168.50.20/24  
**Web:** 192.168.50.30/24  
**Gateway for both:** 192.168.50.1

DNS maps names to addresses. The documented internal A-record plan is:

| Name | IPv4 address |
|---|---|
| dhcp.company.test | 192.168.50.10 |
| dns.company.test | 192.168.50.20 |
| gateway.company.test | 192.168.50.1 |
| intranet.company.test | 192.168.50.30 |
| ntp.company.test | 192.168.50.50 |
| syslog.company.test | 192.168.50.40 |
| backup.company.test | 192.168.50.60 (planned) |

DNS normally uses UDP port 53, with TCP port 53 also used where needed. HTTP uses TCP port 80 and HTTPS normally uses TCP port 443.

```mermaid
sequenceDiagram
    participant P as Employee browser
    participant D as DNS server
    participant W as Web server
    P->>D: A query intranet.company.test
    D-->>P: 192.168.50.30
    P->>W: TCP SYN
    W-->>P: SYN-ACK
    P->>W: ACK
    P->>W: HTTP GET /
    W-->>P: HTTP 200 OK + webpage
```

The diagram omits ARP and the core's routed hops. DNS may be skipped when a valid cached record exists. For HTTPS, TLS negotiation occurs after the TCP connection and before the protected HTTP exchange in this model.

The web service hosts a simple corporate intranet HTML page. It is not a live production application or network-monitoring dashboard. Turning HTTP off while retaining HTTPS demonstrates that ICMP ping and DNS can remain operational even when a particular application service is unavailable.

## 7. Management VLAN 99

A Layer 2 access switch does not need its own IP to forward Ethernet frames. However, it needs an IP interface for traffic it originates, such as NTP, Syslog and future SSH administration.

Example for Access Switch 1:

```cisco
vlan 99
 name MANAGEMENT
exit
interface fastEthernet 0/1
 switchport trunk allowed vlan add 99
exit
interface vlan 99
 ip address 192.168.99.11 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.99.1
```

The other access switches use .12, .13 and .14. The core uses .1 as its management SVI and routes traffic to VLAN 50. This IP configuration does not change departmental port assignments. No employee access port needs to be assigned VLAN 99 for the switch SVI to function when its trunk is forwarding that VLAN.

VLAN 99 is not an access-control policy by itself. Until ACLs and management-plane restrictions are deployed, other routed VLANs may still reach management IPs. SSH administration and AAA are future work.

## 8. Network Time Protocol

**Server:** 192.168.50.50/24  
**Transport:** UDP 123

NTP gives network device logs a consistent time reference. An NTP client sends time queries, receives timestamps and estimates clock offset and network delay. The client uses an appropriate time source to adjust its local clock.

Representative switch configuration:

```cisco
ntp server 192.168.50.50
clock timezone PST -8 0
```

The attempted daylight-saving command was rejected by the simulated C9200 IOS. The fixed PST offset was accepted; UTC is preferable for correlation across multiple sites, and the fixed offset does not automatically follow daylight saving time.

### Observed synchronization issue

The core initially displayed March 1993 and reported stratum 16 (unsynchronized). The NTP association nevertheless showed a nonzero reachability register, indicating replies from the server. Waiting and, if necessary, correcting the initial clock close to the server time were the recommended steps. Core synchronization was subsequently reported working. The precise corrective action and final measured offset were not supplied.

```cisco
show clock
show ntp status
show ntp associations
```

A nonzero reach register is evidence of communication, not a guarantee that the peer has been selected. Look for synchronized status and a selected peer. NTP support varies by simulated device.

## 9. Centralized Syslog

**Server:** 192.168.50.40/24  
**Traditional transport:** UDP 514

The switches send system messages to a central log collector. The agreed representative configuration is:

```cisco
logging host 192.168.50.40
logging trap informational
service timestamps log datetime msec
```

If the simulated IOS uses a different syntax, the accepted alternative may be `logging 192.168.50.40`.

Cisco severity levels run from 0 (emergency) to 7 (debugging); informational at level 6 allows levels 0–6. The observed interface and configuration event messages illustrate how to interpret facility, severity and mnemonic:

```text
%LINK-3-UPDOWN: Interface GigabitEthernet1/0/9, changed state to up
%SYS-5-CONFIG_I: Configured from console by console
```

These messages alone do not prove malicious activity. For example, repeated link transitions indicate link flapping but could reflect hardware, cabling or administrative changes. NTP improves the usefulness of timestamps when comparing devices.

### Safe validation in the isolated lab

1. Choose a test PC and verify its working access port.
2. Shut down only that endpoint-facing port and inspect the Syslog collector.
3. Restore it with `no shutdown`.
4. Check whether the down/up events and configuration messages are visible.
5. Compare with a temporary physical disconnect of the same test endpoint.
6. Verify restored client connectivity.

Do not deliberately shut down a production uplink or shared interface. Traditional UDP Syslog is not guaranteed to arrive and is not encrypted. The central Packet Tracer collector is not a full SIEM.

## 10. Planned disaster recovery: configuration backup

Local configuration persistence:

```cisco
copy running-config startup-config
```

Planned remote backup server: 192.168.50.60, initial TFTP request UDP port 69. TFTP data transfer uses negotiated UDP transfer ports after the initial request.

Example lab backup:

```cisco
copy running-config tftp:
```

When prompted, use 192.168.50.60 and a unique filename such as SEA-HQ-CORE-01-backup.cfg. Repeat for all four access switches, retaining separate files.

A recovery exercise should be performed on a duplicate of the project, not the main working file. `copy tftp: running-config` merges the downloaded configuration into the active running configuration; it is not a guaranteed complete rollback. Verify VLAN data, interfaces, IP addresses, routing and service connectivity after any restore. Retain an independent copy of the simulation and sanitized configurations.

**Status:** The backup mission instructions were provided, but the deployment, successful transfers and recovery test have not been confirmed. TFTP lacks authentication and encryption; use SCP/SFTP or secure configuration-management methods in a production environment.

## 11. Incident report: DHCP assignment failure

### Symptoms

Departmental test PCs could not obtain DHCP addresses. Initially, all physical core ports were still in VLAN 1, no trunks were operational, several SVIs were up/down and connected routes were absent.

### Investigation and corrective actions

| Observation | Interpretation / action |
|---|---|
| `show vlan brief` showed VLANs existed but were empty | VLAN creation alone does not provide active member ports. |
| Empty `show interfaces trunk` | Configured switch-to-switch trunks and allowed the correct VLANs. |
| CDP mapped four access switches to Gi1/0/1–4 | Used real interface mapping instead of guessing. |
| Gi1/0/6 assigned to VLAN 50 | Connected the server-facing port to the server network. |
| `show ip route` later listed VLANs 10–50 | Connected routing was operational. |
| Core ping to 192.168.50.10 returned 5/5 | Local core-to-server reachability worked. |
| Running config contained the correct DHCP helpers | No missing relay configuration identified. |
| DHCP server default gateway was 0.0.0.0 | Server lacked a route back toward remote client subnets. |

The final DHCP blocker was the missing server gateway. Setting it to 192.168.50.1 restored DHCP according to the subsequent user confirmation.

### Evidence excerpt

```text
C    192.168.10.0/24 is directly connected, Vlan10
C    192.168.20.0/24 is directly connected, Vlan20
C    192.168.30.0/24 is directly connected, Vlan30
C    192.168.40.0/24 is directly connected, Vlan40
C    192.168.50.0/24 is directly connected, Vlan50

Switch#ping 192.168.50.10
!!!!!
Success rate is 100 percent (5/5)
```

### Preventive measures

- Maintain an IP addressing sheet, including gateways.
- Verify both forward and return connectivity.
- Test a new access-switch template before deploying it across the site.
- Preserve known-good configuration copies before changes.
- Capture troubleshooting evidence before and after remediation.

## 12. Test plan and diagnostic command reference

These are repeatable acceptance checks. Mark them passed in the repository only when the latest project has actually been tested; the examples below are not fabricated test outputs.

| Test | Expected outcome |
|---|---|
| DHCP on IT, HR, Finance, Sales ports on each switch | Client gets address from correct VLAN's pool. |
| Ping local client gateway | Reachable. |
| Same-VLAN PC to PC across floors | Reachable using Layer 2 switching. |
| IT-to-Finance PC before ACL implementation | Reachable via core, subject to client behavior. |
| DNS server by IP | Reachable. |
| Resolve intranet.company.test | Returns 192.168.50.30. |
| Browse to intranet by name and IP | Page loads with configured service enabled. |
| Access switch management gateway | Reachable from switch. |
| NTP status | Synchronized where simulation supports it. |
| Syslog interface event | Centralized message received. |
| External internet | Not expected yet; outside current scope. |
| Block unauthorized inter-VLAN traffic | Not yet expected; ACLs pending. |
| Restore backup on a duplicate lab | Pending. |

For PCs, use Desktop > Command Prompt:

```text
ipconfig /all
ping 192.168.10.1
ping 192.168.50.10
ping 192.168.50.20
nslookup intranet.company.test
ping intranet.company.test
```

The sample gateway is for an IT client; substitute the correct VLAN gateway for another department. Test the application through Desktop > Web Browser as well; a ping verifies neither DNS nor HTTP availability on its own.

For network devices:

| Command | Why use it? |
|---|---|
| show cdp neighbors | Discover adjacent Cisco devices and port mappings. |
| show interfaces status | Identify link state, access VLAN and speed. |
| show vlan brief | Inspect VLAN existence and access-port membership. |
| show interfaces trunk | Check operational trunks and forwarding VLAN lists. |
| show spanning-tree | Inspect Layer 2 topology/forwarding state. |
| show mac address-table | Identify learned endpoint MAC addresses and forwarding ports. |
| show ip interface brief | Check IP addresses and interface/protocol state. |
| show ip route | Confirm reachable networks and routing decisions. |
| show running-config | Inspect active configuration, including DHCP helpers. |
| show clock | Inspect the device's system time. |
| show ntp status | Check synchronization. |
| show ntp associations | Inspect NTP peer selection and reachability. |
| show logging | Inspect logging configuration/events where implemented. |

Packet Tracer simulation mode can also show packets as they traverse the network. Filter for DHCP, ARP, DNS, TCP, HTTP, NTP or Syslog as available; select an event and inspect the packet details. A cached result may eliminate some exchanges, so do not assume every test produces every packet.

## 13. Security design and next steps

The current lab has logical segmentation and centralized monitoring, but it lacks an enforced minimum-access policy. Before calling the network secure, document explicit business requirements and test both allowed and denied flows.

Proposed policy (not implemented yet):

| Source | Destination | Proposed policy |
|---|---|---|
| Employee VLANs | DNS server | Allow required DNS ports |
| Employee VLANs | Intranet | Allow required web service |
| Employee clients | DHCP relay/server | Preserve required DHCP exchanges |
| HR, Finance, Sales | Unrelated departmental workstations | Deny unless business need exists |
| Authorized administrator endpoint | Network management interfaces | Permit selected management protocols |
| Ordinary employee endpoints | Management interfaces | Deny unauthorized administration |
| Network devices | NTP and Syslog | Allow needed service traffic |
| Ordinary employee endpoints | Backup server | Deny unauthorized backup access |

A packet-filter ACL is generally stateless; its placement and return-traffic requirements must be considered. Management access to core SVI addresses and access-switch management addresses needs to be explicitly tested, not assumed blocked by creating VLAN 99. Later controls should include port security, DHCP snooping, Dynamic ARP Inspection (if supported), BPDU Guard and unused-port shutdown. After each change, re-test DHCP and other essential services.

## 14. Evidence and portfolio publication

Capture real screenshots from the latest lab:

- Overall topology with device roles and VLAN labels.
- Core VLAN membership, trunk output and connected routes.
- Client DHCP allocation and DNS resolution.
- Corporate intranet in the browser.
- Management VLAN configuration and NTP status.
- Central Syslog events generated by a controlled test.
- TFTP file list and recovery evidence once implemented.
- ACL verification, failover and security tests as future phases are completed.

Export sanitized device configurations and keep each device in a separate file. Never publish real credentials, personal network information, sensitive log data or secret keys. Save the actual current Packet Tracer project as the repository's simulation artifact.

## 15. Limitations and production improvements

- The core switch is a single point of failure; dual core devices and redundant uplinks are future work.
- A single instance of each centralized service limits availability.
- Employee VLANs span all four floors, enlarging the broadcast and failure domain.
- Current FastEthernet uplinks limit bandwidth.
- Management is in-band and not yet independently protected by ACLs.
- TFTP and traditional Syslog are not encrypted; production deployments require secure transport and access controls.
- Simulated protocol behavior, commands and server functionality are not equivalent to production hardware.
- The edge router is connected but not yet routed to external networks.
- Completion status comes from observed excerpts and user-reported tests; full independent validation of a current .pkt file has not been performed.

The project is a functional enterprise-network foundation and a practical platform for learning security engineering, not a hardened or production-certified infrastructure.
