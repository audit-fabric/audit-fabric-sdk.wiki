# Audit Fabric domain model

Audit Fabric is an open, vendor-neutral contract for representing, exchanging, preserving, and verifying audit evidence. It standardizes the **shape and meaning of audit data**—not how an audit must be performed, stored, synchronized, or verified.

The canonical model is OpenAPI 3.1. The SDK publishes matching Java interfaces and dependency-free TypeScript types so organizations, auditors, certification bodies, regulators, reporting tools, analytics platforms, archives, and AI systems can exchange the same concepts.

## How the concepts fit together

```mermaid
flowchart LR
  Organization --> Person
  Organization --> AuditSite
  Organization --> AuditCycle
  AuditCycle --> Audit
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

A typical lifecycle starts with an [[Organization]], its [[people|Person]] and [[sites|AuditSite]]. An [[AuditCycle]] groups one or more [[audits|Audit]]. Each audit is described by participants, statements, a summary, and an approved [[AuditPlan]]. The plan schedules [[activities|AuditActivity]], where requirements, documents, evidence, and findings are recorded.

## Core domain classes

### Parties and scope

- [[Organization]] — legal or organizational entity in the audit ecosystem
- [[Person]] — person associated with an organization or audit
- [[AuditSite]] — physical or organizational location in audit scope
- [[AuditParticipant]] — a person's role in a specific audit

### Audit lifecycle

- [[AuditCycle]] — contractual or organizational period containing audits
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
