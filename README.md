# NOUS 0.706 Transparency Release

This repository publishes the artifact bundle behind a reported **0.706 overall** LongMemEval run.

## Headline run
- System: **NOUS**
- Loop model: **Haiku**
- Judge: **GPT-4o**
- Variant: **Spider v4 + Format Fix v1**
- Dataset size: **500**
- Reported overall: **0.706**

## Included artifacts
Inside `artifacts/`:
- `engram-nous-haiku-formatfix-v1-full.jsonl` (primary run predictions)
- `engram-nous-haiku-formatfix-v1-full.jsonl.eval-results-gpt-4o` (judge outputs)
- `engram-nous-haiku-formatfix-v1-full-r2.jsonl` (repeat run)
- `engram-nous-haiku-formatfix-v1-full-r3.jsonl` (repeat run)
- `SHA256SUMS.txt`

## Verify integrity
```bash
cd artifacts
shasum -a 256 -c SHA256SUMS.txt
```

## Transparency policy
- We publish raw run artifacts and hashes, not only top-line scores.
- We report repeats and variance, not only best-of runs.
- We do **not** use answer-key lookup or benchmark-specific hardcoding.

See `TECHNICAL_APPENDIX.md` for protocol details and caveats.
