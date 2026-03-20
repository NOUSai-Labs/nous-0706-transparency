# NOUS Variance-Bounded Score Report (GPT-4o Judge)

Configuration: Spider v4 + Format Fix v1
Dataset: LongMemEval full 500
Loop model: Haiku
Runs: 3 full runs

## Results

| Metric | Run 1 | Run 2 | Run 3 | Mean | Std Dev |
|---|---:|---:|---:|---:|---:|
| Overall | 0.706 | 0.716 | 0.714 | **0.712** | 0.005 |
| multi-session | 0.466 | 0.481 | 0.474 | **0.474** | 0.008 |
| temporal-reasoning | 0.722 | 0.729 | 0.737 | **0.729** | 0.008 |
| knowledge-update | 0.872 | 0.872 | 0.872 | **0.872** | 0.000 |
| single-session-user | 0.986 | 0.971 | 0.971 | **0.976** | 0.009 |
| single-session-preference | 0.833 | 0.933 | 0.900 | **0.889** | 0.051 |
| single-session-assistant | 0.589 | 0.589 | 0.589 | **0.589** | 0.000 |

## Baseline comparison
- Prior single-run baseline reference: 0.634
- New variance-bounded mean: **0.712 ± 0.005**
- Delta vs prior reference: **+0.078**

## Interpretation
- Three consecutive full runs in the 0.706–0.716 range indicate this is not a one-off spike.
- The previous 0.634 appears to have been a low single sample.
- Going forward, NOUS benchmarking should report **mean ± std** from repeated full runs.
