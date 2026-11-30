# System/apps — Requirements


> **IMMUTABLE BASELINE** — Do not rewrite this document.
> Policy: `Structure/spec-immutability/` · Enforce: `python3 Structure/spec-immutability/scripts/check_specs.py`
> Changes after seal: **amend only** under `## Amendments` (append). Never replace the body above `<!-- SPEC-BASELINE-END -->`.

## Objective
Application collection workspace under the System tree for sovereign apps that are not NeuroDiOS kernel/core.

<!-- SPEC-BASELINE-END -->

## Amendments

_No amendments yet. Append new entries below this line only. Do not edit the baseline above the marker._

### 2026-09-02: Command-Execution Boundaries

1. Regression and provenance utilities shall reject unsupported executable,
   architecture, script, corpus, and signing-key selections before process
   creation.
2. Caller-selected corpus and private-key paths shall not be placed in child
   process command arrays.
3. Private signing keys shall remain outside the repository.
4. Third-party GitHub Actions shall be pinned to verified full commit SHAs.

### 2026-11-30: Dependency Vulnerability Remediation

1. The npm lockfile shall resolve `glob` 13.0.7 or later, `minimatch` 11.0.1 or later, and `ip-address` 10.7.4 or later to clear GHSA-3g3m-2fjr-6pw4, GHSA-g3hv-75wg-m249, and GHSA-rxp7-6hxx-x8q5.
2. The Rust lockfile shall resolve `ctutils` 0.4.4 or later, `url` 2.5.9 or later, and `webpki-roots` 1.0.10 or later to clear RUSTSEC-2026-0385, RUSTSEC-2026-0592, and RUSTSEC-2026-0381.
3. Remediation shall preserve existing source behavior, use compatible dependency ranges, and be evaluated with the existing project tests and dependency audits.
