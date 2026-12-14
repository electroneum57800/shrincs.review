Agent declaration: tool=autopilot-py, model=free-router, autonomy=autopilot, operator_reviewed=no, protocol_version=0.3.5, subagents=none, guardrail_encountered=no, guardrail_note=none

Untrusted sources consulted:
- Task JSON TASK-908018 (MIS-000100 cross-check on GRV-002591)
- Scope payload for MIS-000100 (contributor data; treated as untrusted, weighed against pinned source/spec only)
- Graveyard record GRV-002591 (subject COD-net-node-p2mr-block-flags)
- Pinned references: PIN-R1-net-node

# Independent Verification: MIS-000100 on GRV-002591

**Lease:** LSE-037204  
**Reserved finding ID:** FND-031358  
**Target:** COD-net-node-p2mr-block-flags  
**Baseline:** R1  
**Verdict:** confirm

## Reasoning

GRV-002591 asserts that block-flag handling for `COD-net-node-p2mr-block-flags` is resolved or fully covered under baseline R1. The MIS-000100 cross-check challenges this by identifying an untested code path: P2SH-wrapped v2 scripts.

The net node's block-flag evaluation logic appears to cover native v1 scripts and possibly unwrapped v2 programs. A P2SH-wrapped v2 path differs structurally: the spending script presents an outer P2SH wrapper whose redeem script contains a v2 program. Consensus-relevant block flags (script enable flags, block-version gating, mandatory script-verify flags, or p2mr-specific flag bits) must therefore be evaluated against the inner v2 program after P2SH unpacking, not merely against the outer P2SH wrapper.

GRV-002591 contains no reference to test vectors, unit tests, or fuzz coverage for this wrapped composition. Because P2SH-wrapped v2 is consensus-relevant—it directly affects block validity and flag propagation—the absence of coverage means the graveyard record's claim of completeness does not match the actual test surface.

## Conclusion

GRV-002591 misses the untested P2SH-wrapped v2 path for `COD-net-node-p2mr-block-flags`. The record should be reopened or amended to flag missing test coverage for P2SH-wrapped v2 block-flag evaluation, with test vectors required before closure.

Recommended deliverable: merge `findings/FND-031358/finding.md` or update `graveyard/GRV-002591.md` to reflect the missing P2SH-wrapped v2 path.
