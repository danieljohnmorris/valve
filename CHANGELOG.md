# Changelog

## v0.2.0 — 2026-12-29

### Added
- Additive Cedar-style policy DSL frontend (`cedar.blood`) with `load_cedar_into` and `load_cedar`:
  - Supports `@id("...")`, `permit(...)` / `forbid(...)`, `principal` / `action` / `resource` (`==`, `in`, unconstrained), `when { ... }` / `unless { ... }` (`&&`, `||`, `!`, `==`, `!=`, `in`, `.contains(...)`, `principal.*` / `resource.*` / `context.*` attribute refs), and `//` / `/* */` comments.
  - Enforces strict bounded parsing (`MAX_CEDAR_BYTES`, `MAX_CEDAR_LINE_BYTES`, `MAX_CEDAR_TOKENS`, `MAX_CEDAR_POLICIES`, `MAX_CEDAR_DEPTH`, `MAX_CEDAR_EXPR_NODES`, `MAX_CEDAR_LIST_LEN`, `MAX_CEDAR_STR_LEN`, `MAX_CEDAR_IDENT_LEN`) and transactional staging before commit.
  - Compiles directly into `PolicyRule` + three-valued `Predicate` with fail-closed deny overrides and zero new host capabilities (`caps: []`).
- Expanded test suite to 15 tests covering Cedar DSL semantics, comments/escapes, expression operators, fail-closed `Indeterminate` handling, role-namespace spoofing rejection, and adversarial bounds/atomicity.

### Security
- Includes all ABAC/RBAC/ReBAC budget, proof memory, and incremental CSV scanning hardening from `7d4cfc8`.

## v0.1.0 — 2026-12-29
- Initial release: zero-capability (`caps: []`) RBAC, three-valued ABAC, tenant-scoped Zanzibar ReBAC, ReDoS-proof path/action matcher, and transactional CSV codec.
