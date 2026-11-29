# Feature Specification: Mobile plus cloud mode

**Feature Branch**: `006-mobile-cloud-mode`

**Created**: 2026-11-29

**Status**: Draft

**Tracking Issue**: none yet. Owner, 2026-11-29: Sigil "was originally intended to have a floppy as
a mcp, we will need to expand it to do cloud mcp and mobile + cloud".

**Constitution**: Needs the amendment proposed in spec 005 (§ Constitutional impact), which the owner
decided on 2026-11-29 to make. Variant B below also needs an amendment to Principle IV. See Q-2.

**Depends on**: [`005-cloud-mcp-mode`](../005-cloud-mcp-mode/), for the Warden (the cold-side
service), its sealed presignature batch, its policy engine and its revocation records.

---

## Why

Spec 005 lets an agent sign without a floppy, but its consent factor is policy plus an armed
session: nobody looks at the individual transaction. This mode puts a person back in the loop,
using the device they already carry. The agent proposes, the Warden checks policy, and a phone shows
the decoded transaction and collects an explicit, biometric-gated approval before the Warden releases
its partial.

This is also the one place where a new mode can do better than the floppy. A floppy signs a 32-byte
hash nobody sees decoded (`sigil_sign_evm` takes `message_hash`; threat model W1.1 and W1.6). A phone
can show the person what they are approving and bind the approval to exactly that.

Issue #58 moved the mobile signing UX to FairWins. This spec defines the protocol and the guarantees
the Warden enforces; which app presents the approval is Q-3.

## The two variants

Two ways to give the phone a role. They differ in whether the phone holds signing key material.

### Variant A: phone as approver (proposed for the first release)

The phone holds **no share**. It holds a hardware-bound P-256 approval key (iOS Secure Enclave,
Android StrongBox or TEE Keymaster, or a device-bound passkey). The Warden holds the cold
presignature shares exactly as in spec 005, and adds one rule: above the autonomy tier, it releases a
partial only against a valid phone approval for that exact transaction.

- The 2-of-2 is unchanged: agent shard plus Warden cold share.
- The phone is a third check the Warden enforces inside its attested boundary, not a third share.
- Principle IV is untouched: no key material ever reaches the phone.
- Phones' secure hardware only does P-256, so a hardware-resident approval key is possible while a
  hardware-resident secp256k1 share is not. Variant A uses the hardware for what it can do.

The weakness: the phone's approval is only as strong as the Warden that checks it. A broken TEE plus
a compromised agent host signs without the phone.

### Variant B: phone as shareholder (later, if wanted)

The phone holds signing shares. The mother, already the dealer for every share and presignature
(`CRYPTO_SPEC.md` §3.1, §4.2), deals **pairwise 2-of-2 sharings** of each child key, giving 2-of-3
behaviour without a new MPC protocol:

| Pair | Who signs | Purpose | Budget (example) |
| --- | --- | --- | --- |
| agent + phone | Agent proposes, person approves and contributes a share | Human-approved spending | Large |
| agent + Warden | Agent proposes, policy approves | Autonomous spending under caps | Small |
| phone + Warden | Person, without the agent | Recovery sweep to a pre-committed address only | Tiny |

Each pair has its own presignature table and its own budget, fixed at the mother ceremony. The budget
per pair *is* the mechanism: it prices how much each combination of parties can do without the third.
FROST chains can use native t-of-n instead of pairwise tables.

The costs: the phone holds secp256k1 shares in software, wrapped by a hardware key and unwrapped into
app memory to sign; presignature tables must reach the phone (by animated QR from the mother, Q-6);
and an app-data restore from a cloud backup would replay spent presignatures unless excluded and
guarded (FR-019). Principle IV needs amending to allow it.

The rest of this spec is written for Variant A. Requirements specific to Variant B are marked.

## Approval tiers

Human attention is the scarce resource. Asking for approval on everything trains people to tap
yes. Tiers put the ask where the risk is:

| Tier | When | Consent |
| :-: | --- | --- |
| 0 | Under the per-transaction and rolling autonomy caps, destination on the allowlist | Warden policy within an armed lease (spec 005). No phone prompt. |
| 1 | Over the autonomy caps, or destination not on the allowlist | One enrolled phone approves this transaction |
| 2 | Over the high-value threshold, or a first-ever destination over a set value | Two enrolled approvers, or one approver plus a time delay the person can cancel |

Rolling caps are evaluated over a window, so an agent cannot split a large transfer into many tier 0
transfers. Thresholds are the owner's to set (Q-4).

## Flow

```
 AGENT DOMAIN               RELAY (out of TCB)          PHONE                       WARDEN (TCB)
 sigil-daemon ── request ──────────────────────────────────────────────────────►  policy: tier?
                                                                                   tier 0 → release
                                                                                   tier ≥1 ↓
                            ◄── approval request, sealed to the phone ──────────── hold, start timer
 (no content in the push)   ── wake (opaque id) ──►  fetch, verify agent sig
                                                     decode tx independently
                                                     show: chain, to, value,
                                                     token moves, max fee,
                                                     agent's description
                                                     (labelled as the agent's)
                                                     biometric ── approve ──────►  verify assertion,
                                                                                   recompute display,
                                                                                   burn, release
 sigil-daemon ◄──────────────────────────────────────────────── partial ─────────  
 combine, verify, return over MCP
```

1. The agent requests a signature with the **unsigned transaction** (spec 005's hash-refusal rule).
2. The Warden runs policy and assigns a tier. Tier 0 continues as in spec 005.
3. For tier 1 or 2 the Warden creates an approval request: request id, transaction, the tier, the
   policy result, an expiry (proposed 5 minutes), and the agent's own description. It seals the
   request to each enrolled phone's encryption key and posts it to the relay.
4. The relay sends a content-free wake through a push provider. The phone fetches the sealed request,
   verifies the Warden's signature on it, and decodes the transaction with the same deterministic
   decoder the Warden uses.
5. The phone shows the decoded transaction. The agent's description is shown as the agent's claim,
   visually separate from what the decoder found. The person approves with biometric or device PIN.
6. The phone signs `H(request_id ‖ tx_digest ‖ display_digest ‖ tier ‖ expiry)` with its hardware
   approval key. `display_digest` is a hash of the exact decoded fields shown.
7. The Warden verifies the assertion against an enrolled, unrevoked key, recomputes `display_digest`
   from the transaction with its own copy of the decoder, refuses on any mismatch, then burns and
   releases as in spec 005.
8. No answer by expiry, or an explicit decline, is a refusal. A declined request is logged with the
   approver's identity.

What the phone showed is therefore bound to what was signed: a different transaction, or a decoder
that rendered it differently, produces a different `display_digest` and the Warden refuses.

## Enrolment, revocation and recovery

- **Root of authority stays the mother.** A phone's approval key is enrolled by a record the mother
  countersigns after checking the key's platform attestation (Apple App Attest, Android Key
  Attestation). The Warden trusts approver keys only through mother-signed records. How the record
  crosses the air gap is Q-5.
- **At least two approvers** are recommended per child, so one lost phone does not lock tier 1 and 2.
  With one approver, losing the phone drops the child to tier 0 only until a new phone is enrolled.
- **Lost or stolen phone**: the operator disarms the Warden (spec 005) from the operator CLI, then
  the mother signs a revocation for that approval key. A thief holding an unlocked phone can approve
  only requests the agent sends, within the budget, until revocation.
- **Funds are never stranded by a phone.** The mother still holds the cold master shard and can issue
  a floppy child for the same path to sweep, as for any lost factor.
- **Variant B**: losing the phone loses the agent + phone pair's presignatures, not funds. The phone +
  Warden recovery pair can sweep only to the recovery address committed at the ceremony.

## Deployment and cloud optionality

- **Warden**: as spec 005. Any attestor, any sealer, on-prem first-class.
- **Relay**: a store-and-forward mailbox for sealed blobs. It sees request ids, sizes and timing, never
  content. Self-hostable on any host; a hosted relay is a convenience, never a trust anchor.
- **Push**: APNs is the only practical wake on iOS. Android can use FCM or UnifiedPush with a
  self-hosted distributor. Pull-only polling is a fallback that needs no push provider at all. Push
  payloads carry only an opaque id.
- **App**: out of scope here (Q-3). The protocol, the decoder and the approval-key rules are what
  this spec fixes.

## Guarantees compared with the floppy

| Property | Floppy | Mobile plus cloud (Variant A) | Change |
| --- | --- | --- | --- |
| P1 separate custody | Medium the agent cannot hold | Warden in another domain, plus a hardware key on a person's phone | **Changes shape**: one more independent check, but the share itself is in a TEE, not on a medium |
| P2 bounded budget | N presigs on disk | N sealed presigs in the Warden; per-pair budgets in Variant B | **Holds** |
| P3 presence | Disk inserted, session-level | Per-transaction approval on a possessed, unlocked device | **Stronger per transaction, weaker physically**: the person can approve from anywhere, and the phone is a networked device |
| P4 single-use nonces | Burned on medium plus agent mark | Burned in the Warden log plus agent mark | **Holds**. Variant B adds phone-side burn and backup-restore risk (FR-019). |
| P5 audit | Disk log reconciled by mother | Warden log plus signed approvals, reconciled by mother | **Strengthens**: each signature above tier 0 carries who approved what they saw |
| What the person sees | A hash, or nothing | The decoded transaction, bound to the signature | **Strengthens** |
| Attack surface | None networked | Relay, push provider, phone OS and app | **Weakens** |

New risks this mode introduces and does not fully remove:

- **Phone malware** that overlays the approval screen. Mitigated by hardware-backed confirmation where
  the platform has it (Android Protected Confirmation) and by tier 2's second approver; not
  eliminated.
- **Approval fatigue.** Mitigated by tiers and rate limits on prompts; not eliminated.
- **Synced passkeys.** A passkey synced across a person's devices is not "this phone". FR-014 requires
  device-bound keys; whether a synced passkey is acceptable for tier 1 is Q-7.
- **Relay and push metadata.** Timing and frequency of approvals are visible to the relay operator and
  the push provider.

## Requirements

### Consent

- **FR-001**: The Warden MUST release a partial for a tier 1 or tier 2 request only on a valid approval
  from an enrolled, unrevoked approver key, made before the request's expiry.
- **FR-002**: Tier 2 MUST require two distinct approvers, or one approver plus a cancellable delay, as
  configured per child.
- **FR-003**: Tier assignment MUST evaluate rolling caps over a window, so that splitting a transfer
  cannot move it to a lower tier.
- **FR-004**: An expired, declined or unanswered request MUST be refused and MUST NOT consume a
  presignature.
- **FR-005**: An approval MUST be bound to one request id and MUST NOT be accepted for any other.

### What you see is what you sign

- **FR-006**: The phone MUST decode the transaction itself and MUST NOT display decoded fields supplied
  by the agent or the relay.
- **FR-007**: The approval MUST cover a digest of the decoded fields displayed, and the Warden MUST
  recompute that digest from the transaction and refuse on mismatch.
- **FR-008**: The decoder MUST be one deterministic, versioned crate shared by the phone and the Warden.
  A version mismatch MUST be refused, not rendered.
- **FR-009**: The agent's description MUST be displayed as the agent's claim, distinct from decoded
  fields.
- **FR-010**: A transaction the decoder cannot fully decode MUST be shown as undecoded, and MUST be
  tier 2 at minimum.

### Transport

- **FR-011**: Approval requests MUST be sealed to the phone and signed by the Warden. The relay MUST NOT
  be able to read or alter one undetected.
- **FR-012**: Push payloads MUST carry no transaction content, amount, address or child identifier.
- **FR-013**: The protocol MUST work with no push provider, by polling.

### Approver keys

- **FR-014**: An approver key MUST be generated in, and non-exportable from, the phone's secure
  hardware, and enrolment MUST verify a platform attestation saying so.
- **FR-015**: The Warden MUST accept an approver key only through a record countersigned by the mother,
  and MUST stop accepting it on a mother-signed revocation.
- **FR-016**: Using the approver key MUST require user verification (biometric or device credential) on
  every approval, not once per session.

### Floppy and cloud modes unaffected

- **FR-017**: A default-feature build MUST contain no approval, relay or decoder-for-approval code
  path.
- **FR-018**: Tier 0 behaviour MUST be exactly spec 005's. This mode only adds refusals.

### Variant B only

- **FR-019**: Phone-held presignature state MUST be excluded from platform backup and MUST carry a
  rollback guard (hardware monotonic counter, or a Warden-held high-water mark for the pair).
- **FR-020**: The phone + Warden pair MUST be able to sign only a transfer to the recovery address
  committed at the ceremony.
- **FR-021**: Each pair's presignature table MUST be generated independently, so a nonce is never shared
  across pairs.

## Constitutional impact

- **Variant A** needs spec 005's amendment (Principle II generalised to a consent factor, a narrow
  Principle III carve-out) and one more listener: the relay, which is out of TCB and holds only sealed
  blobs. Principle IV is unchanged, because no key material reaches the phone. Principle I's line on
  "mobile transports" stays true if the app shell is out of TCB and the approver key, decoder and
  verifier rules are in it (Q-2).
- **Variant B** additionally needs Principle IV amended, because a mobile app would hold and receive
  key material.

## Open questions for the owner

- **Q-1**: Same as spec 005 Q-1: amend the constitution, or build these modes outside Sigil's
  repository? **Decided (owner, 2026-11-29): amend**, as recorded in spec 005. Sigil ranks below
  fukuii and FairWins.
- **Q-2**: Variant A first, Variant B later, or Variant B from the start? Proposal: A first. It keeps
  Principle IV and puts the phone's secure hardware to work on what it supports. [NEEDS CLARIFICATION]
- **Q-3**: Which app shows the approval: a Sigil approver app, FairWins (issue #58's decision), or both
  against one protocol? [NEEDS CLARIFICATION]
- **Q-4**: Tier thresholds and windows: autonomy cap per transaction and per day, the high-value line,
  and the tier 2 delay. [NEEDS CLARIFICATION]
- **Q-5**: How does an enrolment record reach the air-gapped mother and the countersigned record come
  back: QR both ways, removable media, or the floppy itself? [NEEDS CLARIFICATION]
- **Q-6**: Variant B only: how do pairwise presignature tables reach the phone? Animated QR from the
  mother is the candidate that keeps the network out of it; a 1000-entry table is about 100 KB.
  [NEEDS CLARIFICATION]
- **Q-7**: May a synced passkey approve tier 1, or only a device-bound key? Synced passkeys would let a
  web app (for example FairWins on its passkey domain) be the approver with no native app.
  [NEEDS CLARIFICATION]
- **Q-8**: Should approvals also be offered to a hardware wallet or a second floppy as an approver
  type, so a person can choose physical consent per transaction? [NEEDS CLARIFICATION]

## Success Criteria

- **SC-001**: A tier 1 transaction signs only after an enrolled phone approves it, and is refused on
  decline, on expiry and with no phone, in 100% of cases, verified by test.
- **SC-002**: Changing one decoded field of the transaction after approval makes the Warden refuse,
  verified by test.
- **SC-003**: Twenty transfers each under the per-transaction cap but together over the rolling cap
  are tiered up, verified by test.
- **SC-004**: A revoked approver key is refused on the next request, verified by test.

## Assumptions

- The Warden, its attestation, sealing, lease and policy are spec 005's and are not re-specified here.
- EVM decoding covers native transfers, ERC-20 and ERC-721 transfers and approvals, and EIP-712 typed
  data first. Anything else is undecoded and tier 2 (FR-010).
- The person approving is the account holder or someone they authorised; identity verification of the
  person is the deploying application's job, not Sigil's.

## Coverage

| Requirement | Test |
| --- | --- |
| FR-001, FR-002, FR-003, FR-004, FR-005 | Not implemented |
| FR-006, FR-007, FR-008, FR-009, FR-010 | Not implemented |
| FR-011, FR-012, FR-013 | Not implemented |
| FR-014, FR-015, FR-016 | Not implemented |
| FR-017, FR-018 | Not implemented |
| FR-019, FR-020, FR-021 | Not implemented (Variant B) |

Nothing above is implemented. This spec is a Draft waiting on the constitution 2.0.0 amendment and
Q-2, and each row moves to a named test as its requirement is built.
