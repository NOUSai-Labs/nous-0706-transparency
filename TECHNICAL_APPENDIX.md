# Technical Appendix — NOUS 0.706 LongMemEval Run

## 1) Scope
This appendix documents a transparency bundle for a NOUS LongMemEval result publication.

It is intended to let third parties inspect:
- prediction artifacts,
- judge outputs,
- repeat-run files,
- cryptographic hashes.

## 2) What this package contains
- Primary run predictions (`...full.jsonl`)
- Primary run judge outputs (`...eval-results-gpt-4o`)
- Two additional repeat prediction files (`...full-r2.jsonl`, `...full-r3.jsonl`)
- SHA256 checksums for all files in this package

## 3) Reported run metadata
- Architecture track: NOUS
- Variant: Spider v4 + Format Fix v1
- Loop model: Haiku
- Judge: GPT-4o
- Dataset size: 500
- Reported overall score: 0.706

## 4) Verification procedure
1. Clone/download this repository.
2. Run:
   ```bash
   cd artifacts
   shasum -a 256 -c SHA256SUMS.txt
   ```
3. Confirm every line reports `OK`.

## 5) Reproducibility posture
This release is a **traceability package**. It proves the posted artifacts are the same files used in the claim and can be independently inspected.

For full deterministic reproducibility, external factors still apply:
- provider-side model nondeterminism,
- evolving APIs and model versions,
- timing and infra variability,
- judge model behavior variance.

## 6) Integrity commitments
We explicitly avoid:
- benchmark answer-key injection,
- split/file-position special casing,
- hidden lookup-table shortcuts,
- routing logic keyed to known benchmark strings.

## 7) Caveats and scientific caution
- A single high run is not enough for robust conclusion.
- Repeat runs and variance bounds should accompany any claim.
- Where possible, paired A/B with fixed judge/config is preferred.

## 8) Suggested external audit checks
Independent reviewers can:
- inspect per-example prediction/label alignment,
- sample failure categories (reasoning/format/retrieval),
- compare repeat files for stability,
- validate that published top-line metrics match raw artifacts.

## 9) Why this is public
The goal is straightforward: if we post a score, we publish artifacts that let others verify it.
