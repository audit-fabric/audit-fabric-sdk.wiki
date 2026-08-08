# Organization

A legal or organizational entity that participates in the audit ecosystem.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[Organization]] | Unique identifier of the organization. |
| `name` | string | Yes | [[Organization]] | Registered or commonly used name of the organization. |
| `mainContact` | string | Yes | [[Organization]] | Name of the organization's principal audit contact. |
| `phone` | string | Yes | [[Organization]] | Telephone number of the principal audit contact. |
| `email` | string (email) | Yes | [[Organization]] | Email address of the principal audit contact. |
| `employeeCount` | integer (int32) | Yes | [[Organization]] | Number of employees in the organization or applicable audit scope. |

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/organization.yaml)

← [[Home]]