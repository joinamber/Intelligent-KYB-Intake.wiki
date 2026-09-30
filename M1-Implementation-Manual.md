## 1. M1 outcome
M1 converts the M0 architecture into a testable implementation contract. A developer can submit a merchant plus document metadata/content to an API and receive (1) deterministic checklist assessment, (2) evidence references, (3) next-action recommendation, and (4) a Slack-shaped HITL work item. The model boundary is represented by a deterministic mock so plumbing can be verified before production-model integration.

## 2. Scope and acceptance
### In scope
- PH corporation policy fixture and five initial document classes.
- Versioned YAML policy.
- Typed Pydantic domain models.
- Swappable `DocumentInterpreter` interface.
- Deterministic mock interpreter.
- Evidence-to-requirement reconciliation.
- FastAPI assessment endpoint.
- Slack work-item rendering contract.
- Unit/API tests.

### Deferred to M2
- Gmail/Outlook mailbox integration and MIME handling.
- OCR/document parser vendor integration.
- Production LLM gateway.
- Database/object storage and append-only audit persistence.
- Real Slack app actions.
- Public-registry verification.
- Authentication/RBAC and production PII controls.
- Automatic merchant email.

## 3. Architecture
```text
Submission/API
    |
    v
Typed normalization
    |
    +--> DocumentInterpreter interface --> deterministic mock (M1) / production model (M2)
    |
    v
Versioned KYB Policy Engine
    |
    v
Evidence reconciliation
    |
    v
Assessment + next action
    |
    +--> Slack work-item contract
    +--> future audit store
```
Use a modular monolith. Async ingestion/workers enter in M2 when email and document parsing create long-running jobs.

## 4. Source-of-truth hierarchy
1. Compliance-approved policy configuration determines what is required.
2. Immutable merchant evidence supports document facts.
3. Interpreter produces typed candidate classifications/extractions.
4. Reconciler applies policy to evidence.
5. Human resolves ambiguity/exceptions.
6. Model prose never overrides levels 1–5.

## 5. Policy DSL
`config/policies/ph_corporation_v1.yaml` is the first executable policy fixture. It is intentionally simple. M2 should add conditions (`required_if`), validity periods, accepted alternatives, field-level checks, severity, and explicit Compliance approval metadata. Policy changes require version bumps; existing assessments retain their original policy version.

## 6. LLM contract
`DocumentInterpreter` is the only model-facing boundary in M1. Production implementations SHALL:
- return schema-valid structured output;
- use a fixed document taxonomy;
- include evidence locators for extracted facts;
- log provider/model/prompt/schema versions;
- treat document text as untrusted data;
- never infer required-document policy;
- never approve/reject a merchant.

Prompt source lives under `/prompts` and is versioned like code.

## 7. API contract
### POST `/v1/assessments`
Input: merchant profile + submission documents.
Output: typed assessment + Slack-shaped work item.

Example input:
```json
{
  "submission_id":"sub_001",
  "merchant":{"merchant_id":"m_001","legal_name":"ABC Trading Inc.","entity_type":"PH_CORPORATION"},
  "documents":[
    {"evidence_id":"ev_1","filename":"sec.pdf","declared_type":"SEC_CERTIFICATE"}
  ]
}
```

M2 should separate submission creation from asynchronous assessment (`202 Accepted` + job/case resource) rather than keeping synchronous processing.

## 8. State machine target
M1 exercises `SUBMISSION_RECEIVED -> PROCESSING_DOCUMENTS -> ASSESSMENT_READY`. M2 implements persistence and the full states: `AWAITING_SUBMISSION`, `CASE_RESOLUTION`, `HUMAN_REVIEW_REQUIRED`, `FOLLOW_UP_REQUIRED`, `AWAITING_MERCHANT`, `DOCUMENT_PACKAGE_COMPLETE`, `ESCALATED_TO_KYB`, `PROCESSING_FAILED`.

`DOCUMENT_PACKAGE_COMPLETE` means complete against the active checklist only.

## 9. HITL contract
Slack work items expose: recognized/satisfied items, missing items, recommendation, whether review is required, and actions `ACCEPT`, `EDIT`, `ESCALATE`, `WRONG_MERCHANT`, `PROCESSING_ERROR`. M2 persists the original recommendation and human final decision separately. Never overwrite model output with the correction.

## 10. Evaluation design
Build a labeled corpus from historical submissions before production LLM rollout. Unit of evaluation is a **merchant submission**, not an isolated document. Required labels: true document type, applicable requirement, satisfied/missing status, relevant field mismatches, correct next action, and adjudicator.

Primary gates from M0: missing-document recall >=95%; false-complete <1%; case-association accuracy >=99% for auto-associated cases; p95 submission-to-assessment <10 minutes after async pipeline exists. Human recommendation acceptance >=90% is a stabilization target, not proof of compliance correctness.

Always report false-complete separately from false-missing.

## 11. Observability events
M2 should emit: `submission_received`, `case_resolved`, `document_parsed`, `document_interpreted`, `assessment_created`, `work_item_published`, `human_decision_recorded`, `merchant_followup_recorded`, `package_complete`. Every event carries case/submission IDs, timestamps, policy version, software version, and relevant model/prompt version.

## 12. Security requirements before real merchant data
No real PII should enter this M1 prototype. Before pilot: encryption in transit/at rest; least-privilege service identities; RBAC; secret management; malware scanning; retention/deletion policy; model-provider retention/training controls; approved data residency; audit logging; redaction in application logs; signed webhook verification.

## 13. Failure behavior
- Unknown/unreadable document -> human review; never count as satisfied.
- Unsupported entity type -> fail closed to manual workflow.
- Interpreter timeout/schema error -> retry boundedly, then manual workflow.
- Conflicting evidence -> mismatch/ambiguity, human review.
- Policy unavailable -> stop assessment; never fall back to model-invented requirements.
- Slack unavailable -> retain work item and retry; source assessment remains durable in M2.

## 14. M1 test matrix
| Test | Expected |
|---|---|
| Three of five docs submitted | Two missing requirements returned |
| All five docs submitted | Checklist complete; explicit non-approval language |
| Unknown document | Human review required |
| Unsupported entity type | Closed failure |
| Policy version loaded | Version appears in assessment |
| API health | 200 / `ok` |

## 15. M2 entry criteria
M1 is complete when code installs cleanly, all tests pass, policy is external/versioned, interpreter is swappable, and a sample submission produces a traceable assessment. M2 then adds real ingestion + parsing + persistence + production-model adapter + Slack interaction while preserving these contracts.

## 16. Product backlog after M1
**M2:** email ingestion, file normalization/OCR, persistent cases/evidence/audit, production LLM adapter, real Slack HITL, evaluation harness.

**M3:** registry verification adapters and cross-document entity matching.

**M4:** confidence-calibrated straight-through routine follow-up with human exception routing.

**M5:** merchant portal with upload-time validation and proactive correction.

## 17. Open decisions for Product/Compliance
- Exact initial entity types and document taxonomy.
- Canonical definition of a "complete" package.
- Whether bank/representative name mismatches are blocking or warning severity.
- Accepted document alternatives and expiry rules.
- Approved model/OCR vendors and data-residency requirements.
- Source CRM/case system and mailbox.
- Slack workspace/channel ownership and escalation SLA.
- Compliance-approved thresholds for eventual automated follow-up.