# valve

[![CI](https://github.com/danieljohnmorris/valve/actions/workflows/ci.yml/badge.svg)](https://github.com/danieljohnmorris/valve/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-valve-dc1f3a)](https://danieljohnmorris.github.io/valve/)
[![blood.so](https://img.shields.io/badge/blood.so-listed-dc1f3a)](https://blood.so/project/danieljohnmorris--valve/?utm_source=github&utm_medium=badge)
[![Blood](https://img.shields.io/badge/blood-0.0.26-8B0000)](https://blood-lang.org)
[![Capabilities](https://img.shields.io/badge/caps-none%20(%5B%5D)-brightgreen)](./package.blood)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

**Zero-capability (`caps: []`), pure-Blood RBAC, ABAC, and Google Zanzibar-style ReBAC authorization engine for [Blood](https://github.com/anomalyco/blood) (`v0.0.26`).**

`valve` performs deterministic, in-memory authorization evaluation with **zero host capabilities** and **zero FFI** required in `package.blood`.

- **Documentation (v0.3.0):** [danieljohnmorris.github.io/valve/](https://danieljohnmorris.github.io/valve/) · [Coming from Casbin / Cedar / SpiceDB](https://danieljohnmorris.github.io/valve/from-casbin.html)

## Features

- **Zero host capabilities (`caps: []`):** Pure in-memory computation—no filesystem, network, clock, or FFI grants required.
- **Indexed multi-tenant RBAC (`RoleGraph`):** Transitive role inheritance with enforced `role:` namespace separation, O(1) link deduplication, adjacency-indexed BFS with independent depth/visited/edge-work budgets, fail-closed on incomplete closure, and `role_chain_explain`.
- **Three-valued ABAC (`Predicate` + `AttrBag`):** Bounded-depth, bounded-node, bounded-payload attribute predicates (`Eq`, `Neq`, `Lt`, `Lte`, `Gt`, `Gte`, `Contains`, `And`, `Or`, `Not`) with strict `Match` / `NoMatch` / `Indeterminate` semantics and step budgets enforced even on standalone `eval_predicate` calls.
- **Indexed, tenant-scoped Zanzibar ReBAC (`RebacGraph`):** Typed `EntityRef` (`kind:id`) tuples indexed by `(tenant, object, relation)` so unrelated tenants' tuples are never scanned during `check_explain` or `list_objects`, shared `Implies` and typed `TupleToUserset` schema rewrites, explicit opt-in direct public wildcards (`set_public_wildcards(true)`), structured `ProofStep` traces, explicit `RebacOutcome`, and fallible `list_objects` (never silently truncates).
- **Field-specific selectors & ReDoS-proof matcher:** Install-time validated selectors for subjects, domains, canonical path patterns (`/api/v1/*`, `/orgs/:org_id/members`), opaque object IDs, and iterative worst-case `O(N * M)` action globs (`read:*`).
- **Conflict resolution & explainability:** `DenyOverrides` (default), `AllowOverrides`, and `PriorityOrder`, with allocation-lean `enforce` and full-trace `enforce_explain`.
- **Transactional Cedar-style policy DSL (`load_cedar_into` / `load_cedar`):** Additive policy frontend supporting `@id("...")`, `permit(...)` / `forbid(...)`, `principal` / `action` / `resource` (`==`, `in`, unconstrained), `when { ... }` / `unless { ... }` (`&&`, `||`, `!`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `has`, `.contains(...)`, `principal.*` / `resource.*` / `context.*` refs), `//` and `/* */` comments, and strict bounded parsing compiling directly into `PolicyRule` + three-valued `Predicate` with fail-closed deny overrides.
- **Transactional CSV interchange (`load_csv` / `dump_csv`):** Strict 6-field `p` and 4-field `g` records with pre-commit staging, collision-safe ID allocation, and infallible commit. `dump_csv` refuses to silently strip ABAC conditions, non-zero priorities, or non-default strategies.

## Install

```sh
blood pkg add github:danieljohnmorris/valve@v0.3.0
```

Or in `package.blood`:

```blood
deps: [
    Dep {
        name: "valve"
        source: .Git { url: "https://github.com/danieljohnmorris/valve.git", tag: "v0.3.0" }
        caps: []
    }
]
```

## Quick start

### Multi-tenant RBAC + ABAC (`Enforcer`)

```blood
let e = valve.Enforcer.new()
e.add_role("alice", "role:admin", "org_1")?
e.add_role("role:admin", "role:editor", "org_1")?

e.add_policy(valve.PolicyRule.allow("p1", valve.PolicyTarget {
    subject: "role:editor"
    domain: "org_1"
    object: "/docs/*"
    action: "write"
}))?
e.add_policy(valve.PolicyRule.deny("p2", valve.PolicyTarget {
    subject: "alice"
    domain: "org_1"
    object: "/docs/locked"
    action: "write"
}))?

assert e.enforce(valve.Request.of(valve.PolicyTarget {
    subject: "alice"
    domain: "org_1"
    object: "/docs/spec"
    action: "write"
}))

let denied = e.enforce_explain(valve.Request.of(valve.PolicyTarget {
    subject: "alice"
    domain: "org_1"
    object: "/docs/locked"
    action: "write"
}))
assert !denied.allowed
assert denied.matched_rule_id == .Some("p2")
```

### Tenant-scoped Zanzibar ReBAC (`RebacGraph`)

```blood
let g = valve.RebacGraph.new()
let alice = valve.EntityRef.new("user", "alice")
let team_eng = valve.EntityRef.new("team", "eng")
let folder_specs = valve.EntityRef.new("folder", "specs")
let doc42 = valve.EntityRef.new("doc", "42")

g.add_rule(.Implies { object_type: "doc", from_relation: "editor", grants_relation: "viewer" })?
g.add_rule(.TupleToUserset {
    object_type: "doc"
    relation: "editor"
    tupleset_relation: "parent"
    parent_type: "folder"
    computed_relation: "editor"
})?

g.add_tuple(valve.Tuple.direct("acme", team_eng, "member", alice))?
g.add_tuple(valve.Tuple.userset("acme", folder_specs, "editor", team_eng, "member"))?
g.add_tuple(valve.Tuple.direct("acme", doc42, "parent", folder_specs))?

assert g.check("acme", alice, "viewer", doc42)
assert !g.check("other_corp", alice, "viewer", doc42)
```

## Security model & trust boundaries

- **Fail-closed evaluation:** Unmatched requests, invalid/wildcard concrete fields, non-canonical paths (`..`, `.`, `//`, `\`, `?`, `#`), concrete subjects using the reserved `role:` prefix, RBAC depth/visited/edge exhaustion, and indeterminate conditional `Deny` predicates (under **all** combining strategies, including `AllowOverrides` and `PriorityOrder`) all evaluate to `allowed: false`.
- **Three-valued ABAC:** Missing attributes, incompatible `AttrValue` variants, oversized attribute payloads, or evaluation step overflow return `PredicateResult.Indeterminate`. `Not(Indeterminate)` remains `Indeterminate`.
- **Caller responsibilities (authentication & provenance):** `valve` evaluates supplied facts; it does not authenticate principals or verify attribute provenance. Callers must authenticate `request.subject` and `request.domain`, normalize/percent-decode URL paths before calling `valve`, and ensure security-sensitive `subject_attrs`, `resource_attrs`, and `env_attrs` come from trusted sources rather than untrusted request input.
- **ReBAC schema trust boundary:** Tuples are strictly tenant-isolated (both logically and via per-tenant index keys), while `RelationRule` rewrite schemas are shared across the `RebacGraph` instance. Use separate `RebacGraph` instances if tenants administer independent schemas.
- **CSV interchange scope:** `load_csv` / `dump_csv` are a basic ACL/RBAC policy interchange format (not a full `Enforcer` snapshot: custom policy IDs and `RoleGraph` traversal limits are not encoded in CSV). Store ABAC or custom-strategy policies in structured storage.

## API overview

| Module | Key types & functions |
| :--- | :--- |
| [enforcer.blood](./enforcer.blood) | `Enforcer`, `PolicyTarget`, `PolicyRule`, `Request`, `Decision`, `enforce`, `enforce_explain`, `batch_enforce` |
| [rbac.blood](./rbac.blood) | `RoleGraph`, `RoleLink`, `RoleChainOutcome`, `with_limits`, `with_work_limits`, `inherited_roles`, `role_chain_explain` |
| [abac.blood](./abac.blood) | `AttrBag`, `AttrValue`, `ValueRef`, `Predicate`, `PredicateResult`, `validate_predicate`, `eval_predicate` |
| [rebac.blood](./rebac.blood) | `RebacGraph`, `EntityRef`, `Tuple`, `RelationRule`, `ProofStep`, `RebacOutcome`, `set_public_wildcards`, `check`, `check_explain`, `list_objects` |
| [matcher.blood](./matcher.blood) | `is_canonical_path`, `is_valid_path_pattern`, `match_object`, `match_action`, `match_domain` |
| [cedar.blood](./cedar.blood) | `load_cedar_into`, `load_cedar`, `MAX_CEDAR_BYTES`, `MAX_CEDAR_TOKENS`, `MAX_CEDAR_POLICIES`, `MAX_CEDAR_DEPTH`, `MAX_CEDAR_EXPR_NODES` |
| [codec.blood](./codec.blood) | `load_csv`, `dump_csv`, `MAX_CSV_BYTES`, `MAX_CSV_RECORDS` |
| [error.blood](./error.blood) | `ROLE_PREFIX`, `Error`, `Effect`, `CombineStrategy` |

## Benchmarks

Measured with `blood run --release` on Apple M3 Max (single-threaded, `blood 0.0.26`):

| Workload | Throughput | Latency |
| :--- | ---: | ---: |
| **ABAC `enforce`** (3-clause three-valued predicate + `/docs/:id`) | **~2,720,000 ops/s** | ~0.37 µs/op |
| **Zanzibar ReBAC 4-hop `check`** (503 tuples across 501 tenants) | **~1,084,000 ops/s** | ~0.92 µs/op |
| **Multi-tenant RBAC `enforce`** (50 rules, 3-hop role chain, `/docs/*`) | **~144,000 ops/s** | ~6.9 µs/op |

## Verification

```sh
blood check --all-errors
blood lint
blood test
BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 blood test --release
```

## Contributing & Security

- See [CONTRIBUTING.md](./CONTRIBUTING.md) for local verification requirements and PR guidelines.
- See [SECURITY.md](./SECURITY.md) for vulnerability reporting.

## License

MIT — Copyright (c) 2026 Daniel John Morris
