# Claims Data Pipeline: Solution Design

> **Status: solution design, not yet implemented.** This repository holds the design for a vendor-agnostic X12 claims pipeline: problem, requirements, architecture, delivery plan and risks. It contains no code yet. The working pieces of this pattern are in [Claims Denials Dashboard](https://github.com/dallen91801/QMTRY-Lauch-Dashboard-CLAIMS-PIPELINE-) (KPIs and outreach queue) and [Interoperability Analytics Engine](https://github.com/dallen91801/QMTRY-Interoperability-Analytics-Engine) (tested data models and evidence bundles).

## 1. Problem
Provider revenue cycle teams receive claim responses from several clearinghouses in different formats. Rejections hide in 999/277CA acknowledgments, denial reasons (CARC/RARC) sit in 835 remittances that nobody aggregates, and A/R reporting lags by weeks. The result is avoidable denials, missed timely-filing windows and slow cash.

## 2. Objectives and success metrics
| Objective | Metric | Target (12 months) |
|---|---|---|
| Catch rejections early | Acknowledgments (999/277CA) reconciled within SLA | ≥ 98% within 24 h |
| Reduce preventable denials | Initial denial rate | −2 percentage points from baseline |
| Improve first-pass yield | First-pass claim acceptance rate | ≥ 95% |
| Faster insight | Lag from remittance receipt to dashboard | < 24 h (from ~2 weeks) |

## 3. Stakeholders
Revenue cycle director (sponsor) · patient financial services and billing managers · denial management / appeals team · HIM and coding · IT integration team · clearinghouse account managers · compliance / privacy officer.

## 4. Scope
**In scope:** 837P/837I outbound tracking; 835, 999 and 277CA inbound parsing; canonical claims model; CARC/RARC denial categorization; KPI marts and dashboards; ACK SLA alerts.
**Out of scope (phase 1):** 270/271 eligibility, 276/277 claim status polling, automated appeal letters, payer contract modeling.

## 5. Key requirements
| ID | Requirement |
|---|---|
| R1 | Ingest files from three clearinghouses via SFTP, AS2 or API and validate ISA/GS/ST envelopes |
| R2 | Parse 837, 835, 999 and 277CA into canonical tables: `claims_header`, `claims_line`, `adjudication`, `payments`, `ack_*` |
| R3 | Map every denial to a CARC/RARC root-cause category with an owning team |
| R4 | Alert operations when an acknowledgment is missing past its SLA |
| R5 | Keep deterministic lineage from each raw EDI file to normalized rows |
| R6 | Store minimum-necessary PHI only, encrypt at rest and in transit, and keep PHI out of logs |

## 6. Architecture

```mermaid
flowchart LR
  A["EHR / practice management<br/>(e.g. Epic Resolute)"] --> B1["Clearinghouse 1"]
  A --> B2["Clearinghouse 2"]
  A --> B3["Clearinghouse 3"]
  B1 --> C["File watchers<br/>SFTP / AS2 / API"]
  B2 --> C
  B3 --> C
  C --> D["Envelope validation<br/>ISA / GS / ST"]
  D --> E["ACK monitor<br/>999 / 277CA"]
  E --> Z["Ops alerts"]
  D --> F["Parse 837"]
  D --> G["Parse 835"]
  F --> H["Canonical tables"]
  G --> H
  H --> J["Data-quality rules"]
  J --> K[("Analytics marts")]
  K --> L["Dashboards and SLAs"]
  H --> M["Denial categorization<br/>CARC / RARC"]
  M --> N["Work queues"]
```

## 7. Delivery plan
| Phase | Deliverables | Exit criteria | Duration |
|---|---|---|---|
| 0. Discovery | Current-state map, clearinghouse inventory, baseline KPIs | Sponsor approves charter and baseline | 2 weeks |
| 1. Ingest & validate | Watchers, envelope validation, raw storage, ACK monitor | 30 days of files ingested with 100% lineage | 4 weeks |
| 2. Parse & model | 837/835 parsers, canonical tables, DQ rules | Record counts and dollars reconcile to clearinghouse reports within 0.5% | 6 weeks |
| 3. Analytics | Denial categorization, marts, dashboards | Billing managers sign off UAT | 4 weeks |
| 4. Operationalize | Alerts, work queues, runbook, training, hypercare | Two weeks stable with SLAs met | 3 weeks |

## 8. Risks
| Risk | P | I | Mitigation |
|---|---|---|---|
| Clearinghouse file formats differ from the 5010 guide (companion-guide quirks) | 4 | 3 | Collect companion guides in discovery; a parser adapter per source |
| PHI exposure in logs or test data | 2 | 5 | Synthetic test files only; log scrubbing; security review before go-live |
| Dollar reconciliation gaps erode trust | 3 | 4 | Reconcile in phase 2 before any dashboard is released |
| Revenue cycle staff don't adopt the work queues | 3 | 3 | Co-design queues with the appeals team; train super users |

## 9. Compliance
Business Associate Agreements with every clearinghouse and hosting vendor; HIPAA minimum-necessary access; encryption at rest and in transit; audit logging; synthetic data in every non-production environment.
