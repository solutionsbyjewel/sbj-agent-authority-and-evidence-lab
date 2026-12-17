# Architecture and executive design rationale

**SBJ Agent Authority and Evidence Lab**  
Solutions by Jewel · Jewel Darlington, Chief AI Governance Officer & Founder

## Design objective and boundaries

The laboratory operationalizes enterprise AI governance in a controlled fictional bank fee-dispute workflow. Scope is limited to a synthetic case, agent-assisted retrieval and preparation, analyst determination, authorized simulated posting, comparable workflow economics, and tabletop ownership continuity.

The lab uses browser-based interactive modules and JSON supporting-evidence handoffs. The decision record is maintained separately using the published [SBJ AI Decision Record](https://solutionsbyjewel.com/ai-decision-record-template). A worksheet recommendation has proposed status; execution authority is recorded through the applicable decision process.

## Conceptual architecture

```mermaid
flowchart TD
  A["1 · Workflow selection and baseline"] --> B["2 · Product policy and evaluation"]
  B --> C["3 · Runtime authority simulation"]
  C --> D["4 · Transaction simulation"]
  A --> E["5 · Workflow economics"]
  D -. "Case history" .-> R["SBJ AI Decision Record"]
  A -. "Scope and proposed disposition" .-> R
  B -. "Policy and walkthrough evidence" .-> R
  C -. "Simulated action trace" .-> R
  E -. "Economics and recommendation" .-> R
  F["6 · Ownership and continuity"] -. "Tabletop exercise evidence" .-> R
  R -. "Reassessment and decision authority" .-> A
```

Solid arrows identify supported module import paths. Dashed arrows depict conceptual evidence association and reassessment using the published decision record. The finance workbook uses a separately supplied comparison sample. The continuity module uses the shared record identifier and separate tabletop exercises.

## Executive design decisions

| Decision | Rationale | Evidence implication |
|---|---|---|
| Start from an eligible operational workflow | Establish comparable scope and measurable quality before a pilot recommendation | Workflow baseline, source boundaries, success criteria |
| Define product policy and evaluations before runtime demonstration | Specify expected behavior and review criteria for the agent | Rules, fictional cases, recorded walkthrough status |
| Exercise action-specific authorization | Make scoped authority and human review understandable at the action level | Action, outcome, rationale, case and role context |
| Assign human determination and posting to authorized roles | Maintain decision authority and segregation of duties in the modeled transaction | Linked analyst determination and simulated posting history |
| Compare cost per acceptable outcome | Capture quality, effort and costs of failed attempts alongside workflow capacity | Comparable samples and quality-adjusted economics |
| Exercise continuity and incident decisions | Preserve ownership, exception routing and recovery responsibilities | Tabletop transfer, containment, clearance and resolution records |
| Link supporting evidence to a common decision record | Maintain a reviewable association among proposed decisions and subsequent evidence | Shared synthetic decision-record identifier, source and event references where supported |

## Methodology mapping

| Methodological foundation | Applied use |
|---|---|
| Six Sigma DMAIC | Define scope and quality; measure baseline; analyze alternatives; exercise proposed improvement; review outcomes and continuity requirements. |
| Scrum-style iterative delivery | Six working increments with module-level outputs, review and sequential evidence handoffs. |
| COSO Enterprise Risk Management | Decision ownership, risk-informed workflow selection, control responsibilities, performance review and escalation. |
| NIST AI RMF / ISO/IEC 42001 | Reference context for lifecycle governance, AI risk management, assurance, oversight and accountability. A formal standards conformance assessment remains outside this exhibit. |
| SBJ executive reference library | Design context includes Global Master, Data Governance, Privacy, AI Governance/GRC, Microsoft Purview, IBM watsonx.governance, ServiceNow, COSO and Six Sigma references. |
| SBJ proprietary governance architecture | TRAJECTORY™ supports workflow selection, prioritization and continuity; SBJ AI Decision Record supports decision evidence and reassessment; i-PARC™ Cockpit informs conceptual organization; CHO-CAS™ informs supervisory capability and effective human intervention considerations. |

## Evidence and assurance boundaries

- The published SBJ AI Decision Record is the authoritative record for actual applicable decisions. A synthetic record identifier is used for this QA exercise.
- Case and actor identifiers, sequence, timestamps and linkage fields are available in selected module exports. Evidence authenticity, cryptographic execution identity, secure evidence custody and production system integration have not been established by this lab.
- Runtime behavior exercises the module's fixed simulation rules; imported product policy and manual evaluation records supply contextual evidence for comparison.
- Ownership and incident exercises capture tabletop decisions and entered verification statements; operational containment, credential revocation and restart or termination effectiveness require independent observation in a deployed system.
- The source remains privately maintained. The [curated QA exhibit](../evidence/qa-results.md) documents selected observed simulation paths without distributing the implementation.

