# AuditStatement

A categorized textual statement recorded against an audit.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AuditStatement]] | Unique identifier of the audit statement. |
| `auditId` | integer (int32) | Yes | [[AuditStatement]] | Identifier of the audit to which the statement belongs. See [[Audit]]. |
| `nature` | string | Yes | [[AuditStatement]] | Nature of the audit statement. |
| `description` | string | Yes | [[AuditStatement]] | Free-form statement recorded by the author. |
| `lang` | string | Yes | [[AuditStatement]] | Language of the description. |
| `recordedAt` | string (date-time) | Yes | [[AuditStatement]] | Offset-aware date and time at which the statement was recorded, in ISO 8601 format. |
| `recordedBy` | integer (int32) | Yes | [[AuditStatement]] | Identifier of the person who recorded the statement. See [[Person]]. |

## Relationships

- `auditId` connects this class to [[Audit]].
- `recordedBy` connects this class to [[Person]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-statement.yaml)

← [[Home]]