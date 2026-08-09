# AuditProgrammeSubject

A subject included within the scope of an [[AuditProgramme]].

## Fields

| Field | Type | Required | Explanation |
|---|---|:---:|---|
| `id` | integer (int32) | Yes | Unique identifier of the programme-subject association. |
| `auditProgrammeId` | integer (int32) | Yes | Programme that covers the subject. |
| `subjectType` | string | Yes | Kind of subject. Recommended values are `ORGANIZATION`, `PARTNER_REGISTRY`, `SITE`, `PROCESS`, `SYSTEM`, and `OTHER`. |
| `subjectId` | string | Yes | Identifier in the subject's authoritative registry or domain. |
| `description` | string or null | No | Additional explanation of the subject and its relevance. |

`subjectType` is open so the core remains cross-domain. A string `subjectId` permits identifiers
from tenant, partner, regulatory, or other registries without imposing one identifier format.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-programme-subject.yaml)

← [[Home]]
