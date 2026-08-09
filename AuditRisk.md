# AuditRisk

A risk or opportunity that can affect an [[AuditProgramme]] and its objectives.

## Fields

| Field | Type | Required | Explanation |
|---|---|:---:|---|
| `id` | integer (int32) | Yes | Unique identifier of the risk or opportunity. |
| `auditProgrammeId` | integer (int32) | Yes | Programme affected by the record. |
| `type` | string | Yes | Recommended values are `RISK` and `OPPORTUNITY`; other domain values are permitted. |
| `description` | string | Yes | Explanation of the risk or opportunity. |
| `likelihood` | string | Yes | Domain-defined likelihood assessment. |
| `impact` | string | Yes | Domain-defined impact assessment. |
| `treatment` | string | Yes | Planned or implemented response. |
| `ownerPersonId` | integer (int32) | Yes | Person responsible for the record. See [[Person]]. |
| `status` | string | Yes | Current lifecycle status. |
| `identifiedAt` | string (date-time) | Yes | Time at which the record was identified. |
| `reviewedAt` | string or null (date-time) | No | Most recent review time, when available. |

Likelihood and impact remain open strings because audit domains use different qualitative and
quantitative rating systems.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-risk.yaml)

← [[Home]]
