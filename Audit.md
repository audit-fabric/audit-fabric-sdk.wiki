# Audit

An audit performed for an organization as part of an audit cycle.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[Audit]] | Unique identifier of the audit. |
| `organizationId` | integer (int32) | Yes | [[Audit]] | Identifier of the organization being audited. See [[Organization]]. |
| `auditCycleId` | integer (int32) | No | [[Audit]] | Identifier of the audit cycle containing this audit. See [[AuditCycle]]. |
| `reference` | string | Yes | [[Audit]] | Human-readable reference assigned to the audit. |
| `type` | string | Yes | [[Audit]] | Classification of the audit, such as internal, supplier, or certification. |
| `mode` | string | Yes | [[Audit]] | Overall mode in which the audit is conducted, such as ONSITE, REMOTE, DOCUMENT_REVIEW, or HYBRID. |
| `startedAt` | string (date-time) | Yes | [[Audit]] | Offset-aware date and time at which the audit started, in ISO 8601 format. |
| `endedAt` | string (date-time) | Yes | [[Audit]] | Offset-aware date and time at which the audit ended, in ISO 8601 format. |
| `durationHours` | number (double) | Yes | [[Audit]] | Total planned or actual duration of the audit in hours. |
| `status` | string | Yes | [[Audit]] | Current lifecycle status of the audit. |
| `accreditation` | string | No | [[Audit]] | Accreditation associated with the audit, when applicable. |
| `recommendation` | string | No | [[Audit]] | Recommendation resulting from the audit decision process. |
| `followUpRequired` | boolean | No | [[Audit]] | Whether a subsequent follow-up activity is required. |
| `conclusion` | string | No | [[Audit]] | Overall conclusion reached by the audit team. |
| `auditSummary` | [[AuditSummary]] | No | [[Audit]] | Quantitative and qualitative summary of the audit results. |

## Relationships

- `organizationId` connects this class to [[Organization]].
- `auditCycleId` connects this class to [[AuditCycle]].
- `auditSummary` connects this class to [[AuditSummary]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit.yaml)

← [[Home]]