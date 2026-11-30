# Technical Addendum

The existing `technical-spec.md` remains authoritative for implementation architecture. This addendum covers the local security remediation performed at baseline commit `2ea63ecbad877bc345f9ae24dbebe243e82edbb2`.

## Advisory-to-version mapping

| Ecosystem | Affected resolution | Patched resolution | Advisory |
| --- | --- | --- | --- |
| npm | `glob` 13.0.6 | 13.0.7 | GHSA-3g3m-2fjr-6pw4 |
| npm | `minimatch` 10.2.6 beneath updated `glob` | 11.0.1 | GHSA-g3hv-75wg-m249 |
| npm | `ip-address` 10.7.3 | 10.7.4 | GHSA-rxp7-6hxx-x8q5 |
| Rust | `ctutils` 0.4.0 | 0.4.4 | RUSTSEC-2026-0385 |
| Rust | `url` 2.5.8 | 2.5.9 | RUSTSEC-2026-0592 |
| Rust | `webpki-roots` 1.0.6 | 1.0.10 | RUSTSEC-2026-0381 |

`url` 2.5.9 also requires the compatible `form_urlencoded` 1.2.3 lockfile resolution. No Rust source or manifest constraint required modification.

## Verification commands

```sh
npm install --package-lock-only --ignore-scripts
npm audit --json
npm ci --ignore-scripts
npm run promptfoo:version
cargo audit --format json
cargo test --all-targets --locked
python3 -m unittest discover -s tests -p 'test*.py' -v
cargo build --locked
make regression
gitleaks dir --redact --report-format json --report-path <local-report> .
semgrep scan --config p/security-audit --config p/secrets --metrics=off --json .
```

Live GitHub reported zero open Dependabot, code-scanning, and secret-scanning alerts. The latest CodeQL analyses for Actions, Python, and Rust matched the baseline HEAD. Local npm and RustSec audits identified the dependency findings above; final scanner and test outcomes are recorded in the task artifact rather than represented as hosted results.
