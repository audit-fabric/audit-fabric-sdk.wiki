# AuditCycle

A contractual or organizational period in which one or more audits are performed.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AuditCycle]] | Unique identifier of the audit cycle. |
| `organizationId` | integer (int32) | Yes | [[AuditCycle]] | Identifier of the organization associated with the cycle. See [[Organization]]. |
| `contractNumber` | string | Yes | [[AuditCycle]] | Contract or agreement number governing the audit cycle. |
| `status` | string | Yes | [[AuditCycle]] | Current lifecycle status of the audit cycle. |
| `scheduledStartAt` | string (date-time) | Yes | [[AuditCycle]] | Offset-aware date and time at which the audit cycle is scheduled to start, in ISO 8601 format. |
| `scheduledEndAt` | string (date-time) | Yes | [[AuditCycle]] | Offset-aware date and time at which the audit cycle is scheduled to end, in ISO 8601 format. |

## Relationships

- `organizationId` connects this class to [[Organization]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-cycle.yaml)

← [[Home]]