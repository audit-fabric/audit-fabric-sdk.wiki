# IatfNcCaraNonconformity

IATF NC CARA fields associated with an Audit Fabric nonconformity.

## Purpose

This is an optional IATF NC CARA extension class. Implementations associate extension objects with the corresponding core Audit Fabric objects in their own aggregate, adapter, persistence model, or API.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `observedProcess` | string | Yes | [[IatfNcCaraNonconformity]] | Audited process in which the nonconformity was observed. |
| `standardClauses` | array<[[IatfStandardClause]]> | Yes | [[IatfNcCaraNonconformity]] | IATF or related standard clauses associated with the nonconformity. |
| `classificationJustification` | string | Yes | [[IatfNcCaraNonconformity]] | Auditor rationale for assigning the nonconformity classification. |
| `maximumDueDate15Days` | string (date-time) | No | [[IatfNcCaraNonconformity]] | Offset-aware date and time of the maximum 15-day response deadline when required by the applicable IATF rules. |
| `maximumDueDate60Days` | string (date-time) | No | [[IatfNcCaraNonconformity]] | Offset-aware date and time of the maximum 60-day response deadline when required by the applicable IATF rules. |
| `auditorApproval` | [[IatfCaraAuditorApproval]] | Yes | [[IatfNcCaraNonconformity]] | Auditor identity and closing-meeting approval details. |
| `organizationResponse` | [[IatfCaraOrganizationResponse]] | Yes | [[IatfNcCaraNonconformity]] | Seven-step response completed by the audited organization. |
| `certificationBodyReview` | [[IatfCaraCertificationBodyReview]] | Yes | [[IatfNcCaraNonconformity]] | Certification-body review and decision. |

## Relationships

- Associates with a core [[Nonconformity]] in an implementation-defined aggregate.
- `standardClauses` connects this class to [[IatfStandardClause]].
- `auditorApproval` connects this class to [[IatfCaraAuditorApproval]].
- `organizationResponse` connects this class to [[IatfCaraOrganizationResponse]].
- `certificationBodyReview` connects this class to [[IatfCaraCertificationBodyReview]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric.iatf`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/extensions/iatf.yaml)

← [[Home]]