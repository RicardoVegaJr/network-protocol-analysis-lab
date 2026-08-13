# Network Protocol Analysis & PCAP Teardown Report

## Overview
This laboratory report details low-level network traffic capture and packet teardowns conducted using Wireshark. The project examines how protocol encapsulation, name resolution (DNS), local hardware mapping (ARP), and diagnostic messaging (ICMP) operate across the OSI and TCP/IP reference models.

---

## Technical Capabilities Verified
* **Packet Capture & Filtering**: Application of display filters (`dns || icmp`, `arp`) to isolate protocol flows amidst background traffic.
* **Encapsulation Analysis**: Verification of header construction from Layer 2 (Data Link) through Layer 7 (Application).
* **Protocol Flow Tracing**: Analysis of transaction IDs, port assignments, and address translation mechanics.

---

## Test Scenarios & Protocol Analysis

### Scenario 1: Domain Name Resolution & ICMP Execution (`ping example.com`)
* **Capture File**: `capture/dns_icmp_arp_trace.pcapng`

#### Protocol Flow Analysis
1. **DNS Query**: The host issued a standard A-record query for `example.com` via UDP Port 53 using Transaction ID `[0x9294]`.
2. **DNS Response**: The DNS server replied with the resolved IPv4 address (`104.20.23.154`), matching Transaction ID `[0x9294]`.
3. **ICMP Echo Request**: Immediately following DNS resolution, the host constructed a Layer 3 ICMP Echo Request (Type 8) destined for the resolved IP.
4. **ICMP Echo Reply**: The destination host responded with an ICMP Echo Reply (Type 0).

#### Layer Encapsulation Breakdown (ICMP Request)
| OSI Layer | Layer Name | Protocol / Header Details |
| :--- | :--- | :--- |
| **Layer 4** | Transport | ICMP (Type 8, Code 0) |
| **Layer 3** | Network | IPv4 (Source: `192.168.50.179`, Destination: `104.20.23.154`) |
| **Layer 2** | Data Link | Ethernet II (Source MAC: `00:11:22:33:44:55`, Dest MAC: `AA:BB:CC:DD:EE:FF`) |

---

### Scenario 2: Direct IP Communications (`ping 8.8.8.8`)
* **Capture File**: `capture/dns_icmp_arp_trace.pcapng`

#### Protocol Flow Analysis
Because a numerical IPv4 address was provided directly to the socket, the host bypassed Layer 7 DNS resolution entirely. The capture demonstrates immediate generation of Layer 3 ICMP Echo Requests without preceding UDP Port 53 traffic.

---

### Scenario 3: Layer 2 Address Resolution Protocol (ARP)
* **Capture File**: `capture/dns_icmp_arp_trace.pcapng`

#### Protocol Flow Analysis
1. **ARP Request**: When transmitting to a local destination without an existing cache entry, the host generated an ARP Request broadcast (`ff:ff:ff:ff:ff:ff`) asking *"Who has 192.168.50.1?"*.
2. **ARP Reply**: The local gateway responded with a unicast ARP reply containing its hardware MAC address (`AA:BB:CC:DD:EE:FF`).
3. **Cache Storage**: The mapping was committed to the OS ARP table (`arp -a`).

---

## Verification & Key Findings
1. **DNS Dependency**: ICMP payloads cannot be framed for hostname targets until Layer 7 DNS query-response cycles complete.
2. **MAC vs. IP Routing**: IP addresses dictate end-to-end destination endpoints across subnets, but physical delivery between local network hops relies strictly on Layer 2 MAC addresses resolved via ARP.
3. **Transaction Matching**: Statistically unique 16-bit transaction IDs in UDP/DNS headers allow host OS sockets to match incoming asynchronous responses with outgoing queries.
