# Contributing to `valve`

Contributions must preserve `valve`'s zero-capability (`caps: []`) purity, fail-closed authorization invariants, and cycle-safe graph traversal.

## Hard Engineering Rules

1. **Zero capabilities (`caps: []`) & zero FFI** — never add host capabilities (`Fs`, `Net`, `Clock`, `Env`, `Stdio`, `Process`) or C FFI to the core `valve` package. It must run identically on servers, CLIs, and WebAssembly with zero `Grant` lines.
2. **Fail closed everywhere** — missing attributes, type mismatches, empty request fields, unmatched policies, and exceeded graph/AST depth limits must always evaluate to `false` (denied) or an explicit `valve.Error`.
3. **Cycle & DoS safety** — all RBAC and ReBAC graph traversals must be iterative with explicit `visited` sets and bounded `max_depth`; all path/glob matching must be iterative and ReDoS-proof (no exponential backtracking).
4. **Strict tenant isolation** — domain-scoped roles and rules (`org_1`) must never leak across tenants (`org_2`); only explicit `"*"` domains match globally.
5. **Zero lint findings** — `blood check` and `blood lint` must pass cleanly.

## Local Verification Checklist

Before opening a pull request, run all gates with the pinned Blood toolchain (`v0.0.26`):

```sh
blood check
blood lint
blood test
BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 blood test --release
```

## Pull Request Style

- Keep PRs focused and atomic with clear commit messages.
- Include exact command outputs for `blood check`, `blood lint`, `blood test`, and scrubbed release tests in the PR description.
- Add adversarial regression tests for any authorization bypass, cycle, wildcard, or parser edge case.
- All contributions are licensed under MIT.
