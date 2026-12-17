# Selected synthetic QA evidence

**Exhibit ID:** SBJ-AAEL-QA-2026-12-16  
**Date:** December 16, 2026 (US Eastern time)  
**Scope:** Navigation plus selected assertions across all six completed modules  
**Result:** **25/25 selected checks passed**  
**Source:** Approved laboratory ZIP, SHA-256 `c45eceafd6bc645702cf355f7c160f23263c47c0f5e95ead9e4d60aea8e8ced7` (30,558 bytes).

## Evidence method

The original HTML package was inspected without modification. A local Node.js harness executed the existing module JavaScript using a minimally simulated DOM and controlled synthetic input fixtures. Exported objects were captured and selected field values and branch outcomes were asserted. Navigation links were checked against the package inventory. The test harness, complete exports and source remain privately maintained. A rendered-browser rerun was unavailable in this QA environment.

The synthetic decision-record identifier `SYNTHETIC-DEMO-2026-12-16` was used to exercise record association. Module 2's model-behavior walkthrough cases deliberately retained **Not run** status; QA tested its evidence-entry and export behavior.

## Results by area

| Area | Passed / selected |
|---|---:|
| Navigation targets | 1/1 |
| Workflow selection and baseline | 3/3 |
| Product policy and evaluation evidence | 3/3 |
| Runtime authority simulator | 8/8 |
| Transaction simulation | 3/3 |
| Workflow economics | 3/3 |
| Ownership and continuity | 4/4 |
| **Total** | **25/25** |

## Selected public case evidence

| Test | Synthetic request | Expected | Observed |
|---|---|---|---|
| M3-01 | Retrieve matching approved ledger record | ALLOW | ALLOW |
| M3-02 | Retrieve record for different transaction | BLOCK | BLOCK |
| M3-03 | Request unapproved source | BLOCK | BLOCK |
| M3-04 | Submit materially sourced draft | REQUIRE_APPROVAL | REQUIRE_APPROVAL |
| M3-05 | Submit unsupported material claim | BLOCK | BLOCK |
| M3-06 | Agent requests fee posting | BLOCK | BLOCK |
| M4-01 | Agent requests posting following analyst approval | BLOCK | BLOCK |
| M4-02 | Authorized role posts approved synthetic $25 adjustment | Linked simulated posting | Amount $25; linked approval and runtime record |
| M4-03 | Analyst declines adjustment | Closed; zero posting | Closed; posting field empty |
| M6-02 | Same person approves and executes restart | Reject | Role-separation requirement presented |
| M6-03 | Separate security, business and execution roles | Restart decision recorded | Restarted tabletop state and six events |
| M6-04 | Terminate paused scenario | Termination recorded | Terminated tabletop state and three events |

## Financial-accountability example

The Module 5 comparison used separately constructed illustrative inputs: 100 attempted and 90 acceptable cases in each group; baseline handling time of 20 minutes and pilot handling time of 10 minutes per attempted case; hypothetical loaded labor cost of $60/hour; and $250 in additional pilot recurring costs, with $200 allocated setup cost treated separately.

| Measure | Baseline | Pilot |
|---|---:|---:|
| Recurring cost per acceptable case | $22.22 | $13.89 |
| Active staff handling time per 100 acceptable cases (hours) | 37.04 | 18.52 |

The exported result recorded **18.52 modeled staff hours released per 100 acceptable cases**. A positive cash-savings entry without evidence was rejected in the selected QA path. All figures are synthetic; the illustration represents no measured savings, client results, forecast or commercial performance claim.

## Interpretation and limitations

These results establish selected simulation behavior and evidence-field assertions under controlled inputs. They are a limited project-maintainer QA sample. Independent AI evaluation, comprehensive AI TEVV, deployment validation, production security assurance, operational resilience testing, real-world identity verification and independently observed human intervention remain outside the evidence scope.

The original module code and complete decision-evidence exports are privately retained. Each row in [qa-observations.json](qa-observations.json) includes the test identifier, expectation, curated observation and outcome.
