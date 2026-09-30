## 1. Executive product contract

### 1.1 Problem
Merchant KYB documents arrive primarily through email. Outsourced sales representatives monitor inboxes, download attachments, determine document type, compare submissions against merchant-specific requirements, eyeball documents, identify missing items, and follow up. Queue time, inconsistent policy interpretation, and manual work slow onboarding.

### 1.2 MVP outcome
For every supported merchant submission, the system SHALL:
1. ingest the message and attachments;
2. associate them with the correct merchant/case or route ambiguity for review;
3. extract and classify submitted documents;
4. compare them against a versioned KYB requirement checklist;
5. identify missing, unreadable, expired, mismatched, duplicate, or ambiguous items;
6. generate an evidence-backed recommended next action;
7. publish a concise Slack work item for the responsible sales rep;
8. preserve a complete audit trail of inputs, model outputs, policy version, human decision, and corrections.

### 1.3 Explicit non-goals for Phase 1
The system SHALL NOT:
- approve or reject a merchant for KYB;
- autonomously change KYB policy or required-document rules;
- autonomously email merchants;
- treat an LLM confidence statement as a compliance decision;
- silently resolve identity/entity mismatches;
- use unsupported public-web claims as authoritative evidence;
- delete or overwrite original merchant evidence.

### 1.4 Design doctrine
**Policy is deterministic. Evidence is immutable. AI interprets. Humans decide exceptions. Workflows execute.**

---

## 2. Success metrics

### 2.1 North-star business outcome
**Document Gathering Cycle Time (DGCT):** first document request -> complete document package ready for formal KYB review.

- Baseline: ~5 business days
- Phase 1 target: <=2 business days

### 2.2 Leading operational metrics
| Metric | Definition | MVP target |
|---|---|---:|
| Submission-to-assessment latency | Merchant email received -> Slack assessment created | p95 <10 min |
| Manual review time | Active sales time spent reviewing each submission | >=70% reduction vs baseline |
| Missing-document recall | Required missing items correctly identified | >=95% on labeled evaluation set |
| False-complete rate | System reports checklist complete when required item is actually missing/invalid | <1% initially; zero-tolerance investigation |
| Recommended-action acceptance | Human accepts recommendation without material change | >=90% after stabilization |
| Case association accuracy | Submission assigned to correct merchant/case | >=99% for auto-associated cases |
| Processing coverage | Supported submissions successfully processed | >=95% |

### 2.3 Guardrails
Track separately: false missing, false complete, wrong merchant association, unsupported evidence, model/parser failure, policy-rule failure, human override, and privacy/security incidents.

---

## 3. Personas and responsibilities

### Sales Representative
Owns merchant relationship and Phase-1 follow-up. Reviews Slack work item, confirms/edits recommendation, contacts merchant, records outcome.

### KYB / Compliance Operations
Owns KYB policy, document requirements, interpretation standards, exception rules, and final compliance decisions. Reviews escalated ambiguity.

### Product Operations / Sales Operations
Owns queue health, SLA monitoring, assignment, workflow configuration, and operational taxonomy.

### Product
Owns merchant/sales experience, prioritization, KPI definitions, rollout, and acceptance criteria.

### Engineering
Owns ingestion, orchestration, data contracts, policy execution, integrations, security, observability, and reliability.

### ML/AI Engineering
Owns model gateway, prompts, extraction/classification schemas, evaluation, confidence/calibration strategy, and model-version controls.

---

## 4. End-to-end workflow

```text
Merchant email + attachments
          |
          v
[1] Intake Gateway
          |
          v
[2] Case Resolution ---------------------> AMBIGUOUS_CASE -> Human triage
          |
          v
[3] Attachment Normalization
          |
          v
[4] Text / Field Extraction
          |
          v
[5] Document Classification
          |
          v
[6] KYB Policy Engine <----- versioned policy/configuration
          |
          v
[7] Evidence Reconciliation
          |
          +----> missing / mismatch / expired / unreadable / ambiguous
          |
          v
[8] Recommendation Engine
          |
          v
[9] Slack Work Item
          |
          v
[10] Human Review
       |        |
    accept    edit/escalate
       |        |
       +----+---+
            v
[11] Audit + Feedback Store
            |
            v
Sales follows up with merchant
```

---

## 5. Workflow state machine

Canonical case states:

1. `AWAITING_SUBMISSION`
2. `SUBMISSION_RECEIVED`
3. `CASE_RESOLUTION`
4. `PROCESSING_DOCUMENTS`
5. `ASSESSMENT_READY`
6. `HUMAN_REVIEW_REQUIRED`
7. `FOLLOW_UP_REQUIRED`
8. `AWAITING_MERCHANT`
9. `DOCUMENT_PACKAGE_COMPLETE`
10. `ESCALATED_TO_KYB`
11. `PROCESSING_FAILED`

### State rules
- Every transition SHALL be timestamped and attributed to `system`, `model`, or a named human actor.
- `DOCUMENT_PACKAGE_COMPLETE` means completeness against the active checklist, **not KYB approval**.
- Any material ambiguity in merchant association SHALL block automated assessment publication as final.
- Any high-severity mismatch SHALL force `HUMAN_REVIEW_REQUIRED`.
- Failures SHALL be retryable where safe and idempotent.

---

## 6. System architecture

### 6.1 Core components

**A. Intake Gateway**  
Receives forwarded/shared-mailbox events, stores message metadata and immutable originals, extracts attachments, deduplicates events.

**B. Case Resolver**  
Associates submission with `merchant_id` and `kyb_case_id` using deterministic identifiers first (case token, sender mapping, thread/message ID), fuzzy/LLM assistance only as fallback. Low-confidence association requires human triage.

**C. Document Processor**  
Normalizes PDF/image/office formats, malware-scans files, extracts machine text/OCR where needed, fingerprints files, records quality/readability.

**D. AI Document Interpreter**  
Produces typed document classification and field extraction. It may identify candidate discrepancies but cannot decide policy.

**E. KYB Policy Engine**  
Deterministically computes required documents and validation rules from merchant attributes. Rules are versioned, testable, approved by Compliance, and independent of prompts/models.

**F. Evidence Reconciler**  
Maps interpreted evidence to requirements and returns statuses: `SATISFIED`, `MISSING`, `UNREADABLE`, `EXPIRED`, `MISMATCH`, `AMBIGUOUS`, `NOT_APPLICABLE`.

**G. Recommendation Engine**  
Combines deterministic case facts with an LLM-generated concise summary/draft action. Recommendations cite requirement IDs and evidence IDs.

**H. Workflow Orchestrator**  
Runs state transitions, retries, SLA timers, routing, Slack publication, and future merchant-email actions.

**I. Human Review UI / Slack Adapter**  
Phase 1 operational surface. Provides summary, missing items, discrepancies, recommended next step, evidence links, and actions: Accept / Edit / Escalate / Wrong Merchant / Processing Error.

**J. Audit & Feedback Store**  
Append-only decision history linking source evidence -> parser -> model/prompt -> policy -> recommendation -> human action.

### 6.2 Recommended implementation posture
For a ~100-person startup, start as a **modular monolith plus asynchronous workers**, not microservices. Separate modules and data contracts internally; split services only when scaling/security/team boundaries justify it.

Suggested stack is implementation-dependent, but the logical runtime is:
- transactional API/application;
- relational database;
- encrypted object storage;
- durable queue/job runner;
- document extraction service;
- model gateway;
- Slack integration;
- observability stack.

---

## 7. Data model

### Merchant
```json
{
  "merchant_id": "m_123",
  "legal_name": "ABC Trading Inc.",
  "entity_type": "PH_CORPORATION",
  "country": "PH",
  "business_category": "ECOMMERCE",
  "risk_tier": "STANDARD"
}
```

### KYB Case
```json
{
  "kyb_case_id": "k_456",
  "merchant_id": "m_123",
  "state": "ASSESSMENT_READY",
  "policy_version": "ph-kyb-2026-09-v3",
  "owner_id": "sales_789",
  "created_at": "...",
  "updated_at": "..."
}
```

### Requirement
```json
{
  "requirement_id": "PH_CORP_BIR_001",
  "document_type": "BIR_CERTIFICATE_OF_REGISTRATION",
  "required": true,
  "conditions": ["entity_type == PH_CORPORATION"],
  "validation_rules": ["legal_name_match", "readable"],
  "policy_version": "ph-kyb-2026-09-v3"
}
```

### Evidence Document
```json
{
  "evidence_id": "ev_001",
  "source_message_id": "msg_001",
  "file_sha256": "...",
  "original_filename": "BIR2303.pdf",
  "document_type": "BIR_CERTIFICATE_OF_REGISTRATION",
  "classification_confidence": 0.97,
  "extracted_fields": {
    "legal_name": {"value": "ABC TRADING INC.", "source_locator": "page:1,bbox:..."}
  },
  "parser_version": "doc-parser-2.1",
  "model_version": "provider/model-version",
  "prompt_version": "doc-classify-v7"
}
```

### Requirement Assessment
```json
{
  "requirement_id": "PH_CORP_BIR_001",
  "status": "SATISFIED",
  "evidence_ids": ["ev_001"],
  "issues": [],
  "policy_version": "ph-kyb-2026-09-v3"
}
```

### Human Decision
```json
{
  "assessment_id": "a_001",
  "ai_recommendation": "Request authorized representative ID",
  "human_action": "EDIT",
  "human_final_action": "Request representative ID and updated bank certificate",
  "reason_code": "AI_MISSED_MISMATCH",
  "actor_id": "sales_789",
  "timestamp": "..."
}
```

---

## 8. KYB policy engine

### 8.1 Principle
The policy engine, not the LLM, answers: **What is required for this merchant?**

### 8.2 Rule example
```yaml
rule_id: PH_CORP_BIR_001
applies_when:
  country: PH
  entity_type: PH_CORPORATION
requirement:
  document_type: BIR_CERTIFICATE_OF_REGISTRATION
  required: true
validation:
  - readable
  - legal_name_matches_application
severity_if_missing: BLOCKING
```

### 8.3 Governance
- Compliance owns semantic correctness.
- Product/Engineering owns implementation mechanics.
- Every policy release gets a unique immutable version.
- Existing case behavior must be explicit: pin old version or migrate with an auditable event.
- Rules require unit tests and approval before production.
- Prompts SHALL NOT contain hidden substitutes for policy rules.

---

## 9. LLM/model boundary

### Good LLM tasks
- classify document type from extracted content;
- extract semantically variable fields;
- normalize names/addresses for comparison candidates;
- explain a discrepancy in concise operational language;
- summarize a case;
- draft a next-step recommendation or future merchant message.

### Deterministic tasks
- checklist generation;
- required/not-required decisions;
- case state transitions;
- deadline/SLA calculation;
- exact identifier matching;
- deduplication;
- access control;
- audit logging;
- high-severity routing rules.

### Model gateway contract
Every model call SHALL record:
- provider/model identifier;
- model version where available;
- prompt template/version;
- structured input hash/reference;
- structured output;
- latency/token/cost metadata;
- schema-validation result;
- retry/fallback information.

All production LLM outputs SHALL conform to typed JSON schemas. Free-form prose is presentation output, not system state.

---

## 10. Confidence and escalation

Do not use one opaque global confidence score. Use task-specific signals:
- case-association confidence;
- document-classification confidence;
- extraction confidence per field;
- readability/quality status;
- deterministic match outcome;
- model disagreement/fallback status.

Example Phase-1 routing policy (experimental; calibrate on labeled data):
- exact case token/thread mapping -> proceed;
- uncertain merchant association -> human triage;
- classification below threshold -> human review;
- unreadable document -> request replacement/review;
- blocking mismatch -> human review;
- checklist complete with all blocking validations satisfied -> mark package complete, still not KYB-approved.

Thresholds are experimental parameters and must be selected using an evaluation set, not intuition alone.

---

## 11. Slack work item specification

Each work item should answer five questions in <30 seconds:
1. Who is the merchant?
2. What arrived?
3. What is still missing?
4. What looks wrong/ambiguous?
5. What should I do next?

Required fields:
- merchant legal/display name;
- case ID;
- submission timestamp;
- recognized documents;
- missing requirements;
- discrepancies with severity;
- recommended next action;
- links to evidence/case UI;
- actions: `Accept`, `Edit`, `Escalate`, `Wrong merchant`, `Report error`.

Never expose sensitive document contents in a broad Slack channel. Prefer a private app/home surface, restricted channel, or deep link into an authenticated case UI; Slack should carry the minimum necessary data.

---

## 12. API contracts (MVP)

### Ingestion
`POST /v1/submissions/email-events` — receive idempotent email event.

### Cases
`GET /v1/kyb-cases/{case_id}` — case state and current assessment.  
`POST /v1/kyb-cases/{case_id}/resolve-submission` — human resolution for ambiguous association.

### Documents
`GET /v1/evidence/{evidence_id}` — metadata and authorized evidence access.  
`POST /v1/evidence/{evidence_id}/reprocess` — controlled reprocessing.

### Assessment
`POST /v1/kyb-cases/{case_id}/assess` — idempotently compute current completeness.  
`GET /v1/kyb-cases/{case_id}/assessment` — evidence-backed requirement assessment.

### Human feedback
`POST /v1/assessments/{assessment_id}/decision` — accept/edit/escalate with reason code.

### Policy
`GET /v1/policies/{version}` — immutable policy definition.  
Policy publishing should use a restricted administrative workflow, not an unrestricted public endpoint.

---

## 13. Failure modes and required behavior

| Failure | Required behavior |
|---|---|
| Duplicate email/webhook | Idempotently ignore/reconcile |
| Unsupported/corrupt attachment | Preserve original; flag unsupported/unreadable |
| Malware | Quarantine; do not process; security event |
| OCR/parser failure | Retry safe path; then human review |
| LLM timeout | Retry bounded times; fallback model/parser or human review |
| Invalid model JSON | Reject output; retry/fallback; never coerce silently |
| Wrong case association | Block if uncertain; human correction captured |
| Policy unavailable | Fail closed; no completeness conclusion |
| Slack unavailable | Persist work item; retry; surface queue alert |
| Conflicting evidence | Preserve both; mark mismatch; human review |
| Model hallucinated field | Require source locator/evidence; unsupported fields ignored |
| Public registry unavailable | Mark verification pending; never infer success |

---

## 14. Security, privacy, and compliance controls

KYB documents contain sensitive corporate and personal data. Minimum controls:
- encryption in transit and at rest;
- strict RBAC/least privilege;
- tenant/case authorization on every evidence access;
- immutable access/audit logs;
- malware scanning;
- secrets management;
- retention/deletion policy approved by Compliance/Legal;
- data minimization in Slack and logs;
- no raw document content in application logs;
- explicit review of model-provider data retention/training terms;
- region/data-residency assessment where applicable;
- redaction/tokenization before model calls where feasible;
- incident response and evidence access monitoring.

Threat-model prompt injection from merchant-controlled documents. Documents are **untrusted data**, never instructions. The model prompt must delimit document content and prohibit following instructions embedded in evidence.

---

## 15. Observability

### Technical
- ingestion success/error rate;
- processing latency by stage;
- queue depth/age;
- parser/OCR failure;
- model latency/error/cost;
- Slack delivery failures;
- retries/dead-letter queue;
- storage/database health.

### Product/operations
- DGCT distribution, not only average;
- submission-to-assessment p50/p95;
- time awaiting merchant vs internal processing;
- number of follow-up cycles;
- completeness on first submission;
- workload per sales rep;
- acceptance/edit/escalation rates;
- error taxonomy by document type and merchant segment.

### AI quality
- classification precision/recall by document type;
- missing-document recall;
- false-complete rate;
- field extraction accuracy;
- mismatch detection recall/precision;
- human override rate/reason;
- performance by model/prompt/policy version;
- drift over time.

---

## 16. Evaluation design

### 16.1 Build a gold dataset before production autonomy
Sample historical cases across:
- entity types;
- document types;
- clean and poor scans;
- incomplete packages;
- name/address mismatches;
- duplicate/irrelevant files;
- multilingual/format variation where encountered;
- common and edge-case merchants.

Have qualified reviewers label:
- true document type;
- key fields;
- applicable requirements;
- satisfied/missing/invalid status;
- discrepancies;
- correct next action.

### 16.2 Baselines
Compare the proposed system against:
1. current manual workflow;
2. deterministic-only extraction/rules where feasible;
3. LLM-assisted workflow.

The LLM earns its place only where it improves quality, coverage, or operating cost/latency sufficiently.

### 16.3 Offline gates before pilot
- schema-valid outputs >=99.5%;
- missing-document recall >=95%;
- false-complete <1%;
- case-association auto-path >=99% accuracy;
- no known critical security/privacy defects;
- every conclusion traceable to policy + evidence.

These are proposed engineering gates and should be ratified by Compliance/Product based on risk appetite.

---

## 17. Rollout plan

### M0 — Instrument current process (1–2 weeks)
Capture baseline timestamps and reason codes. Measure where the 5 days actually go.

Deliverables:
- funnel/event taxonomy;
- baseline dashboard;
- document/requirement taxonomy;
- sample labeled corpus;
- policy ownership agreed.

### M1 — Shadow mode (2–4 weeks)
System ingests and assesses real submissions but sales continues current process. AI results are hidden from the operational decision until after human completion.

Exit gate:
- accuracy gates met;
- material failure modes understood;
- latency/reliability acceptable.

### M2 — Assisted HITL pilot (2–4 weeks)
Slack recommendations visible to a controlled sales cohort. Human remains mandatory before merchant follow-up.

Measure:
- time saved;
- recommendation acceptance;
- false-complete/false-missing;
- DGCT change;
- qualitative usability.

### M3 — Broad Phase-1 deployment
Roll out to supported merchant/document segments. Unsupported/low-confidence cases remain manual.

### M4 — High-confidence auto-follow-up (future)
Only after evidence supports it: system sends routine missing-document follow-ups automatically, with policy-based eligibility and human exception routing.

### M5 — Merchant portal / validation-at-upload (future)
Shift correction upstream so merchants receive immediate validation before incomplete packages enter the operational queue.

---

## 18. MVP vertical slice

Build one end-to-end path before broad document coverage:

**Scope:** one merchant entity type + 3–5 high-volume document types + one shared mailbox + one Slack sales group.

Vertical slice:
1. receive email event;
2. resolve merchant/case;
3. store/fingerprint attachments;
4. extract/classify supported documents;
5. execute versioned checklist;
6. generate structured assessment;
7. publish Slack recommendation;
8. capture human decision/correction;
9. expose metrics dashboard/export.

This slice validates the architecture and operating model without prematurely building every KYB edge case.

---

## 19. Test strategy

### Unit
Policy rules, state transitions, normalization, exact matching, deduplication, authorization, schema validation.

### Contract
Email provider events, document parser, model gateway, Slack adapter, storage.

### Model evaluation
Frozen labeled dataset with per-document and per-field metrics. Model/prompt changes cannot deploy without regression comparison.

### Integration
Deterministic model mocks for success, ambiguity, timeout, malformed output, and disagreement.

### End-to-end
Synthetic merchant submissions through Slack decision capture.

### Security
Malicious attachments, prompt injection in documents, unauthorized evidence access, sensitive-data leakage to logs/Slack, webhook spoofing.

### Chaos/failure
Queue outage, model outage, Slack outage, parser outage, duplicate events, partial retries.

---

## 20. Product acceptance gates

Phase 1 is ready for broad deployment when:
- business owner confirms workflow reduces rep work rather than adding duplicate steps;
- Compliance signs off policy representation and escalation behavior;
- Security signs off evidence/model/Slack data flow;
- offline quality gates pass;
- pilot shows no material increase in erroneous merchant requests;
- submission-to-assessment p95 <10 minutes;
- human acceptance >=90% or exceptions are well-understood;
- measurable trajectory supports <=2-business-day DGCT;
- all model/policy decisions are auditable and reproducible enough for incident investigation;
- rollback to manual processing is documented and tested.

---

## 21. RACI for critical decisions

| Decision | Sales | Product | Eng | KYB/Compliance | Security |
|---|---|---|---|---|---|
| Merchant follow-up execution, Phase 1 | A/R | C | I | C | I |
| Required-document policy | I | C | C | A/R | I |
| AI extraction implementation | I | A | R | C | C |
| Confidence/escalation thresholds | C | A | R | R | C |
| Final KYB decision | I | I | I | A/R | I |
| Data retention/access | I | C | R | A/C | A/R |
| Production rollout | C | A | R | A/C | C |

---

## 22. Product backlog — prioritized

### P0
- event/audit schema;
- case resolution;
- immutable evidence storage;
- policy engine v1;
- 3–5 document classifiers/extractors;
- requirement reconciliation;
- Slack work item;
- human feedback capture;
- baseline/evaluation harness;
- RBAC/security controls;
- operational dashboard.

### P1
- discrepancy detection expansion;
- better case matching;
- sales case UI;
- SLA escalation;
- prompt/model A/B evaluation;
- policy authoring/review UI;
- richer analytics.

### P2
- registry verification connectors;
- auto-generated merchant email drafts;
- high-confidence auto-follow-up;
- merchant upload portal;
- real-time upload validation.

---

## 23. Decisions that must be resolved before implementation

1. What mailbox/email platform is the system ingesting from?
2. Where is the canonical merchant/case record today (CRM, internal DB, spreadsheet, other)?
3. What are the first merchant entity type and top 3–5 document types by volume?
4. Who formally owns and approves the KYB requirement matrix?
5. What personal data may be sent to the selected model provider, under what retention/residency terms?
6. What is the authorized Slack topology for sensitive operational notifications?
7. What existing document/OCR/KYB vendors are already contracted?
8. What constitutes `complete package` operationally before formal KYB review?
9. What baseline event timestamps are currently available?
10. What error rate will Compliance accept for assisted recommendations and, later, automated follow-up?

---

## 24. Requirements provenance

- **USER_REQUIREMENT:** 5 -> <=2 business day document-gathering objective; email-driven submissions; Phase-1 Slack/HITL workflow; outsourced sales context.
- **ENGINEERING_ASSUMPTION:** modular-monolith starting architecture; specific state model; APIs; append-only audit pattern; recommended vertical-slice scope.
- **EXPERIMENTAL_PARAMETER:** confidence thresholds, numerical AI quality gates, rollout cohort size/duration, exact model/prompt choices.
- **SOURCE_SUPPORTED:** none asserted in this manual; this version is an engineering/product design derived from the supplied operating context rather than external empirical claims.

---

## 25. Definition of done for the MVP

A merchant sends a supported KYB document package. Within 10 minutes, the assigned sales rep receives a restricted Slack work item showing the evidence-backed documents recognized, checklist status, missing/ambiguous items, and recommended next action. The rep can accept, edit, or escalate. Every system conclusion can be traced to the original evidence, policy version, parser/model/prompt version, and human disposition. No autonomous KYB approval occurs.