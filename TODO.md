# NNOS on TP-HCF - TODO

## Immediate Actions

### T-Diagram Stabilization

#### [DONE] Root Cause Identified and Fixed (2026-05-30)

**Issue:** 1-byte codegen divergence between jstar2 and jstar3 at offset 0x1c8b.

**Root cause:** `string_data_len` was used before declared in compiler.jstr.
- Line 909: `store data_len into string_data_len` (use)
- Line 1090: `global string_data_len` (declaration)

The self-hosted compiler's single-pass lookup failed, reading garbage from
`var_offset[-1]`. This produced offset 0 in jstar2 and offset 103 in jstar3.

**Fix:** Moved `global string_data_len` to line 35 (before first use).

**Verification:**
- jstar2 == jstar3 (70,925 bytes, byte-identical)
- jstar3 == jstar4 (stable fixpoint at generation 2)
- `test_t_diagram_fixpoint` passes without workaround

---

## NNOS Ports (Ready for Commit)

### Validation Module
- [ ] Commit validation port
- [ ] Add tests for TP-HCF integration

### Morph Module
- [ ] Commit morph port
- [ ] Integrate with Morphlex pipeline

### Morphlex Pipeline
- [ ] Commit full Morphlex with LLM
- [ ] Document training data requirements

### LDS Sensor Fusion
- [ ] Integrate into Morphlex pipeline
- [ ] Test with real sensor data

## Audio Processing Pipeline

### Berktay Pre-Distortion
- [ ] Port nnos_berktay_predistortion
- [ ] Integrate with audio pipeline
- [ ] Test with ultrasonic transducers

### Neural Analyzer
- [ ] Port nnos_neuro_analyzer
- [ ] Connect to MorphlexLLM
- [ ] Test pattern recognition

## System Integration

### Daemon Coordination
- [ ] Connect ConvergenceManager to LLM training
- [ ] Add SITREP reporting for training jobs
- [ ] Implement AAR for training completion

### Security Hardening
- [ ] Enable GuardianAgent for LLM outputs
- [ ] Add threat detection for model poisoning
- [ ] Implement secure model checkpointing

## Documentation

- [ ] Update CUSTOM_LLM_PLAN.md with current status
- [ ] Add T-Diagram debugging guide
- [ ] Document daemon setup and monitoring

---

## Status Legend

- [DONE] Complete
- [!] In Progress / Partial
- [X] Not Started / Blocked
- [~] In Review

---

**Priority:** T-Diagram stabilization → NNOS ports → Audio pipeline → System integration

**2026-05-31 Compiler Update:** Pulled jstar4 fixpoint. JStar 4 and JStar 5 are now byte-identical (SHA256 d510be40bea44ece8442e66289e39a4f5a89822307316ed80ca84ad969187dc1). Full self-host T-diagram validated through generation 4/5. Critical foundation for sovereign J* work. KDB 2026-05-31-06.

**Architectural Scope (2026-05-31):** Jasterish = sovereign foundation + Neural Engine + proprietary Denominators mechanisms. Not the entire OS. Pragmatic layers allowed in other languages. See KDB 2026-05-31-07.

## CodeQL Command-Execution Hardening

- [x] Trace alerts 171 through 176 to their CLI and environment inputs.
- [x] Implement fail-closed executable, architecture, corpus, and key-path controls.
- [x] Add and pass malicious-input regression tests.
- [x] Pin the advanced CodeQL workflow actions to verified commit SHAs.
- [x] Run Semgrep and current-tree Gitleaks scans.
- [ ] Commit and publish the branch after user review.
- [ ] Confirm GitHub CodeQL closes alerts 171 through 176 on the published commit.
- [ ] Separately classify the eight redacted historical Gitleaks matches in four removed dataset files before deciding whether Git history must be rewritten.

## 2026-11-30 Local Dependency Security Remediation

- [x] Verify the exact repository, default branch, HEAD, and live open-alert state.
- [x] Audit npm and Rust lockfiles, source patterns, workflows, and current-tree secrets.
- [x] Apply minimal patched npm overrides and targeted Rust lockfile updates.
- [x] Keep the six root project records visible despite global ignore rules.
- [ ] Review and publish the local remediation through a separately authorized workflow.
- [ ] Re-run live GitHub alerts after any future publication; local scans do not mutate hosted alert state.
