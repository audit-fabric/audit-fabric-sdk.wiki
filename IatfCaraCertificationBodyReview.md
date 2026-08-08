# IatfCaraCertificationBodyReview

Certification-body review of the organization's IATF NC CARA response.

## Purpose

This is an optional IATF NC CARA extension class. Implementations associate extension objects with the corresponding core Audit Fabric objects in their own aggregate, adapter, persistence model, or API.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `reviewedAt` | string (date-time) | Yes | [[IatfCaraCertificationBodyReview]] | Offset-aware date and time at which the certification body reviewed the response. |
| `decision` | string | Yes | [[IatfCaraCertificationBodyReview]] | Certification-body decision, such as accepted or rejected. |
| `comments` | string | Yes | [[IatfCaraCertificationBodyReview]] | Reviewer comments and evidence considered in reaching the decision. |
| `reviewerName` | string | Yes | [[IatfCaraCertificationBodyReview]] | Name of the certification-body reviewer. |

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric.iatf`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/extensions/iatf.yaml)

← [[Home]]