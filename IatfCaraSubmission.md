# IatfCaraSubmission

Submission of an IATF NC CARA response by an organization representative.

## Purpose

This is an optional IATF NC CARA extension class. Implementations associate extension objects with the corresponding core Audit Fabric objects in their own aggregate, adapter, persistence model, or API.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `representativeName` | string | Yes | [[IatfCaraSubmission]] | Name of the organization representative submitting the response. |
| `submittedAt` | string (date-time) | Yes | [[IatfCaraSubmission]] | Offset-aware date and time at which the response was submitted. |

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric.iatf`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/extensions/iatf.yaml)

← [[Home]]