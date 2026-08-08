# AuditRequirement

A normative requirement evaluated during an audit activity.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AuditRequirement]] | Unique identifier of the audit requirement. |
| `auditActivityId` | integer (int32) | Yes | [[AuditRequirement]] | Identifier of the audit activity in which the requirement is evaluated. See [[AuditActivity]]. |
| `auditStandardId` | integer (int32) | Yes | [[AuditRequirement]] | Identifier of the standard from which the requirement originates. See [[AuditStandard]]. |
| `clause` | string | Yes | [[AuditRequirement]] | Clause or section identifier within the audit standard. |
| `title` | string | Yes | [[AuditRequirement]] | Short title of the requirement. |
| `text` | string | Yes | [[AuditRequirement]] | Full normative text of the requirement. |

## Relationships

- `auditActivityId` connects this class to [[AuditActivity]].
- `auditStandardId` connects this class to [[AuditStandard]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-requirement.yaml)

← [[Home]]