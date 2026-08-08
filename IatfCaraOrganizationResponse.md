# IatfCaraOrganizationResponse

Corrective-action response completed by the audited organization using the IATF NC CARA seven-step method.

## Purpose

This is an optional IATF NC CARA extension class. Implementations associate extension objects with the corresponding core Audit Fabric objects in their own aggregate, adapter, persistence model, or API.

## Fields

| Field | Type | Required | Defined by | Explanation |
|---|---|:---:|---|---|
| `containmentAction` | [[IatfCaraResponseSection]] | Yes | [[IatfCaraOrganizationResponse]] | S1 containment action, timing, and responsible person. |
| `containmentEvidence` | [[IatfCaraResponseSection]] | Yes | [[IatfCaraOrganizationResponse]] | S2 evidence that containment was implemented. |
| `rootCauseAnalysis` | [[IatfCaraResponseSection]] | Yes | [[IatfCaraOrganizationResponse]] | S3 root-cause analysis performed by the organization. |
| `rootCauseAffectsSimilarProcessesOrProducts` | boolean | No | [[IatfCaraOrganizationResponse]] | Whether the identified root cause affects similar processes or products. |
| `rootCauseImpactExplanation` | string | No | [[IatfCaraOrganizationResponse]] | Explanation of the root cause's impact, or lack of impact, on similar processes or products. |
| `rootCauseResult` | [[IatfCaraResponseSection]] | Yes | [[IatfCaraOrganizationResponse]] | S4 concluded root cause. |
| `systemicCorrectiveActions` | [[IatfCaraResponseSection]] | Yes | [[IatfCaraOrganizationResponse]] | S5 systemic corrective actions, timing, and responsible people. |
| `implementationEvidence` | [[IatfCaraResponseSection]] | Yes | [[IatfCaraOrganizationResponse]] | S6 evidence that systemic corrective actions were implemented. |
| `effectivenessVerification` | [[IatfCaraResponseSection]] | Yes | [[IatfCaraOrganizationResponse]] | S7 actions and evidence used to verify effective implementation. |
| `submissions` | array<[[IatfCaraSubmission]]> | Yes | [[IatfCaraOrganizationResponse]] | Organization representatives who submitted the corrective-action response. |

## Relationships

- `containmentAction` connects this class to [[IatfCaraResponseSection]].
- `containmentEvidence` connects this class to [[IatfCaraResponseSection]].
- `rootCauseAnalysis` connects this class to [[IatfCaraResponseSection]].
- `rootCauseResult` connects this class to [[IatfCaraResponseSection]].
- `systemicCorrectiveActions` connects this class to [[IatfCaraResponseSection]].
- `implementationEvidence` connects this class to [[IatfCaraResponseSection]].
- `effectivenessVerification` connects this class to [[IatfCaraResponseSection]].
- `submissions` connects this class to [[IatfCaraSubmission]].

## Contract notes

- Properties marked **Required** must be present.
- The schema rejects unspecified additional properties.
- `date-time` values are offset-aware ISO 8601 strings.
- Java exposes this contract in `org.auditfabric.iatf`; TypeScript exports the same class name.

## Source

[Canonical OpenAPI definition](https://github.com/audit-fabric/audit-fabric-sdk/blob/main/typescript/openapi/extensions/iatf.yaml)

← [[Home]]