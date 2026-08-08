# ObjectiveEvidence

A finding that records verifiable information supporting an audit conclusion.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

It extends [[AbstractFinding]] and includes all inherited finding fields below.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AbstractFinding]] | Unique identifier of the finding. |
| `number` | string | Yes | [[AbstractFinding]] | Human-readable number assigned to the finding. |
| `statement` | string | Yes | [[AbstractFinding]] | Formal statement describing what was found. |
| `issuedAt` | string (date-time) | Yes | [[AbstractFinding]] | Offset-aware date and time at which the finding was issued, in ISO 8601 format. |
| `status` | string | Yes | [[AbstractFinding]] | Current lifecycle status of the finding. |
| `auditActivityId` | integer (int32) | No | [[AbstractFinding]] | Identifier of the audit activity in which the finding was recorded, when applicable. See [[AuditActivity]]. |
| `auditRequirementId` | integer (int32) | No | [[AbstractFinding]] | Identifier of the audit requirement evaluated when the finding was recorded, when applicable. See [[AuditRequirement]]. |
| `issuedByParticipantId` | integer (int32) | No | [[AbstractFinding]] | Identifier of the audit participant who issued the finding, when applicable. See [[AuditParticipant]]. |
| `description` | string | Yes | [[ObjectiveEvidence]] | Explanation of the evidence and its audit relevance. |
| `evidenceType` | string | Yes | [[ObjectiveEvidence]] | Classification of the evidence, such as document, interview, or observation. |
| `reference` | string | Yes | [[ObjectiveEvidence]] | External or internal reference used to identify the evidence. |
| `documentVersion` | string | Yes | [[ObjectiveEvidence]] | Version or revision of the referenced evidence document. |
| `sampleDate` | string (date-time) | Yes | [[ObjectiveEvidence]] | Offset-aware date and time associated with the sampled evidence, in ISO 8601 format. |

## Relationships

- `auditActivityId` connects this class to [[AuditActivity]].
- `auditRequirementId` connects this class to [[AuditRequirement]].
- `issuedByParticipantId` connects this class to [[AuditParticipant]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/objective-evidence.yaml)

← [[Home]]