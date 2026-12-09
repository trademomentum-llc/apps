# Design Addendum

The existing `design-spec.md` remains the canonical system design. This addendum records the 2026-11-30 dependency-security design decision without replacing that document.

## Dependency remediation boundaries

- Keep the production Rust API and source behavior unchanged; remediate affected crates through compatible `Cargo.lock` resolutions.
- Keep Promptfoo at the existing direct version and limit npm changes to transitive overrides for `glob`, `minimatch`, and `ip-address`.
- Prefer the smallest patched versions identified by current advisories over a broad Promptfoo or Rust dependency upgrade.
- Require clean lockfile audits and existing project tests as regression evidence. A pre-existing unrelated test failure is not a reason for an out-of-scope source change.

## Required project records

`AGENTS.md`, `requirements.md` (case-insensitive `REQUIREMENTS.md`), `DESIGN.md`, `TECHNICAL.md`, `CHANGELOG.md`, and `TODO.md` are root project records. Repository-local `.gitignore` negations prevent global ignore rules from hiding them.
