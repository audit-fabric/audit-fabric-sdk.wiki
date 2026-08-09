# Audit Fabric domain model

Audit Fabric is an open, vendor-neutral contract for representing, exchanging, preserving, and verifying audit evidence. It standardizes the **shape and meaning of audit data**—not how an audit must be performed, stored, synchronized, or verified.

The canonical model is OpenAPI 3.1. The SDK publishes matching Java interfaces and dependency-free TypeScript types so organizations, auditors, certification bodies, regulators, reporting tools, analytics platforms, archives, and AI systems can exchange the same concepts.

## ISO 19011:2026 alignment

The core contract uses ISO 19011:2026 as its semantic baseline for audit records while remaining
applicable to management-system, supplier, regulatory, financial, security, and other audit
domains. The alignment applies to the core model as a whole; documents do not opt into it through a
separate profile flag.

Audit Fabric represents records that support an ISO 19011-aligned audit process. A document that is
valid against the schemas does not, by itself, prove that an audit was conducted in accordance with
ISO 19011. Professional behaviour, judgement, competence, and process execution cannot be
established solely by a data contract.

The model follows the standard's distinction between managing an audit programme and conducting an
individual audit. Programme objectives and scope are recorded independently from the more specific
objectives and scope of each audit. Risks, opportunities, resources, subjects, and audits link to
the programme through identifiers on the child records.

## How the concepts fit together

```mermaid
flowchart LR
  Organization --> Person
  Organization --> AuditSite
  Organization --> AuditProgramme
  Person --> AuditProgramme
  AuditProgramme --> AuditProgrammeSubject
  AuditProgramme --> AuditRisk
  AuditProgramme --> AuditResource
  AuditProgramme --> AuditStatement
  AuditProgramme --> Audit
  Audit --> AuditParticipant
  Person --> AuditParticipant
  Audit --> AuditStatement
  Audit --> AuditSummary
  Audit --> AuditPlan
  AuditSite --> AuditPlan
  AuditPlan --> AuditActivity
  AuditActivity --> AuditRequirement
  AuditStandard --> AuditRequirement
  AuditActivity --> AuditDocument
  AuditActivity --> AbstractFinding
  AuditRequirement --> AbstractFinding
  AbstractFinding --> Nonconformity
  AbstractFinding --> ObjectiveEvidence
  AbstractFinding --> ImprovementOpportunity
  AbstractFinding --> PositivePractice
```

A typical lifecycle starts with an [[Organization]], its [[people|Person]] and [[sites|AuditSite]]. An [[AuditProgramme]] manages the context for zero or more [[audits|Audit]], although an audit may also be standalone. Programme subjects, statements, risks, opportunities, and resources carry references to their programme; the programme does not embed collections. Each audit is described by participants, statements, a summary, and an approved [[AuditPlan]]. The plan schedules [[activities|AuditActivity]], where requirements, documents, evidence, and findings are recorded.

## Core domain classes

### Parties and scope

- [[Organization]] — legal or organizational entity in the audit ecosystem
- [[Person]] — person associated with an organization or audit
- [[AuditSite]] — physical or organizational location in audit scope
- [[AuditParticipant]] — a person's role in a specific audit

### Audit lifecycle

- [[AuditProgramme]] — managed arrangement established to achieve audit programme objectives
- [[AuditProgrammeSubject]] — organization, registry, site, process, system, or other subject covered by a programme
- [[AuditRisk]] — risk or opportunity that can affect a programme and its objectives
- [[AuditResource]] — personnel, time, finance, technology, expertise, facilities, or other programme resources
- [[Audit]] — audit performed for an organization
- [[AuditStatement]] — categorized scope, objective, note, result, or other statement
- [[AuditSummary]] — aggregated finding counts and conclusions
- [[AuditPlan]] — approved plan for conducting an audit
- [[AuditActivity]] — scheduled activity within a plan
- [[AuditDocument]] — document referenced or produced by an activity

### Criteria and findings

- [[AuditStandard]] — standard, regulation, or internal framework used as criteria
- [[AuditRequirement]] — normative requirement evaluated in an activity
- [[AbstractFinding]] — common fields shared by all findings
- [[Nonconformity]] — failure to satisfy an applicable requirement
- [[ObjectiveEvidence]] — verifiable information supporting a conclusion
- [[ImprovementOpportunity]] — possible improvement without nonconformity
- [[PositivePractice]] — effective or exemplary practice

## Optional IATF NC CARA extension

The extension adds IATF-specific data without changing the core contract. Implementations associate [[IatfNcCaraAudit]] with [[Audit]] and [[IatfNcCaraNonconformity]] with [[Nonconformity]] using their own aggregate or persistence relationships.

- [[IatfNcCaraAudit]] — audit-level IATF and NC CARA identifiers
- [[IatfNcCaraNonconformity]] — IATF-specific nonconformity data and workflow
- [[IatfStandardClause]] — cited IATF or related standard clause
- [[IatfCaraAuditorApproval]] — auditor identity and closing-meeting approval
- [[IatfCaraOrganizationResponse]] — seven-step corrective-action response
- [[IatfCaraResponseSection]] — content and attachments for one response step
- [[IatfCaraSubmission]] — submission by an organization representative
- [[IatfCaraCertificationBodyReview]] — certification-body decision and comments

## Contract conventions

- OpenAPI 3.1 is the source of truth.
- Required and optional fields are documented on each class page.
- Unknown properties are rejected by the schemas.
- All `date-time` values are offset-aware ISO 8601 strings.
- Identifier fields establish references; storage and transport are implementation choices.
- The TypeScript package supplies compile-time types only; untrusted JSON requires runtime validation.
- Cryptographic signatures and integrity verification are optional implementation capabilities.

## SDK entry points

- Java: `org.auditfabric` and `org.auditfabric.iatf`
- TypeScript: `@audit-fabric/sdk` and `@audit-fabric/sdk/iatf`
- [Canonical OpenAPI contract](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/audit-fabric.yaml)
- [IATF extension contract](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/extensions/iatf.yaml)

The model is an early public baseline and evolves through the project's open governance process.
