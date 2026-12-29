# 08. HTTP in Detail: Requests, Responses, and Web Security

**Category:** Web and application protocols  
**Evidence source:** HTTP in Detail  
**Document type:** Independent technical study note with historical evidence context  
**Prepared:** 29 December 2026

> **Provenance and claim boundary:** The archived screenshot supports that the TryHackMe room title appeared in a Completed rooms view captured on 3 December 2026. It does not preserve the exact completion date or original walkthrough. This is an independently prepared educational note based on the public references below; it is not a recovered room solution and does not claim that the procedures described here were performed during the room.

HTTP is an application-level request/response protocol used by browsers, APIs, and other clients to exchange representations and perform resource operations.

## 1. Request and response model

An HTTP request contains a method, target URI or request target, protocol version, headers, and sometimes a message body. The server processes the request and returns a response with a status code, headers, and possibly a body. HTTP semantics are shared across HTTP versions even though the wire framing differs.
HTTP is commonly described as stateless: each request is interpreted independently at the protocol level. Applications can maintain state using cookies, tokens, server-side sessions, or other mechanisms.

## 2. Common methods

GET requests a representation of a resource and is intended to be safe. HEAD asks for response metadata without the representation body. POST submits data for processing. PUT creates or replaces the state of a target resource according to the server semantics. PATCH applies a partial modification. DELETE requests removal of a resource. OPTIONS describes communication options.
Method semantics matter for security. A state-changing operation should not be exposed through a method that clients, caches, crawlers, or security tools reasonably treat as safe. Servers must enforce authorization regardless of which method or client is used.

## 3. Status code classes

1xx is informational; 2xx indicates successful handling; 3xx indicates redirection; 4xx indicates a client-side problem; and 5xx indicates that the server failed to fulfil an apparently valid request. Specific codes have distinct meanings: for example, 200 OK, 201 Created, 204 No Content, 301/302 redirects, 400 Bad Request, 401 Unauthorized (authentication is required or failed), 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 429 Too Many Requests, and 500 Internal Server Error.
An HTTP status code does not fully describe application behaviour. Inspect headers, body, redirects, and server-side effects in the permitted environment.

## 4. Headers, cookies, and sessions

Headers carry metadata such as content type, accepted formats, cache directives, cookies, origin information, and security policies. Cookies can carry opaque session identifiers or preferences. A session identifier should be unpredictable, protected in transit, scoped appropriately, and invalidated on logout or expiry.
HTTPS uses TLS to protect the HTTP exchange in transit and authenticate the server based on certificate validation. HTTPS does not by itself prevent broken authorization, insecure business logic, malicious JavaScript, or server-side data exposure.

## 5. Web security review points

Check whether sensitive pages are served only after authorization, whether state-changing requests have appropriate CSRF protection, whether input is validated and encoded for its context, whether session cookies use suitable attributes, and whether errors disclose unnecessary detail.
When inspecting traffic with a proxy, use a local application or authorized training target. Record the request method, path, relevant header names, response status, and behaviour. Redact cookies, authorization headers, personal data, and secrets before sharing captures.

## Key takeaways

- HTTP defines request/response semantics; cookies and application logic add state.
- Methods and status codes have defined semantics.
- HTTPS protects transport confidentiality and server authentication but cannot fix application authorization flaws.

## Knowledge check

1. Why is HTTP described as stateless even when a website remembers a user?
2. What is the difference between 401 and 403?
3. Why is HTTPS not a substitute for access control?

## Historical evidence and limitations

- Evidence index: [`evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-networking.png`](../evidence/tryhackme/snapshots/2026-12-03/completed-rooms/completed-rooms-networking.png)
- The archive does not contain the original task answers, flags, command history, exact completion date, or a personally authored walkthrough for this topic.
- Do not interpret this study note as proof of a new assessment, professional engagement, or independently reproduced lab result.

## References

- [IETF RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
