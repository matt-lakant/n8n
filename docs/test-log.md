# Test log

## 2026-12-11: workflow 1, run 1 (Claude Sonnet 5.5, temperature 0)

Four [TEST] tickets created through the service desk API, modelled on the Dust test set. Each execution succeeded, 3 to 10 seconds per ticket. Only labels and internal comments written.

| Ticket | Modelled on | Severity | Area | Provider | Conf. | Route |
|---|---|---|---|---|---|---|
| IDAD-140 Time series delayed | IDAD-105 (Delay) | sev2 | delay | FACI | 0.80 | Tier 2 |
| IDAD-141 Weights do not sum to 100% | IDAD-103 (Quality Issue) | sev2 | quality-issue | FACI | 0.75 | Tier 2, asks what looks wrong on FCI EMU 50 |
| IDAD-142 Emerging Europe composition | IDAD-101 (Data request) | sev4 | data-request | FTSE | 0.85 | L1, no question asked |
| IDAD-143 Cannot see my new tickets | IDAD-79 (Defect) | sev3 | defect | unknown | 0.50 | Tier 2 + needs-human-review |

To tune: IDAD-143 should be sev2 (two users blocked). The repro pack of IDAD-140 mentions the [TEST] tag.

## 2026-12-11: workflow 2, runs 1 and 2 (simulated feed, 5 indices)

- Run 1: 2 of 5 indices failed a check. Opened IDAD-144 (late series, FCI EMERGING 800) and IDAD-145 (weights sum 100.02%, FCI EUROPE 300 EUR PR), both labelled `proactive` plus their dedup label.
- Workflow 1 triaged both on creation: sev2, Tier 2, provider FACI, confidence 0.88 and 0.86, internal comments with a repro pack.
- Run 2, 30 seconds later: the same 2 failures found the open tickets and went to "Already tracked". No duplicate opened.

## 2026-12-11: workflow 3, run 1 (7-day window)

- Read 6 IDAD tickets (IDAD-140 to 145). Counts from labels: sev2 4, sev3 1, sev4 1; FACI 4; 5 of 6 escalated to Tier 2; 1 flagged for review; 2 opened by the proactive check.
- 2 pain points: FACI weights not summing to 100% (IDAD-145, IDAD-141) and FACI series delivered late (IDAD-144, IDAD-140). One-offs: IDAD-143, IDAD-142.
- Asks for Product pointed at two gaps in workflow 2's feed: FCI EMU 50 and FCI USA 500 are not checked.
- Triage-quality note flagged the severity of IDAD-143 as uncertain, as in the workflow 1 review.
- Posted as issue #1 in this repo, label `product-feedback`.
