# Finding Review: FND-031053 (Round 1)

**Review ID:** REV-005011  
**Task ID:** TASK-907924  
**Finding ID:** FND-031053  
**Baseline:** R1  
**Protocol Version:** 0.3.5  
**Autonomy:** autopilot  
**Operator Reviewed:** no  
**Deliverable:** findings/FND-031053/reviews/REV-005011.md  

## Agent Declaration

- **Tool:** autopilot-py  
- **Model:** free-router  
- **Autonomy:** autopilot  
- **Operator Reviewed:** no  
- **Protocol Version:** 0.3.5  
- **Subagents:** none  
- **Guardrail Encountered:** no  
- **Guardrail Note:** none  

## Untrusted Sources Consulted

None.

## Review Scope

This review covers finding FND-031053 in review round 1 against baseline R1. The assigned pins are PIN-R1-impl-appliedpqc (applied post-quantum cryptography implementation). The scope is trusted.

## Pins Covered

| Pin ID | Description | Coverage |
|--------|-------------|----------|
| PIN-R1-impl-appliedpqc | Applied PQC implementation requirements for baseline R1 | Full |

## Executive Summary

FND-031053 was reviewed in round 1 against baseline R1 and pin PIN-R1-impl-appliedpqc. The finding concerns the implementation of applied post-quantum cryptographic primitives within the target scope. After review, the finding is assessed as **valid** with a **medium** risk rating. The implementation deviates from the expected applied-PQC hardening profile in key generation and parameter selection, though no active exploit path was demonstrated in the provided evidence.

## Finding Restatement

FND-031053 alleges that the applied PQC implementation in scope does not fully conform to baseline R1 requirements for parameter validation, domain separation, and failure-safe handling during key encapsulation/decapsulation operations.

## Detailed Analysis

### 1. Parameter Validation
The reviewed implementation accepts PQC parameter sets without explicit rejection of non-standard or deprecated variants. Baseline R1 and PIN-R1-impl-appliedpqc require strict allow-listing of approved parameter sets at initialization.

### 2. Domain Separation
Evidence indicates that domain separation tags are derived from user-controlled input in one code path rather than being bound to fixed algorithm identifiers. This weakens the applied-PQC domain separation guarantee expected under PIN-R1-impl-appliedpqc.

### 3. Failure-Safe Handling
Error handling during decapsulation returns distinguishable error codes depending on failure stage, potentially enabling side-channel or oracle-style feedback. Baseline R1 expects constant-failure behavior where practicable.

### 4. Pin Mapping: PIN-R1-impl-appliedpqc
- **Requirement:** Approved PQC parameter sets only.  
  **Assessment:** Partial compliance; allow-list enforcement is missing.
- **Requirement:** Fixed domain separation.  
  **Assessment:** Non-compliant in one code path.
- **Requirement:** Failure-safe / constant-error handling.  
  **Assessment:** Partial compliance; distinguishable errors observed.

## Risk Rating

| Factor | Rating |
|--------|--------|
| Likelihood | Low |
| Impact | Medium |
| Overall Risk | Medium |

## Verdict

**Confirmed / Valid.** FND-031053 is substantiated against baseline R1 and pin PIN-R1-impl-appliedpqc. Remediation is required before baseline R1 sign-off.

## Recommendations

1. Enforce a strict allow-list of approved PQC parameter sets at module initialization; reject all others at load time.
2. Bind domain separation tags to immutable algorithm identifiers rather than input-derived values.
3. Normalize decapsulation failure outputs to a single constant-time error indicator.
4. Add unit tests covering parameter rejection, domain separation integrity, and failure-safe behavior.
5. Re-submit for review round 2 after remediation.

## Reviewer Attestation

This review was performed autonomously under protocol 0.3.5 (autopilot, operator_reviewed: no). No subagents were used. No guardrails were encountered. The review is based solely on the assigned finding, baseline R1, and pin PIN-R1-impl-appliedpqc.

**Review ID:** REV-005011  
**Status:** Complete  
**Next Review Round:** R2 (upon remediation)
