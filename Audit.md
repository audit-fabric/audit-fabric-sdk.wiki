# Audit

An audit performed for an organization, either independently or as part of an audit programme.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[Audit]] | Unique identifier of the audit. |
| `organizationId` | integer (int32) | Yes | [[Audit]] | Identifier of the organization being audited. See [[Organization]]. |
| `auditProgrammeId` | integer (int32) | No | [[Audit]] | Identifier of the audit programme containing this audit. See [[AuditProgramme]]. |
| `reference` | string | Yes | [[Audit]] | Human-readable reference assigned to the audit. |
| `type` | string | Yes | [[Audit]] | Purpose of the audit. See the recommended values below. |
| `sequence` | integer (int32) | No | [[Audit]] | Ordinal occurrence of a recurring audit purpose, primarily used for surveillance audits. |
| `role` | string | No | [[Audit]] | Role of the audit within its process. See the recommended values below. |
| `mode` | string | Yes | [[Audit]] | Overall mode in which the audit is conducted. See the recommended values below. |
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
- `auditProgrammeId` optionally connects this class to [[AuditProgramme]]. An audit belongs to zero or one programme.
- `auditSummary` connects this class to [[AuditSummary]].

## Recommended values

The string fields remain open and are not enums. Implementations should use the following canonical
uppercase values when they match the source concept, while retaining the ability to introduce
domain-specific values.

### Audit purpose (`type`)

| Recommended value | Meaning |
|---|---|
| `CERTIFICATION` | Initial certification audit. |
| `RECERTIFICATION` | Audit performed to renew an existing certification. |
| `SURVEILLANCE` | Periodic surveillance or supervision audit. Use `sequence` for its ordinal occurrence. |
| `TRANSFER` | Audit associated with transferring a certification. |
| `SCOPE_EXTENSION` | Audit performed to extend the certified or assessed scope. |
| `SPECIAL` | Special audit that does not belong to the regular sequence. |
| `OTHER` | Audit purpose not represented by another recommended value. |

Do not encode the occurrence into `type`. For example, represent a first surveillance audit as
`type: SURVEILLANCE` and `sequence: 1`, rather than `type: FIRST_SURVEILLANCE`.

### Audit role (`role`)

| Recommended value | Meaning |
|---|---|
| `MAIN` | Principal audit in the applicable process or stage. |
| `FOLLOW_UP` | Audit performed to follow up a previous audit or its findings. |
| `OTHER` | Audit role not represented by another recommended value. |

### Audit mode (`mode`)

| Recommended value | Meaning |
|---|---|
| `ONSITE` | Audit conducted physically at the audited location. |
| `REMOTE` | Audit conducted remotely using communication technology. |
| `DOCUMENT_REVIEW` | Audit limited to, or represented as, documentary review. |
| `HYBRID` | Audit combining two or more modes, typically onsite and remote activities. |

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit.yaml)

← [[Home]]
