# AuditStatement

A categorized textual statement recorded against an audit programme or an audit.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `id` | integer (int32) | Yes | [[AuditStatement]] | Unique identifier of the audit statement. |
| `auditId` | integer (int32) | Conditional | [[AuditStatement]] | Identifier of the audit when the statement is audit-specific. See [[Audit]]. |
| `auditProgrammeId` | integer (int32) | Conditional | [[AuditStatement]] | Identifier of the programme when the statement is programme-specific. See [[AuditProgramme]]. |
| `nature` | string | Yes | [[AuditStatement]] | Nature of the audit statement, such as `SCOPE`, `REASON`, `NOTE`, `OBJECTIVE`, `RESULT`, or `UNRESOLVED`. Other values are permitted. |
| `description` | string | Yes | [[AuditStatement]] | Free-form statement recorded by the author. |
| `lang` | string | Yes | [[AuditStatement]] | Language of the description. |
| `recordedAt` | string (date-time) | Yes | [[AuditStatement]] | Offset-aware date and time at which the statement was recorded, in ISO 8601 format. |
| `recordedBy` | integer (int32) | Yes | [[AuditStatement]] | Identifier of the person who recorded the statement. See [[Person]]. |

## Recommended nature values

The following values promote interoperability but do not form a closed enumeration:

| Value | Recommended meaning |
|---|---|
| `SCOPE` | Organizational, physical, or technical boundaries covered by the audit. |
| `REASON` | Rationale supporting a recommendation or decision. |
| `NOTE` | General observation or contextual information. |
| `OBJECTIVE` | Intended purpose or goal of the audit. |
| `RESULT` | Outcome, conclusion, or other result narrative. |
| `UNRESOLVED` | Issue requiring further clarification or action. |

Implementations may introduce additional values when needed. Use stable uppercase identifiers to preserve interoperability across systems.

## Relationships

- `auditId` connects this class to [[Audit]].
- `auditProgrammeId` connects this class to [[AuditProgramme]].
- `recordedBy` connects this class to [[Person]].

## Contract notes

- Properties marked **Required** must be present.
- Exactly one of `auditId` and `auditProgrammeId` must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract as the `org.auditfabric.AuditStatement` interface; TypeScript exports the `AuditStatement` type.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-statement.yaml)

← [[Home]]
