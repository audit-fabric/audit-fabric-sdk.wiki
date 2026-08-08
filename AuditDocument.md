# AuditDocument

A document referenced or produced by an audit activity.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AuditDocument]] | Unique identifier of the document. |
| `auditActivityId` | integer (int32) | Yes | [[AuditDocument]] | Identifier of the audit activity associated with the document. See [[AuditActivity]]. |
| `name` | string | Yes | [[AuditDocument]] | Display name of the document. |
| `description` | string | Yes | [[AuditDocument]] | Explanation of the document and its relevance to the audit. |

## Relationships

- `auditActivityId` connects this class to [[AuditActivity]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-document.yaml)

← [[Home]]