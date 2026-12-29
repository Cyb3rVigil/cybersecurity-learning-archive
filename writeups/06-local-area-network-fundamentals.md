# 06. Local Area Network (LAN) Fundamentals

**Category:** Networking fundamentals  
**Evidence source:** Intro to LAN  
**Document type:** Independent technical study note with historical evidence context  
**Prepared:** 29 December 2026

> **Provenance and claim boundary:** The archived screenshot supports that the TryHackMe room title appeared in a Completed rooms view captured on 3 December 2026. It does not preserve the exact completion date or original walkthrough. This is an independently prepared educational note based on the public references below; it is not a recovered room solution and does not claim that the procedures described here were performed during the room.

A local area network connects devices within a limited site or administrative area. LAN fundamentals include Ethernet or Wi-Fi access, switching, addressing, VLAN segmentation, and the services that allow hosts to communicate.

## 1. LAN components

A typical LAN includes endpoint devices, network interface cards, switches, access points, routers or Layer 3 switches, cabling or radio links, and network services such as DHCP and DNS. A switch connects devices within a local Layer 2 network; a router forwards traffic between IP networks.
A WLAN is a LAN that uses wireless links. Wireless access points bridge Wi-Fi clients into the network, while the design still relies on IP addressing, routing, DNS, and access-control policy.

## 2. MAC and IP addressing

MAC addresses are link-layer identifiers used for local delivery on technologies such as Ethernet. IP addresses are logical addresses used to identify interfaces and route packets between networks. A host needs to determine whether a destination is on the local subnet or should be sent to a default gateway.
For IPv4 on Ethernet, ARP maps a local IPv4 address to a link-layer address. A host may broadcast an ARP request on the local segment and receive a reply from the device that owns the requested address. ARP is a local-link mechanism, not a protocol for discovering the MAC address of a remote Internet host.

## 3. Switching and broadcast domains

A Layer 2 switch learns source MAC addresses from incoming frames and uses its forwarding table to send known unicast traffic toward the appropriate port. Unknown unicast and broadcast behaviour can cause frames to be flooded within the relevant VLAN or broadcast domain.
VLANs create logical Layer 2 segmentation on switching infrastructure. They can reduce unnecessary broadcast scope and support separation between departments, users, devices, or trust zones. VLANs are not a substitute for firewall policy or strong identity controls.

## 4. DHCP, DNS, and the default gateway

DHCP can provide a host with an IP address, subnet mask or prefix, default gateway, DNS resolver information, and lease parameters. DNS resolves names to resource records. The default gateway forwards traffic destined for other IP networks.
When a client cannot access a website, test the layers: interface and link, local IP configuration, gateway reachability, DNS resolution, transport connectivity, and application response. This sequence avoids treating every connectivity issue as a DNS problem.

## 5. Basic LAN security

Use network segmentation, strong switch and access-point administration, device inventory, secure management protocols, port security where appropriate, patching, logging, and least-privilege access. Separate guest and untrusted devices from sensitive internal services.
Common weaknesses include rogue devices, misconfigured VLANs, exposed management interfaces, weak Wi-Fi credentials, unmanaged switches, and flat networks where one compromised device can reach too many peers.

## Key takeaways

- Switches forward frames within Layer 2 networks; routers forward packets between IP networks.
- ARP resolves a local IPv4 address to a local link-layer address on Ethernet.
- DHCP, DNS, gateways, and VLANs solve different networking problems.

## Knowledge check

1. What is the difference between a MAC address and an IP address?
2. What does a default gateway do?
3. Why is a guest VLAN not by itself a complete security boundary?

## Historical evidence and limitations

- Evidence index: [`evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-page-01.png`](../evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-page-01.png)
- The archive does not contain the original task answers, flags, command history, exact completion date, or a personally authored walkthrough for this topic.
- Do not interpret this study note as proof of a new assessment, professional engagement, or independently reproduced lab result.

## References

- [IETF RFC 826 — Ethernet Address Resolution Protocol (ARP)](https://www.rfc-editor.org/rfc/rfc826.html)
- [IBM — What Is the OSI Model?](https://www.ibm.com/think/topics/osi-model)
