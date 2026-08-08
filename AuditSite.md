# AuditSite

A physical or organizational location included in an audit scope.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AuditSite]] | Unique identifier of the audit site. |
| `organizationId` | integer (int32) | Yes | [[AuditSite]] | Identifier of the organization responsible for the site. See [[Organization]]. |
| `name` | string | Yes | [[AuditSite]] | Display name of the site. |
| `address` | string | Yes | [[AuditSite]] | Postal or physical address of the site. |
| `headOffice` | boolean | Yes | [[AuditSite]] | Whether the site is the organization's head office. |

## Relationships

- `organizationId` connects this class to [[Organization]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-site.yaml)

← [[Home]]