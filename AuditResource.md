# AuditResource

A resource allocated or required for implementing an [[AuditProgramme]].

## Fields

| Field | Type | Required | Explanation |
|---|---|:---:|---|
| `id` | integer (int32) | Yes | Unique identifier of the programme resource. |
| `auditProgrammeId` | integer (int32) | Yes | Programme for which the resource is allocated or required. |
| `type` | string | Yes | Recommended values are `PERSONNEL`, `TIME`, `FINANCIAL`, `TECHNOLOGY`, `EXPERTISE`, `FACILITY`, and `OTHER`. |
| `description` | string | Yes | Explanation of the resource and its use. |
| `quantity` | number (double) | Yes | Non-negative amount allocated or required. |
| `unit` | string | Yes | Domain-defined unit for the quantity. |
| `status` | string | Yes | Current availability or allocation status. |
| `personId` | integer or null (int32) | No | Person represented by the resource, when applicable. See [[Person]]. |
| `organizationId` | integer or null (int32) | No | Organization providing the resource, when applicable. See [[Organization]]. |

The open `type` and `unit` fields keep the model useful across audit domains while the optional
references support resources supplied by known people or organizations.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/schemas/audit-resource.yaml)

← [[Home]]
