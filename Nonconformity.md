# Nonconformity

A finding that records failure to satisfy an applicable requirement.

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
| `grade` | string | Yes | [[Nonconformity]] | Severity or classification assigned to the nonconformity. |
| `fact` | string | Yes | [[Nonconformity]] | Verifiable condition or fact observed by the audit team. |
| `objectiveEvidence` | string | Yes | [[Nonconformity]] | Evidence supporting the recorded nonconformity. |
| `contraryRequirement` | string | Yes | [[Nonconformity]] | Requirement that the observed condition fails to satisfy. |
| `dueDate` | string (date-time) | Yes | [[Nonconformity]] | Offset-aware date and time by which the nonconformity is expected to be addressed, in ISO 8601 format. |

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

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/nonconformity.yaml)

← [[Home]]