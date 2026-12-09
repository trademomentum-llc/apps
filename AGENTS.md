# Repository Agent Guidance

## Scope

This repository contains the Morphlex/JStar Rust implementation, Python regression tooling, and a development-only Promptfoo security harness. Preserve existing human work and keep remediation narrowly scoped to verified findings.

## Security maintenance

- Treat live GitHub alerts and current scanner output as the source of truth.
- Run `npm audit` for `package-lock.json` and `cargo audit` for `Cargo.lock` after dependency changes.
- Keep GitHub Actions pinned to full commit SHAs and retain least-privilege workflow permissions.
- Never commit credentials or private key material. The existing `.gitignore` exceptions for required project records must remain intact.
- Preserve the immutable baseline in `requirements.md`; add only dated entries under `## Amendments`.

## Verification

Use the repository's existing checks:

```sh
cargo test --all-targets --locked
python3 -m unittest discover -s tests -p 'test*.py' -v
cargo build --locked
make regression
npm ci --ignore-scripts
npm run promptfoo:version
```

Do not describe a local change as published until it has separately been reviewed, committed, pushed, and verified on GitHub.
