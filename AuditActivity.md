# AuditActivity

A scheduled activity performed as part of an audit plan.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AuditActivity]] | Unique identifier of the audit activity. |
| `auditPlanId` | integer (int32) | Yes | [[AuditActivity]] | Identifier of the audit plan containing the activity. See [[AuditPlan]]. |
| `scheduledAt` | string (date-time) | Yes | [[AuditActivity]] | Offset-aware date and time at which the activity is scheduled, in ISO 8601 format. |
| `startedAt` | string (nullable) (date-time) | No | [[AuditActivity]] | Offset-aware date and time at which execution of the activity actually started, in ISO 8601 format, when available. |
| `endedAt` | string (nullable) (date-time) | No | [[AuditActivity]] | Offset-aware date and time at which execution of the activity actually ended, in ISO 8601 format, when available. |
| `activityType` | string | Yes | [[AuditActivity]] | Classification of the planned audit activity. |
| `status` | string | Yes | [[AuditActivity]] | Current lifecycle status of the activity. |

## Relationships

- `auditPlanId` connects this class to [[AuditPlan]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-activity.yaml)

← [[Home]]