# Security Policy

## Scope & Verification Boundary

- `valve` (`namespace valve`) is a pure-Blood, zero-capability (`caps: []`), zero-FFI authorization engine targeting Blood `v0.0.26` (pre-alpha).
- `valve` performs deterministic in-memory policy evaluation (ACL, multi-tenant RBAC, ABAC, and Zanzibar-style ReBAC). It does not perform authentication, token/JWT verification, or cryptography.
- Callers are responsible for authenticating subjects, normalizing untrusted URL paths before enforcement (e.g., resolving `..`, percent-encoding, and duplicate slashes), and protecting untrusted keys against HashDoS if exposing arbitrary user-supplied strings to policy maps.

## Audit Status

`valve` undergoes AI-assisted adversarial security reviews and automated checks. There has been no independent third-party human security audit.

## Reporting a Vulnerability

Report security issues privately via [GitHub Security Advisories](https://github.com/danieljohnmorris/valve/security/advisories/new).
