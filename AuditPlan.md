# AuditPlan

The approved plan describing how an audit will be conducted.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AuditPlan]] | Unique identifier of the audit plan. |
| `auditId` | integer (int32) | Yes | [[AuditPlan]] | Identifier of the audit governed by this plan. See [[Audit]]. |
| `auditSiteId` | integer (int32) | Yes | [[AuditPlan]] | Identifier of the audit site covered by this plan. See [[AuditSite]]. |
| `preparedAt` | string (date-time) | Yes | [[AuditPlan]] | Offset-aware date and time at which the plan was prepared, in ISO 8601 format. |
| `auditPlanStartAt` | string (date-time) | Yes | [[AuditPlan]] | Offset-aware date and time at which the audit plan starts, in ISO 8601 format. |
| `auditPlanEndAt` | string (date-time) | Yes | [[AuditPlan]] | Offset-aware date and time at which the audit plan ends, in ISO 8601 format. |
| `plannedDuration` | integer (int32) | Yes | [[AuditPlan]] | Planned duration of the audit expressed in days. |
| `status` | string | Yes | [[AuditPlan]] | Current lifecycle status of the audit plan. |

## Relationships

- `auditId` connects this class to [[Audit]].
- `auditSiteId` connects this class to [[AuditSite]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-plan.yaml)

← [[Home]]