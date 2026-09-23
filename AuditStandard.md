# AuditStandard

A standard, regulation, or internal framework used as audit criteria.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AuditStandard]] | Unique identifier of the audit standard. |
| `standardCode` | string | Yes | [[AuditStandard]] | Recognized code or abbreviation of the standard. |
| `standardTitle` | string | Yes | [[AuditStandard]] | Official or commonly used title of the standard. |
| `standardEdition` | string | Yes | [[AuditStandard]] | Edition, revision, or publication year of the standard. |

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-standard.yaml)

← [[Home]]
