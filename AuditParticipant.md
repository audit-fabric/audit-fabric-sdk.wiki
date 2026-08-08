# AuditParticipant

A person participating in an audit in a defined role.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AuditParticipant]] | Unique identifier of the audit participation record. |
| `personId` | integer (int32) | Yes | [[AuditParticipant]] | Identifier of the participating person. See [[Person]]. |
| `auditId` | integer (int32) | Yes | [[AuditParticipant]] | Identifier of the audit in which the person participates. See [[Audit]]. |
| `role` | string | Yes | [[AuditParticipant]] | Role performed by the participant during the audit. |

## Relationships

- `personId` connects this class to [[Person]].
- `auditId` connects this class to [[Audit]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-participant.yaml)

← [[Home]]