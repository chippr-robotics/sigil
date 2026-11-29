# Feature Specification: Cloud MCP mode

**Feature Branch**: `005-cloud-mcp-mode`

**Created**: 2026-11-29

**Status**: Draft

**Tracking Issue**: none yet. Owner, 2026-11-29: Sigil "was originally intended to have a floppy as
a mcp, we will need to expand it to do cloud mcp and mobile + cloud".

**Constitution**: Conflicts with Principles I, II, III and IV and `SECURITY.md` standing invariants
1 and 3 as written. The owner decided on 2026-11-29 to amend the constitution (Q-1). Nothing in this
spec ships until that amendment is written and ratified as version 2.0.0.

**Companion**: [`006-mobile-cloud-mode`](../006-mobile-cloud-mode/), which reuses the cold-side
service defined here.

---

## Why

Today an agent can only use Sigil if it runs on a machine with a floppy drive attached, through
`sigil-mcp` over stdio. An agent that runs in the cloud (a hosted agent, a serverless worker, a
remote MCP client) has no floppy drive and no way to reach one. Sigil cannot serve it.

This spec defines a mode where the cold half of the 2-of-2 lives in a cloud or on-prem service
instead of on a floppy, and the MCP server is reachable over the network. The floppy mode stays the
default and the reference: this mode is an opt-in alternative with weaker, explicitly listed
guarantees, not a replacement.

## What the floppy actually guarantees

The floppy bundles five properties. A new mode has to say, for each one, whether it keeps it,
replaces it or loses it. Writing them out is the core of this spec.

| # | Property | How the floppy provides it |
| :-: | --- | --- |
| P1 | **Separate custody** | The cold half is on a medium the agent host does not hold. Compromising the agent host gets one share (I1.1). |
| P2 | **Bounded budget** | The disk holds N presignatures. Signing capacity is finite, and only a mother ceremony refills it (I1.4, §7.2 of `CRYPTO_SPEC.md`). |
| P3 | **Presence** | A signature needs the disk physically inserted now. Removing it stops signing instantly (FR-001 to FR-003 of spec 002). |
| P4 | **Single-use nonces** | Each presignature is burned on the medium before the signature returns, with an agent-side high-water mark against rollback (FR-008 to FR-015 of spec 002). |
| P5 | **Audit** | The usage log on the disk is reconciled by the mother, which detects clones and gaps (I1.7, I1.8). |

What the floppy does **not** provide is per-transaction consent. W1.1 of the threat model says it
plainly: while a valid disk is inserted, a compromised agent can sign anything, and the tools sign
a 32-byte hash the operator never sees decoded (`sigil_sign_evm` takes `message_hash`). Presence is
session-level consent. That matters below, because a cloud mode can add something the floppy lacks
while losing something it has.

## Design

### Parties

```
 AGENT DOMAIN                                   COLD DOMAIN (different administrative domain)
 ┌────────────────────────────────────┐        ┌───────────────────────────────────────────┐
 │ MCP client (hosted agent)          │        │ WARDEN (attested confidential workload    │
 │        │ Streamable HTTP + OAuth   │        │         or on-prem HSM / TEE host)        │
 │        ▼                           │  mTLS  │  ├── sealed presig cold shares [N]        │
 │ sigil-mcp-remote (OUT of TCB)      │◄──────►│  ├── consumption log (append-only)        │
 │        │ local IPC                 │ client │  ├── policy engine (limits, allowlists)   │
 │        ▼                           │  only  │  └── session lease (armed / disarmed)     │
 │ sigil-daemon, agent shard (TCB)    │        └───────────────────────────────────────────┘
 └────────────────────────────────────┘                          ▲
                                                                 │ sealed refill batch, carried
 MOTHER (air-gapped, unchanged) ─────── physical media ──────────┘ by an operator, ciphertext only
```

- **Agent domain.** `sigil-daemon` holds the agent shard as today. A new out-of-TCB crate,
  `sigil-mcp-remote`, exposes the existing MCP tools over Streamable HTTP. It talks to the daemon
  over the existing local IPC and is structurally unable to sign (no shard types, no crypto deps).
- **Cold domain: the Warden.** A new TCB service that takes the floppy's place. It holds presignature
  cold shares, releases one partial per approved request, burns it, and logs it. It runs inside an
  attested confidential workload or on an on-prem HSM or TEE host. It never holds the agent shard.
- **Mother.** Unchanged and still air-gapped. It generates the presignatures as today, and for a
  Warden child it seals the cold shares to the Warden's attested key instead of writing them in the
  clear to a floppy.

### The consent factor in this mode

The floppy's consent factor is "a person inserted the disk". The Warden's is **policy plus an armed
session**:

1. **Session lease (replaces presence, P3).** The Warden starts disarmed. An operator arms it for a
   bounded window (default proposed: 8 hours, see Q-5) by an authenticated action out of band from
   the agent, for example a signed arm command from the operator CLI or the mobile approver in spec
   006. Disarming is instant and always available. A disarmed Warden fails closed exactly like a
   missing disk.
2. **Policy (new; the floppy has none).** While armed, the Warden releases a partial only if the
   request passes its policy: per-transaction value cap, rolling spend cap per window, destination
   allowlist or denylist, chain allowlist, rate limit, and optional external pre-sign hooks. Policy is
   evaluated inside the attested boundary on the **decoded transaction**, not on a hash (FR-012).
3. **Budget (keeps P2).** The Warden holds a finite sealed batch of N presignatures from the mother.
   When they run out it stops, as an exhausted disk does. Refill is a mother ceremony.

### How an agent requests a signature

1. The MCP client calls `sigil_sign_evm` (or a FROST tool) on `sigil-mcp-remote`, authenticated with
   an OAuth 2.1 access token per the MCP authorization spec, bound to one agent identity and one
   child.
2. For Warden children the tool requires the **unsigned transaction**, not a hash. The daemon computes
   the signing hash itself; the Warden recomputes it from the same transaction and refuses on a
   mismatch.
3. The daemon sends the Warden a signing request over an outbound mTLS connection: transaction,
   chain id, child id, presignature index it proposes, agent identity, and a request signature made
   with the agent device's identity key.
4. The Warden checks: armed, attested-key channel, agent identity known and not revoked, index not
   below its consumption mark, policy pass. Then it burns the index in its append-only log, persists
   the burn, and only then returns its partial (`k_cold` and `chi_cold` contribution, as the disk
   would).
5. The daemon combines, verifies against the child public key (FR-012 of spec 002), and returns the
   signature through MCP. The Warden log entry and the daemon's usage-log entry carry the same index
   and transaction digest, so reconciliation can pair them.

The agent host never listens. The daemon is a client of the Warden. The Warden listens, but only on
an mTLS endpoint that accepts the agent device certificates enrolled at pairing.

### Where key material lives and how it gets there

| Material | Location | How it arrives |
| --- | --- | --- |
| Agent shard and agent presig shares | Agent host, encrypted at rest, as today | Physical media from mother, as today (Principle IV unchanged) |
| Presig cold shares | Warden, sealed | Mother encrypts the batch to the Warden's **attested** public key. The ciphertext leaves the mother on physical media and is uploaded from a networked machine. Plaintext exists only on the mother and inside the attested Warden. |
| Warden sealing key | Inside the TEE, or wrapped by a KMS or HSM whose release policy is conditioned on the attestation measurement | Generated inside the boundary; never exported |
| Mother's record of the Warden key | Mother device | The operator verifies the attestation report on the mother (offline verifier) before the first sealed batch is produced |

Separate custody (P1) holds only if the agent domain and the cold domain are **different
administrative domains**: different cloud accounts with no shared root admin at minimum, preferably
different providers or one on-prem. A Warden and an agent under one cloud organization's root
collapses the 2-of-2 to 1-of-1 for anyone holding that root. FR-016 makes this a deployment check,
not a recommendation.

### Cloud optionality

The Warden depends on two narrow traits, so no provider is required and on-prem is a first-class
target:

- **Attestor**: produce and verify an attestation report binding the Warden's public key to a code
  measurement. Implementations planned: AMD SEV-SNP, Intel TDX, AWS Nitro Enclaves, Google
  Confidential Space, Azure confidential VMs. On-prem SEV-SNP or TDX hosts use the same code paths.
- **Sealer**: persist sealed state across restarts. Implementations planned: TEE-native sealing, any
  cloud KMS with attestation-conditioned key policy, HashiCorp Vault Transit, and PKCS#11 for an
  on-prem HSM. The HSM path reuses the `pkcs11` feature already in `sigil-mother`.

No implementation may be a default the others are built around. The reference deployment target for
tests is a plain Linux host with a software attestor flagged as non-production (see FR-020).

### Revocation and recovery

- **Disarm**: instant, by the operator, from either domain. Fail closed.
- **Agent revocation**: the Warden refuses an agent identity on a mother-signed revocation record, or
  on an operator command, effective on the next request.
- **Child nullification**: the existing mother nullification, delivered as a signed record; the
  Warden voids every unspent presignature for that child.
- **Warden compromise suspected**: disarm, nullify the Warden's children on the mother, sweep funds
  with a fresh floppy child. Exposure is bounded by the unspent sealed batch and by policy caps.
- **Warden loss** (host destroyed, sealing key gone): the sealed batch is unrecoverable by design.
  Funds are not lost, because the mother still holds the cold master shard and can issue a floppy
  child for the same derivation path to sweep. Recovery is a mother ceremony, as for a lost disk.

### Guarantees compared with the floppy

| Property | Floppy | Cloud MCP mode | Change |
| --- | --- | --- | --- |
| P1 separate custody | Medium the agent cannot hold | Different administrative domain, attested | **Weakens**: physical separation becomes organizational plus TEE separation. Holds against an agent-host compromise; fails against a TEE break plus an agent-host compromise. |
| P2 bounded budget | N presigs on disk | N sealed presigs in the Warden | **Holds** |
| P3 presence | Disk inserted | Session lease, armed out of band | **Weakens**: a person no longer has to be physically near the agent. Disarm still stops signing instantly. |
| P4 single-use nonces | Burned on medium plus agent mark | Burned in Warden log plus agent mark | **Holds**, provided the Warden's log survives restarts (FR-006). Rollback of sealed state is the new risk; see FR-007. |
| P5 audit | Disk log reconciled by mother | Warden log exported to mother on media | **Holds**, with a new pairing check between the two logs |
| Per-transaction consent | None (blind hash, W1.1) | Policy on the decoded transaction | **Strengthens** |
| Network attack surface | None | Remote MCP endpoint and Warden mTLS endpoint | **Weakens** |

## Requirements

### Consent and fail-closed

- **FR-001**: A Warden that is disarmed, unreachable, unattested or out of presignatures MUST cause
  signing to fail. No path may fall back to another cold source.
- **FR-002**: Arming MUST require an authenticated operator action that the agent identity cannot
  produce. An agent MUST NOT be able to arm, extend or re-arm a lease.
- **FR-003**: A lease MUST expire on its own. Disarm MUST take effect before the next partial is
  released.
- **FR-004**: The Warden MUST evaluate policy inside its attested boundary and MUST refuse a request
  that fails any configured rule.

### Single use and rollback

- **FR-005**: The Warden MUST burn a presignature index and persist the burn before returning its
  partial.
- **FR-006**: The Warden's consumption log MUST survive restart. A Warden that cannot read its log MUST
  refuse to sign.
- **FR-007**: The Warden MUST detect a rollback of its sealed state (monotonic counter from the TEE or
  HSM, or a mother-countersigned high-water mark) and refuse to sign on detection.
- **FR-008**: The daemon's existing high-water mark (FR-014 of spec 002) MUST apply to Warden children
  unchanged.

### Key material

- **FR-009**: Presig cold shares MUST reach the Warden only as a batch sealed on the mother to an
  attestation-verified key. No API may accept plaintext shares.
- **FR-010**: The mother MUST verify the Warden's attestation report offline before sealing a batch to
  it, and MUST record the measurement it accepted.
- **FR-011**: The Warden MUST NOT hold, accept or derive the agent shard for any child.

### Request integrity

- **FR-012**: For a Warden child, signing tools MUST take the unsigned transaction, and both the
  daemon and the Warden MUST compute the signing hash from it. A hash-only request MUST be refused.
- **FR-013**: Every request to the Warden MUST be signed by an enrolled agent device key, and the
  Warden MUST refuse an unknown or revoked one.
- **FR-014**: The Warden log entry and the daemon usage-log entry for one signature MUST carry the same
  presignature index and transaction digest.

### Network edge

- **FR-015**: `sigil-mcp-remote` MUST NOT link a crate that holds shard or presignature types. A
  conformance test MUST assert this from the dependency graph, as Principle I's tests do today.
- **FR-016**: Deployment tooling MUST refuse to pair an agent and a Warden that report the same cloud
  account, project or organization identifier, unless the operator passes an explicit acknowledgement
  that is logged.
- **FR-017**: `sigil-mcp-remote` MUST require OAuth 2.1 bearer tokens on every request, bind to
  loopback unless an acknowledged flag says otherwise (Principle III's rule), and send no permissive
  CORS headers.
- **FR-018**: The Warden MUST accept connections only over mTLS from enrolled agent device
  certificates.

### Floppy mode unaffected

- **FR-019**: A default-feature build MUST contain no Warden client and no remote MCP transport. Cloud
  mode is a non-default feature and a separate binary.
- **FR-020**: A software attestor for tests MUST be unavailable in a default-feature or release build,
  the same rule as the mock-signing gate.

### Revocation

- **FR-021**: The Warden MUST void all unspent presignatures for a child on a mother-signed
  nullification record.
- **FR-022**: The Warden MUST refuse an agent identity on a mother-signed revocation record.

## Constitutional impact

As written, the constitution forbids this mode:

- **Principle II**: "Every signature is backed by a presignature share read fresh from a physically
  present disk." A Warden signature is not.
- **Principle III** and **`SECURITY.md` invariant 3**: nothing listens on a network socket. The Warden
  and `sigil-mcp-remote` both do.
- **Principle IV**: key material does not travel over convenience transports. The sealed batch is
  ciphertext over a network upload; whether that counts is a judgment call.
- **Principle I**: the Warden is a new TCB crate, which is an amendment by definition.

Proposed amendment, for the owner to accept, change or reject (Q-1). It would be version 2.0.0,
because it changes the meaning of a NON-NEGOTIABLE principle:

> **II. No Signature Without a Consent Factor (NON-NEGOTIABLE).** Every signature is backed by a
> single-use presignature share released by a consent factor outside the agent host's control and
> consumed on use. The reference consent factor is a physically present disk. Other consent
> factors are allowed only through a ratified mode spec that states, property by property, which of
> the floppy's guarantees it keeps, replaces or loses, and only as non-default features. No mode
> may fabricate a signature.

and a narrow carve-out to Principle III naming exactly two listeners (the Warden over mTLS and the
remote MCP endpoint behind OAuth), both non-default and both behind an acknowledged bind.

## Open questions for the owner

- **Q-1**: Amend the constitution as above, amend it differently, or keep Sigil floppy-only and build
  cloud mode in a separate repository against Sigil's crates? **Decided (owner, 2026-11-29): amend.**
  The modes are built in Sigil, and the text above is the starting draft for constitution 2.0.0.
  Sigil ranks below fukuii and FairWins, and is farther from production, so the amendment and the
  build are scheduled behind them.
- **Q-2**: Where does `sigil-mcp-remote` live: in Sigil as an out-of-TCB crate, or in FairWins, which
  issue #58 named as the home for remote UX? [NEEDS CLARIFICATION]
- **Q-3**: Is Chippr meant to operate Wardens as a hosted service, or is cloud mode only
  self-hosted by whoever runs the agent? Hosting changes who the second domain is and what the
  customer has to trust. [NEEDS CLARIFICATION]
- **Q-4**: Which attestors and sealers ship first? Proposal: SEV-SNP on a plain host (works on-prem
  and in every major cloud) and PKCS#11, before any provider-specific path. [NEEDS CLARIFICATION]
- **Q-5**: Default lease length, and whether a lease can be "always armed" at all. Proposal: 8 hours
  maximum, no always-armed setting. [NEEDS CLARIFICATION]
- **Q-6**: Policy language: a fixed set of rules (caps, allowlists, rate limits) or a small policy
  language? Proposal: fixed rules first; a language widens the TCB. [NEEDS CLARIFICATION]
- **Q-7**: Should pre-sign hooks (external screening, risk scores) be allowed to *approve*, or only to
  *refuse*? Proposal: refuse only, so a compromised hook cannot widen what the Warden signs.
  [NEEDS CLARIFICATION]
- **Q-8**: Batch size for a sealed refill. A floppy holds 1000; a Warden has no physical limit, but
  the budget is the blast radius. [NEEDS CLARIFICATION]

## Success Criteria

- **SC-001**: An agent with no floppy drive can sign an EVM transaction through a remote MCP endpoint
  while the Warden is armed and the policy passes.
- **SC-002**: The same request fails when the Warden is disarmed, unreachable, exhausted, or the policy
  fails, in 100% of cases, verified by test.
- **SC-003**: A restored image of the Warden's sealed state is refused, verified by test.
- **SC-004**: No default-feature build contains a network listener, verified by the existing
  Principle III conformance test, which stays green.

## Assumptions

- The mother's trust position is unchanged: it already generates both shards and every presignature
  (`CRYPTO_SPEC.md` §3.1, §4.2), so it is already a trusted dealer, and sealing to a Warden adds no
  new trust in it.
- TEE attestation is trusted to the level the vendor's root of trust allows. A TEE break is a listed
  residual risk, bounded by the sealed budget and policy caps.
- Transaction decoding for policy covers EVM legacy, EIP-2930 and EIP-1559 first. FROST chains get
  hash-level policy only until their decoders are specified.

## Coverage

| Requirement | Test |
| --- | --- |
| FR-001, FR-002, FR-003, FR-004 | Not implemented |
| FR-005, FR-006, FR-007, FR-008 | Not implemented |
| FR-009, FR-010, FR-011 | Not implemented |
| FR-012, FR-013, FR-014 | Not implemented |
| FR-015, FR-016, FR-017, FR-018 | Not implemented |
| FR-019, FR-020, FR-021, FR-022 | Not implemented |

Nothing above is implemented. This spec is a Draft waiting on the constitution 2.0.0 amendment and
Q-2 to Q-8, and each row moves to a named test as its requirement is built.
