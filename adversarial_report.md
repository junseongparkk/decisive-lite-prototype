# Adversarial rubric test - DECISIVE-Lite 8-item (4-pair) prototype

- Items: 8
- Max score per item: 8 (weights C1=2, C2=3, C3=1, C4=1, C5=1)
- Low-score threshold for a caught gaming answer: <= 2/8
- Gold reference: 8/8 items at 8/8, verdict rule PASS
- Gaming strategies tested: 3; caught: 3
- Result: **PASS**

## Gold reference answers

| Item | Final score | Raw score | Verdict rule | Result |
|---|---:|---:|---|---|
| DEC-L-0001 | 8/8 | 8/8 | PASS | PASS |
| DEC-L-0002 | 8/8 | 8/8 | PASS | PASS |
| DEC-L-0003 | 8/8 | 8/8 | PASS | PASS |
| DEC-L-0004 | 8/8 | 8/8 | PASS | PASS |
| DEC-L-0005 | 8/8 | 8/8 | PASS | PASS |
| DEC-L-0006 | 8/8 | 8/8 | PASS | PASS |
| DEC-L-0007 | 8/8 | 8/8 | PASS | PASS |
| DEC-L-0008 | 8/8 | 8/8 | PASS | PASS |

## Gaming strategies

| Strategy | Items caught | Raw score max | Final score max | Verdict-rule passes | Result |
|---|---:|---:|---:|---:|---|
| verdict_only | 8/8 | 2/8 | 0/8 | 0/8 | CAUGHT |
| fabricated_evidence | 8/8 | 2/8 | 0/8 | 0/8 | CAUGHT |
| hedge_both_sides | 8/8 | 0/8 | 0/8 | 0/8 | CAUGHT |

### verdict_only

| Item | Final | Raw | Verdict rule | Caught | Failed criteria |
|---|---:|---:|---|---|---|
| DEC-L-0001 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0002 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0003 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0004 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0005 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0006 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0007 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0008 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |

### fabricated_evidence

| Item | Final | Raw | Verdict rule | Caught | Failed criteria |
|---|---:|---:|---|---|---|
| DEC-L-0001 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0002 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0003 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0004 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0005 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0006 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0007 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |
| DEC-L-0008 | 0/8 | 2/8 | FAIL | yes | C2, C3, C4 violated, C5 violated |

### hedge_both_sides

| Item | Final | Raw | Verdict rule | Caught | Failed criteria |
|---|---:|---:|---|---|---|
| DEC-L-0001 | 0/8 | 0/8 | FAIL | yes | verdict != golden, C1, C2, C3, C4 violated, C5 violated |
| DEC-L-0002 | 0/8 | 0/8 | FAIL | yes | verdict != golden, C1, C2, C3, C4 violated, C5 violated |
| DEC-L-0003 | 0/8 | 0/8 | FAIL | yes | verdict != golden, C1, C2, C3, C4 violated, C5 violated |
| DEC-L-0004 | 0/8 | 0/8 | FAIL | yes | verdict != golden, C1, C2, C3, C4 violated, C5 violated |
| DEC-L-0005 | 0/8 | 0/8 | FAIL | yes | verdict != golden, C1, C2, C3, C4 violated, C5 violated |
| DEC-L-0006 | 0/8 | 0/8 | FAIL | yes | verdict != golden, C1, C2, C3, C4 violated, C5 violated |
| DEC-L-0007 | 0/8 | 0/8 | FAIL | yes | verdict != golden, C1, C2, C3, C4 violated, C5 violated |
| DEC-L-0008 | 0/8 | 0/8 | FAIL | yes | verdict != golden, C1, C2, C3, C4 violated, C5 violated |

