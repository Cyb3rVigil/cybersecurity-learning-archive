# 07. DNS in Detail: Resolution, Records, and Security

**Category:** Networking and name resolution  
**Evidence source:** DNS in Detail  
**Document type:** Independent technical study note with historical evidence context  
**Prepared:** 29 December 2026

> **Provenance and claim boundary:** The archived screenshot supports that the TryHackMe room title appeared in a Completed rooms view captured on 3 December 2026. It does not preserve the exact completion date or original walkthrough. This is an independently prepared educational note based on the public references below; it is not a recovered room solution and does not claim that the procedures described here were performed during the room.

The Domain Name System (DNS) is a distributed naming system that allows applications and users to locate network resources using domain names instead of memorizing IP addresses.

## 1. DNS hierarchy and resolution

DNS is hierarchical. A resolver can query the DNS hierarchy to obtain an answer. The root zone delegates to top-level domains such as .com or .in; a top-level domain delegates to authoritative name servers for a domain; authoritative servers publish records for names within their zones.
A stub resolver on a client usually asks a configured recursive resolver for an answer. The recursive resolver performs the necessary queries, follows referrals, and caches results according to their time-to-live (TTL). Cached answers reduce latency and load but can remain in use until their TTL expires.

## 2. Common DNS record types

A records map a name to an IPv4 address. AAAA records map a name to an IPv6 address. CNAME records alias one name to another canonical name. MX records identify mail exchangers. NS records identify authoritative name servers. TXT records carry text data often used for domain verification and email authentication policies. PTR records support reverse lookup. SOA records contain zone-level administrative information.
A record type is not a guarantee that the target service is secure or reachable. DNS answers identify names and data; applications still need to establish connections and validate service identity.

## 3. UDP, TCP, and DNS transport

DNS commonly uses UDP port 53 for ordinary queries, but TCP port 53 is also important, including for zone transfers and cases where responses require TCP. DNS implementations and operational requirements can involve both transports. Do not simplify DNS into “UDP only.”
Encrypted DNS transports such as DNS over TLS or DNS over HTTPS protect the client-to-resolver exchange from some forms of observation or interference on that path. They do not automatically encrypt all DNS traffic between every resolver and authoritative server.

## 4. DNS security considerations

Risks include cache poisoning, spoofed responses, unauthorized zone transfers, dangling records, domain takeover caused by stale records, DNS tunnelling, domain generation algorithms, and misuse of TXT or other records. DNSSEC adds origin authentication and data integrity for signed DNS data, but it does not provide confidentiality for DNS queries.
Defenses include restricting zone transfers, using secure and maintained authoritative services, validating DNSSEC where appropriate, monitoring unusual query patterns, removing stale records, protecting registrar accounts with MFA, and reviewing subdomain ownership.

## 5. A safe troubleshooting workflow

Confirm the exact hostname and expected record type. Query the configured resolver, compare with an authoritative answer if needed, inspect TTL and delegation, and then test connectivity to the returned address. Record the query, response code, answer, resolver, and time.
For learning, use your own domain, a local test zone, or a deliberately provided lab. Do not attempt zone transfers or other intrusive enumeration against third-party domains without explicit authorization.

## Key takeaways

- DNS is hierarchical and distributed; recursive resolvers cache answers.
- A, AAAA, CNAME, MX, NS, TXT, PTR, and SOA records serve different purposes.
- DNS uses both UDP and TCP; DNSSEC is not encryption.

## Knowledge check

1. What is the difference between a recursive resolver and an authoritative name server?
2. Why does DNS use TTL values?
3. What security property does DNSSEC provide, and what does it not provide?

## Historical evidence and limitations

- Evidence index: [`evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-networking.png`](../evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-networking.png)
- The archive does not contain the original task answers, flags, command history, exact completion date, or a personally authored walkthrough for this topic.
- Do not interpret this study note as proof of a new assessment, professional engagement, or independently reproduced lab result.

## References

- [IETF RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034.html)
- [IETF RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035.html)
