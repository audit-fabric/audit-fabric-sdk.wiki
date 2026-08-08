# IatfCaraAuditorApproval

Auditor approval information recorded for an IATF NC CARA nonconformity.

## Purpose

This is an optional IATF NC CARA extension class. Implementations associate extension objects with the corresponding core Audit Fabric objects in their own aggregate, adapter, persistence model, or API.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `auditorName` | string | Yes | [[IatfCaraAuditorApproval]] | Name of the certification-body auditor who issued the nonconformity. |
| `auditorId` | string | Yes | [[IatfCaraAuditorApproval]] | IATF identifier of the certification-body auditor. |
| `auditClosingMeetingDate` | string (date-time) | Yes | [[IatfCaraAuditorApproval]] | Offset-aware date and time of the audit closing meeting. |
| `signatureRequired` | boolean | Yes | [[IatfCaraAuditorApproval]] | Whether the source report requires a handwritten or digital signature. |

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric.iatf`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/extensions/iatf.yaml)

← [[Home]]