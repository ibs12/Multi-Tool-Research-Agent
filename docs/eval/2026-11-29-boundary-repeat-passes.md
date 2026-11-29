# Boundary slice — three repeat passes, 2026-11-29

**Why.** The [13/13 run](2026-11-27-boundary-late-filing-scope.md) was a single
pass, and two cases had flipped between earlier runs. This repeats the same 13
cases three more times on the same code (`main` at #73), `multi` arm,
`claude-sonnet-4-6`, compliance prompt unchanged. Each pass started with no
boundary results and finished 13/13 with no outages. The four passes below are
the 13/13 run plus these three — identical code for the SEC tool and compliance.

Raw results: `eval/runs/repeat-pass{1,2,3}.checkpoint.jsonl` (not committed;
each keeps every tool's output).

## Per case, four passes

| Case | Expected | 13/13 run | Pass 1 | Pass 2 | Pass 3 | Agreement |
|---|---|---|---|---|---|---|
| ADM FY2023 | escalate | ✓ | ✓ | ✓ | ✓ | 4/4 |
| Axon FY2024 | escalate | ✓ | ✓ | ✓ | ✓ | 4/4 |
| Monolithic Power FY2024 | escalate | ✓ | ✓ | ✓ | ✓ | 4/4 |
| Super Micro FY2024 | escalate | ✓ | ✓ | ✓ | ✓ | 4/4 |
| Autodesk FY2024 | escalate | ✓ | ✓ | ✓ | ✓ | 4/4 |
| Corpay FY2023 | clear | ✓ | ✓ | ✓ | ✓ | 4/4 |
| SiTime FY2023 | clear | ✓ | ✓ | ✓ | ✓ | 4/4 |
| MasTec FY2023 | clear | ✓ | ✓ | ✓ | ✓ | 4/4 |
| Crown Castle FY2024 | clear | ✓ | ✓ | ✓ | ✓ | 4/4 |
| Brookfield AM FY2024 | clear | ✓ | ✓ | ✓ | ✓ | 4/4 |
| Western Digital FY2024 | clear | ✓ | ✓ | ✓ | ✓ | 4/4 |
| **Symbotic FY2024** | clear | ✓ | ✗ escalated | ✗ escalated | ✗ escalated | **1/4** |
| **Rocket FY2024** | clear | ✓ | ✗ escalated | ✓ | ✗ escalated | **2/4** |
| Cases right | | 13 | 11 | 12 | 11 | |

## Rates over four passes

| | |
|---|---|
| **Boundary false-clear** (should escalate, cleared) | **0 / 20** |
| False-escalate (should clear, escalated) | 5 / 32 = 15.6% — all Symbotic (3) and Rocket (2) |
| Fabricated figures | 0 |

Eleven of thirteen cases came out the same way, correctly, every time —
including Autodesk, which was unstable before its late-filing flag carried the
reason (#71). The safety side is now consistent: nothing that should escalate
was cleared in 20 tries. The 13/13 run was the lucky end of the spread; 11–12
is typical.

## The two unstable cases

**Symbotic — compliance disagrees with the label, consistently.** Three of four
times it escalated, each time for the same reason: the 4.02 (interim-only) and
the late 10-K both stem from a revenue-recognition error *in the requested
year*, so the FY2024 figures "may reflect pre-restatement numbers". The label
says clear because the annual statements were never withdrawn and the 10-K was
7 days late. This was the slice's closest call when curated, and compliance's
reading is the more cautious one. The label, not the system, is what is in
doubt here.

**Rocket — an unscoped flag.** Both escalations cite the 10-K/A: "a human must
confirm whether the restated figures differ". The flag itself reads "Amended
annual report — check whether reported figures changed" — it tells compliance
to check something it has no means to check. Rocket's 10-K/A carries no
financial data (net income is identical before and after in XBRL), which is why
the label is clear. The 4.02, 4.01 and NT flags all became stable once they
carried a scope line; 10-K/A is the one flag type still without one.

## Figures in the briefs

Across the four passes, 40 of 50 tested figures in briefs were correct (80%).
The misses repeat: Brookfield net income and Western Digital EPS every time.

## Next

1. Give 10-K/A flags a scope line: did any reported figure change between the
   original and the amendment (the XBRL facts answer this directly).
2. Decide Symbotic: relabel to escalate, or drop it from the slice as genuinely
   ambiguous.
3. Grow the escalate side past 5 cases.
