# AuditSummary

Aggregated findings and notable conclusions from an audit.

## Purpose

This is a core Audit Fabric domain class. It is part of the vendor-neutral contract used to exchange audit data across implementations.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `minorNonconformities` | integer (int32) | Yes | [[AuditSummary]] | Number of minor nonconformities identified during the audit. |
| `majorNonconformities` | integer (int32) | Yes | [[AuditSummary]] | Number of major nonconformities identified during the audit. |
| `improvementOpportunities` | integer (int32) | Yes | [[AuditSummary]] | Number of improvement opportunities identified during the audit. |
| `strengths` | string | Yes | [[AuditSummary]] | Significant strengths or effective practices observed during the audit. |
| `unresolvedIssues` | string | Yes | [[AuditSummary]] | Issues that remain unresolved when the audit is concluded. |

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-summary.yaml)

← [[Home]]