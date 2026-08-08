# IatfNcCaraAudit

Audit-level identifiers and tool metadata required by IATF NC CARA.

## Purpose

This is an optional IATF NC CARA extension class. Implementations associate extension objects with the corresponding core Audit Fabric objects in their own aggregate, adapter, persistence model, or API.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `reportName` | string | Yes | [[IatfNcCaraAudit]] | Name or number assigned to the NC CARA report. |
| `ruleEdition` | string | Yes | [[IatfNcCaraAudit]] | Edition of the IATF NC CARA rules used to prepare the report. |
| `caraVersion` | string | Yes | [[IatfNcCaraAudit]] | Version of the NC CARA application or file format. |
| `certificationBodyId` | string | Yes | [[IatfNcCaraAudit]] | IATF identification number of the certification body. |
| `certificationBodyCertificates` | array<string> | Yes | [[IatfNcCaraAudit]] | Certification-body certificate numbers covered by the audit. |
| `uniqueSiteIdentifier` | string | Yes | [[IatfNcCaraAudit]] | IATF Unique Site Identifier (USI) of the audited manufacturing site. |
| `iatfCertificateNumber` | string | Yes | [[IatfNcCaraAudit]] | IATF certificate number associated with the audited site. |

## Relationships

- Associates with a core [[Audit]] in an implementation-defined aggregate.

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric.iatf`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/extensions/iatf.yaml)

← [[Home]]