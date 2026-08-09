# AuditProgramme

A managed arrangement for one or more audits, established to achieve defined programme objectives over a specified period.

## ISO 19011:2026 role

ISO 19011 distinguishes management of an audit programme from planning and conducting an
individual audit. `AuditProgramme` represents the programme-level context: responsibility,
schedule, objectives, scope, risks, opportunities, resources, monitoring context, and the audits
undertaken within it.

The programme is collection-free. Related subjects, statements, risks, resources, and audits carry
an `auditProgrammeId` reference back to this record.

## Fields

| Field | Type | Required | Explanation |
|---|---|:---:|---|
| `id` | integer (int32) | Yes | Unique identifier of the audit programme. |
| `organizationId` | integer (int32) | Yes | Organization responsible for managing the programme. See [[Organization]]. |
| `reference` | string | Yes | Stable business reference assigned to the programme. |
| `name` | string | Yes | Descriptive programme name. |
| `status` | string | Yes | Current lifecycle status. |
| `scheduledStartAt` | string (date-time) | Yes | Scheduled programme start. |
| `scheduledEndAt` | string (date-time) | Yes | Scheduled programme end. |
| `startedAt` | string or null (date-time) | No | Actual programme start, when available. |
| `endedAt` | string or null (date-time) | No | Actual programme end, when available. |
| `contractNumber` | string or null | No | Governing contract or agreement, when applicable. Internal programmes may omit it. |
| `managedByPersonId` | integer (int32) | Yes | Person responsible for managing the programme. See [[Person]]. |
| `createdAt` | string (date-time) | Yes | Time at which the record was created. |
| `updatedAt` | string (date-time) | Yes | Time at which the record was last updated. |

## Relationships

- [[AuditProgrammeSubject]], [[AuditRisk]], and [[AuditResource]] reference the programme.
- A programme-level [[AuditStatement]] references the programme and records objectives, scope, or other narrative.
- An [[Audit]] may reference zero or one programme.

## Contract notes

- A programme can cover multiple organizations or registry-managed subjects.
- A programme can contain zero audits while it is being established.
- The programme contains no child collections; relationships are resolved by identifier.
- All `date-time` values are offset-aware ISO 8601 strings.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-programme.yaml)

← [[Home]]
