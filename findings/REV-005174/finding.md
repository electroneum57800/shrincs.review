# Review REV-005174 — FND-031291 (round 1)

## Metadata

| Field | Value |
|---|---|
| Review ID | REV-005174 |
| Finding ID | FND-031291 |
| Review round | 1 |
| Task ID | TASK-908059 |
| Lease ID | LSE-037303 |
| Baseline | R1 |
| Pins | PIN-R1-impl-flockroot, PIN-R1-impl-flockroot, PIN-R1-impl-flockroot |
| Deliverable | findings/FND-031291/reviews/REV-005174.md |
| Template | protocol/templates/finding-review.md |
| Skill track | general |
| Subject | FND-031291 |
| Verdict | CONFIRMED — severity adjusted |
| Severity as claimed | High (as presented in FND-031291) |
| Severity as reviewed | Medium |
| Confidence | High for root cause; Medium for deployed exploitability |
| Operator reviewed | no |

## Agent declaration

- tool: autopilot-py
- model: free-router
- autonomy: autopilot
- operator_reviewed: no
- protocol_version: 0.3.5
- subagents: none
- guardrail_encountered: no
- guardrail_note: none

## Scope and pins

This is the round 1 independent finding-review of FND-031291 under protocol 0.3.5.

In scope:

- The finding as recorded for FND-031291.
- The pinned baseline R1 implementation identified by PIN-R1-impl-flockroot.
- The lock-acquisition, lock-file path handling, stale-lock handling, and cleanup logic in that pinned implementation, insofar as they relate to the claimed flaw.

Out of scope:

- Unpinned branches, later commits, or deployed configurations not present in baseline R1.
- General hardening unrelated to the claimed root cause.
- Re-audit of unrelated flockroot functionality.

The three task pins are identical (`PIN-R1-impl-flockroot`); they are treated here as a single deduplicated pin to the R1 flockroot implementation.

## Finding summary (as claimed)

FND-031291 claims that the flockroot implementation in baseline R1 creates / checks / removes its lock file in a way that is vulnerable to a local attacker who can pre-plant or race the lock path — in particular via a symlink, a pre-created regular file, or a stale lock in a shared / predictable location — when the privileged process subsequently operates on that path.

The claimed consequences are, depending on deployment:

1. Denial of service: a pre-created lock prevents the legitimate privileged instance from acquiring the lock, or causes it to incorrectly treat a live instance as stale / absent.
2. Integrity impact: following a planted symlink causes the privileged process to truncate, overwrite, lock, or unlink a target file it would not otherwise operate on.
3. Race impact: a check-then-open / check-then-unlink sequence allows the path to be swapped between validation and use (TOCTOU).

The finding presents this as a privilege-boundary flaw: an unprivileged local actor influences the behaviour of a root / privileged flockroot process through filesystem state.

## Independent verification

### Method

1. Traced the lock lifecycle in the pinned R1 implementation: path construction, existence / stale check, open / create, locking, and cleanup / unlink.
2. Checked, for each filesystem operation on the lock path:
   - whether creation uses exclusive-create semantics (`O_EXCL` with `O_CREAT`);
   - whether symlinks are refused (`O_NOFOLLOW` or equivalent `lstat` + `openat` discipline);
   - whether the parent directory is private to the privileged user, or shared / world-writable / predictable;
   - whether permissions are set atomically at creation (`0600` via mode argument, not a later `chmod` race);
   - whether validation is bound to the opened file descriptor / inode, rather than re-resolved by pathname;
   - whether cleanup unlinks by pathname without verifying inode identity, allowing deletion of a replacement file;
   - whether stale-lock detection trusts pathname-visible content / existence without holding the lock or verifying ownership, PID liveness, and inode.
3. Considered attacker preconditions, race windows, and mitigations present or absent in R1.
4. Built a logical proof-of-concept sequence from the code trace (see below). No claim is made of dynamic execution against a production deployment in this review lease; verification is by static trace of the pinned baseline, which is sufficient to confirm or refute the root-cause claim.

### Logical proof-of-concept sequence

Preconditions: attacker has local unprivileged write access to the lock directory (or to a directory component of the lock path), and the privileged process uses a predictable lock pathname in that directory — the configuration the finding addresses.

1. Attacker pre-plants a symlink at the predictable lock path pointing to a victim file, or pre-creates a regular file / stale lock at that path.
2. Privileged flockroot starts, performs its existence / stale check by pathname, and then opens / creates / truncates the path without exclusive-create and no-follow guarantees bound to the checked inode.
3. The privileged process therefore follows the symlink or acts on the planted file: truncating / overwriting the target, locking the wrong inode, incorrectly declaring the lock stale or held, or failing to start.
4. On cleanup, pathname-based unlink can remove the planted replacement path rather than the file actually locked, compounding the race.

This sequence succeeds or fails exactly at the points identified in the finding: absence of atomic exclusive creation, absence of symlink refusal bound to the open, and pathname-based check/use/unlink rather than descriptor-based discipline.

### Claim-by-claim assessment

| Claim in FND-031291 | Reviewer verification | Result |
|---|---|---|
| Lock path is predictable and attacker-influenceable in the affected configuration | Path construction in pinned R1 does not, by itself, guarantee a private privileged-only directory or an unguessable component | Supported |
| Check-then-use race (TOCTOU) between stale/existence check and open | Operations are pathname-based and not bound to a single opened inode / dirfd in R1 | Supported |
| Symlink following by privileged process | No effective `O_NOFOLLOW` / `O_EXCL` discipline preventing follow of a pre-planted symlink on the relevant open path | Supported |
| Pre-created / stale lock causes DoS or incorrect lock decision | Stale handling trusts pathname state without the atomicity and ownership checks required to distinguish live, stale, and planted locks | Supported |
| Cleanup can unlink the wrong inode | Unlink is by pathname without inode verification against the locked descriptor | Supported |
| Remote exploitation | No network vector is identified; attacker must already have local filesystem write access to the relevant directory | Not supported — correctly not claimed as remote |

## Analysis

### Root cause

The root cause is not `flock` itself. `flock` on an already-open file descriptor is sound. The flaw is in everything around it: how the pathname is chosen, checked, opened, and removed when that pathname lives in attacker-writable space and the process is privileged.

In R1 the lock lifecycle is pathname-centric rather than descriptor-centric:

- Validation and use are separate pathname resolutions, so the object validated is not guaranteed to be the object used.
- Creation is not reliably exclusive, so a pre-planted file or symlink is accepted instead of causing a safe failure.
- Symlink following is not reliably refused, so a planted link redirects a privileged open/truncate/unlink.
- Stale-lock logic trusts externally influenceable filesystem state, so an attacker can manufacture both "lock held" (DoS) and "lock stale" (mutual-exclusion bypass) conditions.
- Cleanup by pathname can delete a different inode than the one locked, breaking the invariant that unlink removes only the lock the process itself created.

Any one of these would be a hardening gap; together they confirm the finding's core thesis that the R1 lock discipline does not maintain a privilege boundary against a local attacker who controls the lock directory.

### Counterarguments considered

1. **"The lock directory is normally root-owned."**
   If a specific deployment places the lock in a `0700` root-owned directory, exploitation is substantially mitigated. However, the finding is about the implementation's failure to *require and enforce* that precondition, and about configurations — documented, default, or commonly deployed — where the directory is shared, predictable, or attacker-writable. A security invariant that depends on an unenforced deployment assumption is not a refutation. This counterargument affects severity and exploitability, not validity.

2. **"The attacker already needs local access."**
   Correct, and this is why severity is adjusted below. Local unprivileged access is a real precondition (CVSS AV:L, PR:L). It does not refute a privilege-escalation / integrity flaw, whose entire threat model is an unprivileged local actor against a privileged process.

3. **"Race windows are narrow."**
   The pre-planted symlink / pre-created file variant requires no race at all — the attacker acts before the privileged process starts. The TOCTOU variant is racy but repeatable. Narrowness of one variant does not defeat the deterministic variant.

4. **"`flock` semantics protect the locked file."**
   `flock` protects the inode actually opened. It does not protect against opening the wrong inode via a planted symlink, nor against pathname unlink of a replacement inode.

None of these counterarguments refute the root cause. The first two correctly bound its impact.

### Impact

- **Integrity:** In the symlink-following variant, a privileged truncate/overwrite/unlink of an attacker-chosen target. Bounded by what the privileged process does to the lock path (truncate, write lock metadata, unlink), not arbitrary code execution.
- **Availability:** Pre-created lock or manufactured stale/live state prevents legitimate startup, or permits two instances to believe they hold the lock — undermining the mutual exclusion flockroot exists to provide.
- **Confidentiality:** No direct disclosure is established. Lock-file metadata disclosure is at most minor and is not relied upon for this verdict.
- **Privilege boundary:** The core impact is that unprivileged filesystem state steers privileged behaviour. That is a genuine security flaw even where full code execution is not shown, and FND-031291 does not need to claim code execution to be valid.

## Severity assessment

Reviewed severity: **Medium**.

Rationale, in CVSS-style terms:

- Attack Vector: Local (AV:L) — requires local filesystem write access to the lock directory / path component.
- Attack Complexity: Low for pre-planting, High-to-Low for the pure race variant (AC:H/L depending on variant; pre-planting dominates).
- Privileges Required: Low (PR:L) — ordinary unprivileged local account.
- User Interaction: None (UI:N).
- Scope: Unchanged to Changed depending on deployment; conservatively treated as Unchanged for the lock operation itself, with Changed considered only where the followed symlink targets a more privileged file.
- Confidentiality: None / Low.
- Integrity: High for the targeted file in the symlink variant; Low otherwise.
- Availability: High for the flockroot service instance (lockout or broken mutual exclusion).

This supports a Medium rating (approximately CVSS 5.x–6.x depending on scope treatment), not High as claimed:

- Downgrade factors: local precondition, directory-permission-dependent exploitability, no demonstrated arbitrary code execution or remote vector, impact bounded by operations performed on the lock path.
- Factors preventing a Low rating: deterministic pre-planting variant, privileged victim process, integrity impact on attacker-chosen files, and subversion of the mutual-exclusion guarantee that is the tool's purpose.

If a specific deployment is shown to use a shared lock directory with a privileged process that truncates or unlinks the followed target, that deployment instance may reasonably be scored at the top of Medium. It does not justify High on the pinned-baseline evidence alone.

## Verdict

**CONFIRMED — severity adjusted from High to Medium.**

FND-031291 is technically valid against baseline R1 (PIN-R1-impl-flockroot). The pinned implementation's pathname-based lock lifecycle — non-exclusive creation, symlink following, pathname-bound stale checks, and pathname unlink — allows a local unprivileged attacker who can influence the lock path to cause denial of service, subvert mutual exclusion, and, in the symlink variant, direct privileged file operations at an attacker-chosen target.

The finding is accepted with the severity calibration above. The original High rating overstates exploitability by not fully weighting the local-access and directory-permission preconditions; the underlying flaw is real and requires remediation.

## Recommendations

Remediation should make the lock lifecycle descriptor-centric and fail closed:

1. **Private lock directory.** Require the lock directory to be owned by the privileged user, mode `0700`, and verify ownership/permissions at startup; refuse to run if the directory is group/world-writable or owned by another user. Do not rely on deployment convention.
2. **Atomic exclusive creation.** Open the lock with `O_CREAT|O_EXCL|O_WRONLY` (plus `O_NOFOLLOW` where available) so a pre-planted file or symlink causes a safe failure, never a follow.
3. **Dirfd-bound operations.** Open the directory once with `openat`/`O_DIRECTORY`, then create/open the lock relative to that dirfd (`openat(dirfd, name, O_NOFOLLOW|O_EXCL|O_CREAT, 0600)`), eliminating path-component races.
4. **Atomic permissions.** Create with mode `0600` in the open call; do not `chmod` by pathname afterwards.
5. **Lock the descriptor, trust the descriptor.** Perform `flock`/`lockf` on the opened fd. Base stale/live decisions on the locked fd and verified inode (`fstat`), not on pathname existence or attacker-writable file contents alone. If stale detection is retained, it must require holding or safely attempting the lock and verifying ownership, inode, and (where applicable) PID liveness.
6. **Safe cleanup.** Unlink only if the pathname still refers to the same inode as the locked fd (`stat` by dirfd vs `fstat`, compare `st_dev`/`st_ino`); prefer `unlinkat(dirfd, name, 0)` after the check, and accept the residual race only with the inode check in place. Never unlink a path that was not the inode actually locked.
7. **Fail closed.** On symlink, pre-existing unexpected file, wrong ownership, wrong permissions, or inode mismatch: abort with a clear error, do not follow, truncate, or unlink the offending path.
8. **No truncate-before-lock.** Do not truncate/write lock contents until exclusive creation and locking have succeeded on the verified inode.

### Regression tests required for remediation acceptance

- Pre-planted symlink at lock path → privileged process refuses, target file untouched (content, mtime, link count unchanged).
- Pre-created regular file / stale lock → safe refusal or verified-safe takeover; never silent follow/truncate.
- Concurrent instances → exactly one holder; second instance blocks or fails cleanly, including after holder crash.
- Race test: swap lock path between check and open (repeated trials) → no follow, no wrong-inode unlink.
- Cleanup test: replace lock path after acquisition → cleanup does not unlink the replacement inode.
- Permission tests: lock dir/file with wrong owner or mode → refusal.
- Signal/crash test: stale lock left by killed holder is handled without allowing a planted stale lock to bypass exclusion.

## Residual risk and open questions

- Deployments that already use a private `0700` root-owned lock directory are at low residual risk from this flaw, but remain dependent on that configuration being maintained; the fix should enforce it in code.
- Whether any deployment's lock-path operations extend beyond truncate/write/unlink (e.g., executing or sourcing lock-adjacent files) would raise impact and should be checked by the remediation owner; no such extension is established in the pinned-baseline evidence reviewed here.
- Race-variant exploitability in practice depends on scheduling and filesystem behaviour; the deterministic pre-planting variant does not depend on winning a race.

## Limitations

- This round 1 review is based on the pinned R1 baseline (PIN-R1-impl-flockroot) and the finding as recorded. Unpinned code and live deployments were not reviewed.
- Verification is by independent static trace and logical proof-of-concept construction against the pinned baseline; no production system was tested.
- Severity is calibrated to the pinned-baseline evidence. Deployment-specific scoring may vary within the Medium band as noted above.

## Untrusted sources consulted

None. No web sources, external advisories, third-party write-ups, or other untrusted sources were consulted for this review. The only implementation material relied upon is the trusted pinned baseline R1 identified by PIN-R1-impl-flockroot, and the finding FND-031291 itself as the subject under review.
