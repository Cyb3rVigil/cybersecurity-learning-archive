# 04. The OSI Model: Understanding the Seven Layers

**Category:** Networking fundamentals  
**Evidence source:** OSI Model  
**Document type:** Independent technical study note with historical evidence context  
**Prepared:** 29 December 2026

> **Provenance and claim boundary:** The archived screenshot supports that the TryHackMe room title appeared in a Completed rooms view captured on 3 December 2026. It does not preserve the exact completion date or original walkthrough. This is an independently prepared educational note based on the public references below; it is not a recovered room solution and does not claim that the procedures described here were performed during the room.

The Open Systems Interconnection (OSI) model is a seven-layer conceptual framework. It helps describe where network functions occur and provides a structured way to reason about connectivity and troubleshooting.

## 1. The seven layers

Layer 7 — Application: network services used by applications, such as HTTP, DNS, SMTP, and SSH. The application itself is not the protocol; the protocol defines how communicating endpoints exchange information.
Layer 6 — Presentation: data representation, translation, serialization, compression, and encryption functions. In modern systems these responsibilities may be implemented across libraries and applications rather than as a visibly separate layer.
Layer 5 — Session: establishment, coordination, and termination of logical conversations. In real networks, session behaviour is often handled by application protocols or libraries.
Layer 4 — Transport: end-to-end communication between processes using ports. TCP provides a reliable, ordered byte stream; UDP provides datagrams with less transport-level mechanism.
Layer 3 — Network: logical addressing and forwarding between networks. IP addresses and routing are central concepts.
Layer 2 — Data Link: delivery over a local link, framing, and link-layer addressing. Ethernet is a familiar example.
Layer 1 — Physical: transmission of bits through electrical, optical, or radio signals and the physical media or radio interfaces involved.

## 2. Encapsulation and data units

As data moves down the conceptual stack, protocols add control information. Application data is carried by a transport segment or datagram, placed inside an IP packet, then carried by a link-layer frame and transmitted as bits. The receiving system processes the information in the reverse direction.
Common teaching labels are data at upper layers, segment for TCP, datagram for UDP, packet at the IP layer, frame at the data-link layer, and bits at the physical layer. Terminology can vary by protocol and source; use the actual protocol name when precision matters.

## 3. OSI and TCP/IP

The OSI model is a conceptual reference model. The TCP/IP architecture describes the Internet protocol suite in a more implementation-oriented way and groups some OSI functions together. Do not force every real protocol into a perfect one-to-one mapping; the models are tools for reasoning, not physical boxes inside a computer.

## 4. Using OSI for troubleshooting

Physical: check cable, radio signal, interface state, and link indicators. Data Link: check VLAN membership, MAC learning, and local switching. Network: check IP address, subnet mask, gateway, and routing. Transport: check TCP/UDP reachability and ports. Upper layers: check DNS resolution, TLS, HTTP responses, application configuration, and user permissions.
Troubleshoot from the lower layers upward when a connection is broadly failing, but use observed symptoms to choose the most efficient starting point. A successful ping does not prove that an application is healthy.

## 5. Security relevance

Each layer exposes different risks: physical tampering, rogue devices, MAC spoofing, routing attacks, exposed services, transport abuse, application protocol weaknesses, and insecure data handling. Layering helps teams locate controls, but a real attack can cross multiple layers.

## Key takeaways

- The OSI model is a conceptual troubleshooting framework.
- Encapsulation explains how application data is carried across different network layers.
- OSI and TCP/IP models are related but are not identical implementation maps.

## Knowledge check

1. Which OSI layer is associated with IP routing?
2. How does a frame differ from an IP packet?
3. Why does a successful ping not prove that a web application is working?

## Historical evidence and limitations

- Evidence index: [`evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-networking.png`](../evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-networking.png)
- The archive does not contain the original task answers, flags, command history, exact completion date, or a personally authored walkthrough for this topic.
- Do not interpret this study note as proof of a new assessment, professional engagement, or independently reproduced lab result.

## References

- [IBM — What Is the OSI Model?](https://www.ibm.com/think/topics/osi-model)
- [IETF RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html)
- [IETF RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768.html)
