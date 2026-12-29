# 13. OWASP Broken Access Control: Concepts, Testing, and Mitigation

**Category:** Web application security  
**Evidence source:** OWASP Broken Access Control (LinkedIn activity reference)  
**Document type:** Independent technical study note with historical evidence context  
**Prepared:** 29 December 2026

> **Provenance and claim boundary:** The supplied LinkedIn activity export contains a reference to this topic, but the exact post URL and original lab walkthrough were not recovered. This is an independently prepared educational note based on the public references below; it is not a vulnerability report and does not claim a target-specific finding.

Broken access control occurs when an application does not correctly enforce which authenticated or unauthenticated actors may access a resource or perform an action.

## 1. Authentication versus authorization

Authentication answers “who is making the request?” Authorization answers “is this identity allowed to perform this action on this resource in this context?” A user can be correctly authenticated and still be unauthorized to view another user's invoice, modify a different account, or access an administrator function.
Access-control decisions should be enforced by trusted server-side components. Hiding a button or menu in the browser does not enforce permission because an HTTP request can be constructed independently of the normal interface.

## 2. Common access-control failure patterns

Horizontal privilege escalation occurs when one ordinary user accesses another user's resources. Vertical privilege escalation occurs when a lower-privileged user performs an action reserved for a higher role. Insecure direct object reference (IDOR) is a common pattern where changing or guessing an object identifier exposes data or actions without a proper ownership check.
Other failure patterns include missing authorization on API methods, force browsing to restricted routes, trusting client-supplied role metadata, inconsistent checks across endpoints, and incorrect tenant boundaries in multi-tenant applications.

## 3. Access-control design principles

Deny by default: grant access only where an explicit rule allows it. Least privilege: give each actor only the permissions needed for the task. Validate authorization on every request, including background and API requests. Enforce object ownership and tenant boundaries at the data or domain layer. Centralize policy logic where practical and test the actual deployed configuration.
Role-Based Access Control (RBAC) grants permissions through roles. Attribute-Based Access Control (ABAC) considers attributes of the subject, object, action, and environment. Relationship-Based Access Control (ReBAC) evaluates relationships such as ownership or membership. Applications may combine these models.

## 4. Safe authorization test matrix

In an application you own or a permitted lab, create separate test identities for an unauthenticated visitor, User A, User B, and an administrator. Identify one resource owned by User A and one restricted administrative action. For each identity, test the intended read, update, delete, and administrative operations using the documented application interface or approved test proxy.
Expected results should be explicit: User A may access User A's permitted resource; User B must not access User A's private resource; an unauthenticated visitor must not access protected resources; and ordinary users must not perform administrator-only actions. Record status codes and server-side effects, not just whether the page appeared to load.
Do not test against real user accounts or third-party applications without written authorization. Do not access, modify, download, or retain data belonging to other people.

## 5. Mitigation and verification

Implement authorization in trusted server-side code. Check permissions on every relevant request and object. Prefer explicit deny-by-default policy. Use consistent middleware or policy components, but test the actual rules. Validate ownership and tenant ID from trusted server-side context rather than trusting a client-supplied identifier.
Add unit and integration tests for allowed and denied cases, including direct API calls. Log authorization failures with enough context for investigation without storing secrets. Alert on repeated or unusual access-denied patterns. Review access-control logic whenever new endpoints, object types, roles, or workflows are introduced.

## 6. Evidence and disclosure

A useful authorized report identifies the asset and scope, the actor role, the requested action, the expected policy, the actual result, the minimal evidence, the impact, and a recommended fix. Use synthetic records and redact identifiers in public examples.
The available personal archive contains a LinkedIn activity reference to this topic, but no exact post URL, lab walkthrough, target-specific finding, or verified exploit evidence. This document is a general study note, not a claim that a specific Broken Access Control vulnerability was discovered.

## Key takeaways

- Authentication and authorization solve different problems.
- Access checks must be server-side, consistent, and applied to every relevant request.
- Use a role-and-resource test matrix to verify both allowed and denied cases.

## Knowledge check

1. Explain horizontal versus vertical privilege escalation.
2. Why is hiding a UI control not sufficient authorization?
3. What should be included in a safe access-control test matrix?

## Historical evidence and limitations

- Related archive reference: [`social-sources/linkedin-activity-index.md`](../social-sources/linkedin-activity-index.md)
- The archive does not contain the original task answers, flags, command history, exact completion date, or a personally authored walkthrough for this topic.
- Do not interpret this study note as proof of a new assessment, professional engagement, or independently reproduced lab result.

## References

- [OWASP Top 10:2025 — A01 Broken Access Control](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/)
- [OWASP Cheat Sheet Series — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
