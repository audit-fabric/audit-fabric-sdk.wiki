# IatfCaraResponseSection

Content and supporting attachments for one IATF NC CARA response step.

## Purpose

This is an optional IATF NC CARA extension class. Implementations associate extension objects with the corresponding core Audit Fabric objects in their own aggregate, adapter, persistence model, or API.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `content` | string | Yes | [[IatfCaraResponseSection]] | Response content as plain text or sanitized rich text supplied by the source system. |
| `attachmentReferences` | array<string> | No | [[IatfCaraResponseSection]] | Identifiers or URIs of attachments supporting this response step. |

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric.iatf`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/extensions/iatf.yaml)

← [[Home]]