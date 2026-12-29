# 09. Nmap: Network Discovery and Service Enumeration

**Category:** Reconnaissance and network discovery  
**Evidence source:** Nmap  
**Document type:** Independent technical study note with historical evidence context  
**Prepared:** 29 December 2026

> **Provenance and claim boundary:** The archived screenshot supports that the TryHackMe room title appeared in a Completed rooms view captured on 3 December 2026. It does not preserve the exact completion date or original walkthrough. This is an independently prepared educational note based on the public references below; it is not a recovered room solution and does not claim that the procedures described here were performed during the room.

Nmap (Network Mapper) is a network exploration and security auditing tool. It helps identify reachable hosts, port states, services, and other characteristics within an explicitly authorized scope.

## 1. What Nmap can help establish

Nmap can perform host discovery, port scanning, service/version detection, operating-system fingerprinting, and additional checks through its scripting engine. The output is an observation from the scanning vantage point and should be interpreted in context.
A scan does not prove that a host is vulnerable. A port marked open means a service is accepting traffic or responding in a way consistent with an open port; further validation is needed to determine configuration, exposure, and risk.

## 2. Understand port states

Open means an application is accepting connections or packets on that port. Closed means the host responded but no application is listening there. Filtered means Nmap cannot determine whether the port is open or closed because a filter or network obstacle blocks its probes. Unfiltered means the port is accessible to Nmap probes but the tool cannot decide whether it is open or closed. Combined states express ambiguity.
Port states describe what Nmap can infer from the current location and scan method. The same port may appear differently from an internal network and from the Internet.

## 3. A safe local example

For a first check on a machine you control, a scan limited to the loopback interface avoids sending probes to third-party hosts. Example: `nmap -sV 127.0.0.1`. This requests service/version detection against the local host only. Review the output and stop if you do not understand the target specification.
For a training network, replace the loopback address only with the exact lab target address provided by the platform and only within that lab's rules. Do not scan public ranges, campus networks, employer networks, or neighbours' devices without written authorization.

## 4. A professional reconnaissance workflow

Confirm written scope and exclusions. Record the approved target list and time window. Begin with the least intrusive discovery appropriate to the objective. Enumerate only the ports and services relevant to the assessment. Validate service identities carefully. Record tool version, options, time, source network, target, and output. Stop when the scope or expected system behaviour is unclear.
Prioritize findings by exposure and business context rather than by port number alone. A service can be intentionally exposed; an unusual port is not automatically a vulnerability.

## 5. Reporting and limitations

Report the host, port, protocol, observed state, identified service and version (if detected), scan vantage point, exact command or configuration, timestamp, and any uncertainty. Explain why the service matters and recommend defensive steps such as removing unnecessary exposure, patching, restricting management access, or monitoring.
OS fingerprinting and version detection are probabilistic. Firewalls, proxies, NAT, load balancers, and service banners can affect results. Corroborate important claims with authorized service-side evidence.

## Key takeaways

- Nmap is a discovery and auditing tool, not a vulnerability verdict.
- Port states describe observations from the scan vantage point.
- Scope, rate, target selection, and evidence handling must be controlled.

## Knowledge check

1. What is the difference between open and filtered?
2. Why can the same port appear differently from two network locations?
3. What details make an Nmap result reproducible?

## Historical evidence and limitations

- Evidence index: [`evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-page-01.png`](../evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-page-01.png)
- The archive does not contain the original task answers, flags, command history, exact completion date, or a personally authored walkthrough for this topic.
- Do not interpret this study note as proof of a new assessment, professional engagement, or independently reproduced lab result.

## References

- [Nmap Project — Reference Guide](https://nmap.org/book/man.html)
- [Nmap Project — Host Discovery](https://nmap.org/book/man-host-discovery.html)
- [Nmap Project — Port Scanning Overview](https://nmap.org/book/port-scanning.html)
