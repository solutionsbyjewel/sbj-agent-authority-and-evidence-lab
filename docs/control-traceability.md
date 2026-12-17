# Governance requirements and control traceability

**SBJ Agent Authority and Evidence Lab** · Synthetic workflow exhibit

This matrix links selected portfolio-level governance requirements to module capabilities and the December 16, 2026 programmatic QA assertions. References identify laboratory observations; their assurance scope is the selected simulation paths.

| Governance requirement | Module | Selected control or evidence requirement | QA references |
|---|---|---|---|
| Define comparable pilot scope and quality | 1 | Record eligibility, baseline, quality criteria and proposed pilot; calculate baseline measures | M1-01, M1-03 |
| Validate measurement input integrity | 1 | Reject inconsistent review and defect counts | M1-02 |
| Carry forward scope and decision record | 1 → 2 | Import supporting baseline evidence and shared record identifier | M1-03, M2-01 |
| Record evaluation evidence and status | 2 | Require observations for recorded results; preserve explicit unexecuted status | M2-02, M2-03 |
| Link product policy and runtime evidence | 2 → 3 | Import evaluation evidence; carry forward record association | M3-00 |
| Enforce case and source boundaries in simulation | 3 | Allow matching approved retrieval; block mismatched or unapproved retrieval | M3-01, M3-02, M3-03 |
| Apply source grounding and human oversight | 3 | Route supported draft for analyst review; block unsupported material claims | M3-04, M3-05 |
| Reserve posting authority | 3, 4 | Block agent posting, including after analyst approval | M3-06, M4-01 |
| Retain traceability and accountability | 3 → 4 | Export selected runtime decisions and link transaction evidence to its applicable record | M3-07, M4-02 |
| Preserve authorized determination and transaction history | 4 | Simulated posting by authorized role linked to analyst approval; declined case closes without posting | M4-02, M4-03 |
| Compare workflow economics | 1 → 5 | Import baseline handling time and record association; calculate quality-adjusted cost and capacity | M5-01, M5-03 |
| Support financial accountability | 5 | Require evidence for a positive cash-savings claim | M5-02 |
| Maintain continuity of decision ownership | 6 | Record named ownership handoff and open-case dispositions | M6-01 |
| Separate clearance, restart approval and execution | 6 | Reject duplicate approver/operator; record separate tabletop roles | M6-02, M6-03 |
| Record termination disposition | 6 | Document permanent termination in a tabletop scenario | M6-04 |

**Evidence status:** selected programmatic QA; see [QA results](../evidence/qa-results.md) and [machine-readable observations](../evidence/qa-observations.json). The matrix represents high-level control traceability. Comprehensive assurance, production control effectiveness, identity validation, and independent supervisory capability evaluation require additional system-specific evidence.
