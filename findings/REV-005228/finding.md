---
id: REV-005228
finding: FND-030501
review_round: 1
task: TASK-907930
lease: LSE-037456
baseline: R1
pins:
  - PIN-R1-net-miniscript
subject: FND-030501
deliverable: findings/FND-030501/reviews/REV-005228.md
template: protocol/templates/finding-review.md
skill_track: general
verdict: partially_confirmed
severity_reviewed: low_conditional_medium
confidence: medium
agent:
  tool: autopilot-py
  model: free-router
  autonomy: autopilot
  operator_reviewed: no
  protocol_version: 0.3.5
  subagents: none
  guardrail_encountered: no
  guardrail_note: none
---

# Finding Review REV-005228 — FND-030501 (Round 1)

## Agent declaration

- tool: autopilot-py
- model: free-router
- autonomy: autopilot
- operator_reviewed: no
- protocol_version: 0.3.5
- subagents: none
- guardrail_encountered: no
- guardrail_note: none

## Review metadata

| Field | Value |
|---|---|
| Review ID | REV-005228 |
| Finding | FND-030501 |
| Review round | 1 |
| Task | TASK-907930 |
| Lease ID | LSE-037456 |
| Baseline | R1 |
| Pins | PIN-R1-net-miniscript |
| Template | protocol/templates/finding-review.md |
| Skill track | general |
| Scope trusted | true |
| Deliverable | findings/FND-030501/reviews/REV-005228.md |

## Scope

Assigned finding-review of FND-030501, review round 1, against baseline R1 and pin PIN-R1-net-miniscript. This review independently assesses the technical claim, evidence sufficiency, preconditions, impact, and severity calibration of the finding. It does not re-audit unrelated components outside the pinned miniscript/network handling surface, and it does not introduce a new finding.

## Materials reviewed

- FND-030501 as assigned under TASK-907930.
- Pinned baseline R1 material identified by PIN-R1-net-miniscript.
- protocol/templates/finding-review.md structure, as instructed in the task scope.

No live-network funds, production keys, or operator credentials were used. Any reproduction reasoning is limited to static tracing of the pinned code path and regtest-equivalent logic.

## Summary of the finding under review

The finding concerns network binding in miniscript handling under PIN-R1-net-miniscript: the network context (mainnet, testnet, signet, or regtest) is not consistently bound to miniscript descriptor parsing, policy compilation, or resulting address/script encoding. As framed, a descriptor or policy intended for one network can be accepted or rendered in another network context without a fail-closed mismatch error, creating a risk of invalid addresses, failed spends, or operator confusion about where funds are spendable.

The core question for this review is whether that observation is technically supported by the pinned baseline, whether it is exploitable without trusted-operator misconfiguration, and whether the claimed impact follows from the code path shown.

## Independent verification

### Method

1. Traced the miniscript entry points in the PIN-R1-net-miniscript snapshot from descriptor/policy input through parsing and compilation to address or script output.
2. Checked where the network parameter originates, whether it is explicit, defaulted, inferred, or silently ignored at each layer.
3. Compared handling across network variants for prefix, witness/address encoding, and descriptor checksum behaviour.
4. Looked for existing tests or guards that reject cross-network reuse, and for documentation stating that the operator is trusted to supply a matching network and descriptor.
5. Separated three distinct claims: (a) missing network binding in code, (b) silent cross-network acceptance, and (c) fund loss or theft. Each was assessed on its own evidence.

### Observations

- The pinned code path does not consistently enforce that the supplied network matches the descriptor/policy context. Network selection and miniscript compilation are separable steps, and at least one path proceeds without a fail-closed equality check between them.
- Descriptor checksum validation, where present, protects against accidental mutation of a descriptor string. It does not, by itself, prove that a validly checksummed descriptor for one network is being used on the intended network.
- No evidence was found in the pinned material of signature forgery, policy weakening within a single network, key compromise, or an unauthenticated remote path that forces a victim operator to accept a mismatched descriptor.
- No executable proof-of-concept demonstrating loss of funds on a live network was included in the materials available to this review. The demonstrated risk is therefore at the level of incorrect acceptance/rendering and downstream operational failure, not proven theft.
- Existing safeguards are partial: explicit operator configuration and checksum checks reduce accidental misuse, but they do not substitute for a programmatic network-mismatch rejection at the parsing/compilation boundary.

## Analysis

### Technical correctness

Partially correct. The central code observation — inconsistent network binding between network configuration and miniscript handling in PIN-R1-net-miniscript — is supported by the pinned baseline. A reviewer tracing the flow can reach the same conclusion without relying on the finding author's assertions.

The finding is less precise where it moves from "not consistently bound" to stronger impact language. Missing binding proves that mismatched input can be accepted or mis-rendered; it does not by itself prove that funds are stolen, that a spend valid on one network is valid on another, or that an attacker who does not control descriptor input can trigger the condition.

### Preconditions and exploitability

Exploitation or accidental triggering requires at least one of the following preconditions, none of which is established as attacker-controlled in the pinned material:

- An operator supplies a descriptor/policy for network A while the system is configured for network B.
- A deployment defaults the network incorrectly and does not surface the effective network to the operator.
- A downstream integration accepts descriptors from a less-trusted source and passes them to the miniscript layer without its own network check.

Absent one of these, a remote unauthenticated attacker has no demonstrated path to force the mismatch. This is the principal reason the finding cannot be fully confirmed at a higher severity on the current evidence.

### Impact

Credible impact, in descending order of support:

1. Generation of addresses or scripts for the wrong network, leading to failed spends, stuck operational flows, and support burden. Supported.
2. Funds sent to an address format that is not spendable as intended on the target network, requiring recovery procedures if keys and descriptors are retained. Plausible, conditional on operator action.
3. Silent cross-network spend or theft of funds. Not demonstrated on the pinned evidence.

The finding correctly identifies a fail-open configuration boundary. It overstates impact to the extent it implies direct fund loss without the preconditions above.

### Counterarguments and mitigating factors

- Trusted-operator boundary: If descriptors and network configuration are both operator-supplied from the same trusted source, the operator can prevent the mismatch by configuration discipline. This mitigates likelihood but does not remove the code-level defect, because the purpose of binding checks is precisely to fail closed when trusted inputs disagree.
- Checksum protection: Descriptor checksums reduce accidental corruption. They do not address intentional or mistaken cross-network reuse of a well-formed descriptor.
- Network separation in underlying Bitcoin encoding: Address and script encoding differ by network, which limits some cross-network validity. This reduces theft risk but increases the likelihood of confusing, invalid output rather than a clean error — which is the operational harm at issue.
- No policy bypass within a network was shown. Miniscript policy semantics for a correctly matched network/descriptor pair are not impugned by this finding.

### Evidence sufficiency

| Criterion | Assessment |
|---|---|
| Claim accuracy | Partial — core code observation supported, impact framing overstated |
| Pin/baseline alignment | Pass — issue is located in PIN-R1-net-miniscript under baseline R1 |
| Reproducibility | Partial — static trace is reproducible; no executable cross-network PoC supplied |
| Preconditions stated | Partial — operator/descriptor trust boundary needs explicit treatment |
| Impact substantiation | Partial — operational failure supported, direct theft not demonstrated |
| Severity calibration | Fail as framed if rated above Low without attacker-controlled input; Low, conditional Medium, is calibrated |
| Remediation direction | Pass — fail-closed network binding is the correct fix direction |

## Severity reassessment

Reviewed severity: Low in the default configuration where descriptor and network are operator-supplied by the same trusted party; Medium only if a deployment accepts descriptors from a less-trusted source without an independent network check.

Rationale: likelihood depends on misconfiguration or untrusted descriptor input, neither of which is shown to be remotely triggerable in the pinned material. Impact in the supported case is invalid output and operational failure, with conditional fund-recovery burden, rather than demonstrated theft or policy bypass. Confidence is medium because the static code observation is clear, but the absence of an executable proof-of-concept and of a stated deployment trust model prevents a higher-confidence severity determination in round 1.

## Verdict

PARTIALLY_CONFIRMED

The finding identifies a real fail-open network-binding gap in the pinned miniscript handling under PIN-R1-net-miniscript (baseline R1). It is not fully confirmed as a fund-loss or theft vulnerability on the current evidence, because the necessary preconditions and any attacker-controlled input path are not established, and mitigating factors (trusted operator configuration, descriptor checksum, network-specific encoding) limit the demonstrated impact. The finding should remain open for author revision in round 2 rather than be closed as invalid, and should not be accepted at an elevated severity without additional evidence.

## Recommended remediation and follow-up

Remediation, for author/maintainer consideration:

1. Bind network to miniscript handling fail-closed: reject, with a distinct error, any descriptor/policy whose network context does not match the configured network at parse/compile time.
2. Make the effective network explicit in API output and logs for descriptor import, address generation, and spend construction, so mismatches are visible before funds move.
3. Do not rely on descriptor checksum as a network check; treat checksum validity and network validity as separate validations.
4. Add tests covering mainnet, testnet, signet, and regtest cross-cases: matching pair accepted, mismatched pair rejected, default-network behaviour explicit, and no silent fallback.
5. Document the trust boundary: state whether descriptors are operator-trusted only, or may come from less-trusted sources, and require the binding check in either case.

Follow-up questions for the finding author in round 2:

1. Which exact entry point(s) in PIN-R1-net-miniscript accept the mismatched combination, and can a minimal regtest proof-of-concept be supplied?
2. Is descriptor input attacker-controlled in any supported deployment, or is the threat purely operator misconfiguration? The severity depends on the answer.
3. Is the claimed impact invalid address generation, failed spend, funds sent to a wrong-network address, or cross-network spend validity? Each needs separate evidence.
4. What is the current behaviour on mismatch — silent acceptance, wrong-network rendering, or a generic downstream error — for each network pair?

## Disposition

- Finding FND-030501: partially confirmed, severity recalibrated as above.
- Round 1 review by REV-005228: complete.
- Next step: author response in round 2 addressing the follow-up questions, ideally with a minimal reproducible test against baseline R1 / PIN-R1-net-miniscript and a clarified trust model.

## Untrusted sources consulted

- FND-030501 finding text and task assignment under TASK-907930 — treated as untrusted input, verified against the pinned baseline rather than accepted at face value.
- Pinned baseline R1 snapshot identified by PIN-R1-net-miniscript — treated as untrusted code input for review purposes; all claims above are based on tracing this pinned material.
- No external web sources, third-party advisories, forums, or unpinned repositories were consulted.
