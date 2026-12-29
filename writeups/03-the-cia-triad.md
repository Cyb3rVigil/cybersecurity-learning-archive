# 03. The CIA Triad: Confidentiality, Integrity, and Availability

**Category:** Information security fundamentals  
**Evidence source:** The CIA Triad  
**Document type:** Independent technical study note with historical evidence context  
**Prepared:** 29 December 2026

> **Provenance and claim boundary:** The archived screenshot supports that the TryHackMe room title appeared in a Completed rooms view captured on 3 December 2026. It does not preserve the exact completion date or original walkthrough. This is an independently prepared educational note based on the public references below; it is not a recovered room solution and does not claim that the procedures described here were performed during the room.

The CIA triad is a foundational model for describing three security objectives: protecting information from unauthorized disclosure, preventing unauthorized or improper modification, and ensuring reliable access when needed.

## 1. Confidentiality

Confidentiality means information is accessible only to authorized people, processes, or systems. A breach can expose personal information, credentials, business plans, source code, or sensitive operational data.
Common controls include least-privilege access, strong authentication, encryption in transit and at rest, secure key management, data classification, and careful handling of exports and backups. Encryption helps protect confidentiality, but it does not replace authorization: a user who legitimately decrypts data may still have too much access.

## 2. Integrity

Integrity means information and systems are protected against unauthorized or improper changes. A tampered payroll record, altered configuration, modified software update, or falsified audit log is an integrity problem.
Controls include role-based permissions, change approvals, cryptographic hashes or message authentication where appropriate, digital signatures, database constraints, audit logs, version control, and tested backups. A hash can help detect a change when the expected hash is protected; it does not prove that the original content was trustworthy.

## 3. Availability

Availability means authorized users can access systems and information when required. Denial-of-service, ransomware, power failures, hardware faults, accidental deletion, and expired certificates can affect availability.
Controls include resilient architecture, capacity planning, backups, redundancy, recovery procedures, patching, monitoring, and tested incident response. A backup is only useful if restoration works and the recovered data is sufficiently current.

## 4. Applying the model to one service

Consider an online student portal. Confidentiality requires that one student cannot read another student's records. Integrity requires that grades cannot be changed by unauthorized users and that approved changes are traceable. Availability requires that students and staff can access the portal during required periods.
One control can support more than one objective. For example, multi-factor authentication helps protect confidentiality and integrity, while tested backups support availability and can also help restore integrity after destructive changes.

## 5. Risk analysis with the CIA triad

For each important asset, identify the likely threat, the security objective affected, the business impact, the current control, and the remaining risk. Do not assume every system needs identical controls; the right balance depends on data sensitivity, business criticality, threat likelihood, and recovery requirements.
The CIA triad is a useful starting model, not a complete security architecture. Authenticity, accountability, privacy, safety, and non-repudiation may also matter depending on the system.

## Key takeaways

- Confidentiality controls disclosure; integrity controls unauthorized change; availability controls reliable access.
- Security controls can support more than one CIA objective.
- The correct control set depends on the asset and its risk context.

## Knowledge check

1. Give one example of a confidentiality failure and one integrity failure.
2. Why are restore tests important for availability?
3. Can one control contribute to multiple CIA objectives?

## Historical evidence and limitations

- Evidence index: [`evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-page-11.png`](../evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-page-11.png)
- The archive does not contain the original task answers, flags, command history, exact completion date, or a personally authored walkthrough for this topic.
- Do not interpret this study note as proof of a new assessment, professional engagement, or independently reproduced lab result.

## References

- [NIST NCCoE — Data Integrity: Detecting and Responding to Ransomware and Other Destructive Events (CIA triad definitions)](https://www.nccoe.nist.gov/publication/1800-26/VolA/1800-26A.html)
