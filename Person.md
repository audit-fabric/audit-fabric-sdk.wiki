# Person

A person associated with an organization or audit.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[Person]] | Unique identifier of the person. |
| `organizationId` | integer (int32) | Yes | [[Person]] | Identifier of the organization with which the person is associated. See [[Organization]]. |
| `name` | string | Yes | [[Person]] | Full display name of the person. |
| `initials` | string | Yes | [[Person]] | Initials used to identify the person in concise audit records. |

## Relationships

- `organizationId` connects this class to [[Organization]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/person.yaml)

← [[Home]]