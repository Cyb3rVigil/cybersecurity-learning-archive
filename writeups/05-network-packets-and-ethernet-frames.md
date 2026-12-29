# 05. Network Packets and Ethernet Frames

**Category:** Networking fundamentals  
**Evidence source:** Packets & Frames  
**Document type:** Independent technical study note with historical evidence context  
**Prepared:** 29 December 2026

> **Provenance and claim boundary:** The archived screenshot supports that the TryHackMe room title appeared in a Completed rooms view captured on 3 December 2026. It does not preserve the exact completion date or original walkthrough. This is an independently prepared educational note based on the public references below; it is not a recovered room solution and does not claim that the procedures described here were performed during the room.

Packets and frames are protocol data units used at different parts of the networking stack. Understanding their headers and relationship is essential for packet analysis and troubleshooting.

## 1. Why networks use packets

Packet switching divides data into manageable units so that multiple communications can share network links. A packet includes control information and payload. Routers use addressing information to forward traffic toward its destination.
Packets belonging to one application message do not necessarily travel as one unbroken stream over a single physical path. Protocols determine how data is sequenced, retransmitted, or reassembled.

## 2. Packet versus frame

An IP packet is a network-layer unit. It carries an IP header with source and destination IP addresses and other control fields. An Ethernet frame is a link-layer unit used to transfer a payload across an Ethernet segment. It includes source and destination MAC addresses and an error-detection field.
An Ethernet frame can carry an IP packet as its payload. When traffic crosses a router, the link-layer frame is replaced for the next link while the IP packet is forwarded, subject to routing and packet-processing rules. This is why the local MAC addresses can change at each routed hop while the end-to-end IP addresses generally remain the same, except where address translation or other mechanisms intervene.

## 3. TCP segments and UDP datagrams

TCP provides a reliable, ordered byte-stream service. Sequence numbers, acknowledgements, retransmission, and flow-control mechanisms contribute to delivery behaviour. UDP provides a datagram service with a smaller set of transport mechanisms; applications may need to handle loss, ordering, or retransmission themselves.
TCP and UDP use port numbers to identify application endpoints. A packet capture may therefore show Ethernet, IP, TCP or UDP, and application-layer fields nested in one another.

## 4. Reading a packet capture

Start with the capture context: interface, time range, and whether the capture is from the sender, receiver, or a network observation point. Identify the protocol stack, source and destination addresses, ports, flags, lengths, and timing. Then follow a stream or transaction rather than interpreting one frame in isolation.
Look for patterns such as repeated retransmissions, DNS failures, TCP connection resets, unexpected broadcasts, repeated connection attempts, or clear-text application data. A capture point may omit traffic or show offload artefacts, so avoid over-interpreting a single packet.

## 5. MTU and fragmentation concepts

An interface has a maximum transmission unit (MTU) for the payload it can carry at a given link layer. If a packet is too large for a path, fragmentation or packet-size negotiation behaviour may become relevant, depending on protocol version and configuration. MTU problems can appear as connections that establish but fail when larger data is transferred.
When troubleshooting, compare interface MTUs, tunnel overhead, and path behaviour. Do not assume every large-packet failure is caused by fragmentation; firewalls, path-MTU discovery, and application behaviour can also matter.

## 6. Security relevance

Packet captures can expose credentials or sensitive data when protocols lack encryption. They can also reveal network topology, services, timing, and device behaviour. Capture only on networks where you have permission, minimize collection, protect the capture files, and redact addresses or personal data before publication.

## Key takeaways

- An IP packet and an Ethernet frame belong to different layers.
- TCP segments and UDP datagrams are transport-layer structures carried by IP.
- Packet captures must be interpreted with awareness of capture location, timing, and visibility limits.

## Knowledge check

1. Which addresses are used by IP and Ethernet?
2. Why does a router normally replace the Ethernet frame when forwarding an IP packet?
3. What does TCP add that UDP does not guarantee?

## Historical evidence and limitations

- Evidence index: [`evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-networking.png`](../evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-networking.png)
- The archive does not contain the original task answers, flags, command history, exact completion date, or a personally authored walkthrough for this topic.
- Do not interpret this study note as proof of a new assessment, professional engagement, or independently reproduced lab result.

## References

- [Cloudflare — What Is a Network Packet?](https://www.cloudflare.com/learning/network-layer/what-is-a-packet/)
- [IETF RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html)
- [IETF RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768.html)
- [IETF RFC 826 — Ethernet Address Resolution Protocol (ARP)](https://www.rfc-editor.org/rfc/rfc826.html)
