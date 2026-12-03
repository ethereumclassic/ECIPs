# ECIP-XXXX: Frame Transactions and a Post-Quantum Account Path

```yaml
---
lang: en
ecip: TBD
title: Frame Transactions and a Post-Quantum Account Path
description: Adopts EIP-8141 frame transactions on ETC in step with Hegotá, giving accounts an opt-in post-quantum signature path
author: Cody Burns (TBD: handle and co-authors)
status: Draft
type: Meta
category:
created: 2026-12-03
requires: 1130, Olympia Zero (ECIP number TBD)
discussions-to: TBD
license: CC0-1.0
---
```
### WIP ECIP to be updated by etc core devs 

## Simple Summary

Give Ethereum Classic accounts a way to move off secp256k1 keys by adopting EIP-8141 frame transactions in a fork that follows Ethereum's Hegotá, using the same transaction format as Ethereum so that wallets and account contracts built for Ethereum work on ETC. Ethereum is now narrowing Hegotá to a minimal post-quantum fork, possibly as early as spring 2027, so this ECIP tracks that core and treats everything else as optional.

## Abstract

This Meta ECIP specifies a hard fork, called "the frames fork" here, that activates on ETC the execution-layer core of Ethereum's Hegotá upgrade: EIP-8141 frame transactions, the Amsterdam (Glamsterdam) execution EIPs that 8141 depends on, and the account-level mechanism Ethereum adopts for retiring an account's ECDSA key.

It requires two earlier ETC changes. Olympia Zero activates EIP-1559 and EIP-3198 with the base fee pinned at zero, so frames need no ETC-specific fee rule. Bastion (ECIP-1130) carries the Prague and Osaka execution EIPs ETC needs, including P256VERIFY for passkey accounts.

On ETC, frame transactions use Ethereum's type byte, RLP layout, opcodes and signing hash unchanged. The ETC profile only constrains values: no blobs, a zero base fee, and ETC chain IDs. Consensus-layer and proof-of-stake items (FOCIL, ePBS, SLOTNUM, PeerDAS) are not adopted; FOCIL is being removed from Hegotá anyway.

Ethereum has not fixed Hegotá's scope. As of ACDE 250, a final scope decision is expected at ACDE on or about Dec 17, 2026. This ECIP names the items still open on Ethereum and states how ETC follows each.

## Motivation

ETC's quantum exposure sits entirely in user and contract-admin secp256k1 keys, so the fix is an account-level signature path, not a consensus change. Proof of work has no validator keys to rotate, which makes ETC's problem smaller than Ethereum's, but the account problem is the same one.

**What is exposed today**

- **Accounts with a revealed public key.** Any EOA that has sent a transaction has published its public key. A cryptographically relevant quantum computer could derive the private key and move the funds. Unused addresses expose only a hash and are safer until first spend.
- **Admin and multisig keys.** Contract owners, upgrade keys, treasury and bridge signers, and multisig owners are ECDSA keys with outsized authority. These are the highest-value targets.
- **ECDSA-only authorization paths.** EIP-7702 delegation, permit-style signatures and ecrecover-based contracts all bottom out in secp256k1.

**What is not exposed**

- **Consensus.** Ethash and the proof-of-work header chain use hash functions, not signatures. Grover's algorithm gives at most a quadratic speed-up on hashing, which is not a practical threat at current difficulty.
- **Validator keys.** ETC has none.

**Why frames**

EIP-8141 lets an account's own code decide what a valid signature is. Its `ARBITRARY` signature scheme hands the raw bytes to the account (readable via `SIGDATACOPY`), so an account can verify a hash-based or lattice signature without a new precompile per scheme. Migration becomes opt-in, per account, without a protocol-level choice of algorithm. At ACDE 250 a wallet team asked whether a simpler new transaction type carrying one hash-based scheme (leanSPHINCS) would be faster; the answer given was that frames are scheme-agnostic and a minimal frames bundle costs about the same to build.

**Why in sync with Ethereum**

Wallets, SDKs, hardware signers and account contracts will be built once, against Ethereum's frames. If ETC ships the same transaction type with the same encoding, ETC users get that tooling. If ETC ships a variant, or ships years later, it will have to port its own, and in practice it will not get it.

**Why now**

At ACDE 250 Ethereum's developers discussed accelerating Hegotá into a minimal post-quantum fork, with views on timing ranging from March–April 2027 to May–June 2027. A participant also said an announcement about a possible classical (not quantum) attack on elliptic-curve cryptography was expected within hours; no details were given on the call. If Ethereum moves early, ETC's window to stay in step shrinks from years to months.

## Specification

### Fork sequence

| Order | Fork | Carries |
| --- | --- | --- |
| 1 | Olympia Zero (Core ECIP, number TBD), alone or with Bastion | EIP-1559 and EIP-3198 with `baseFeePerGas` pinned at 0 |
| 2 | Bastion (ECIP-1130) | As drafted: 1153, 5656, 6780, 2537, 7823, 7883, 7939, 7951; proposed additions 7623 and 7825; 7702 if Olympia Zero rides Bastion |
| 3 | The frames fork (this ECIP) | Amsterdam execution set, 8141, Ethereum's ECDSA-retirement mechanism, and whichever companion EIPs Ethereum keeps |

### Requirements on the frames fork

The frames fork MUST activate, at one block number on each ETC network:

1. **Olympia Zero**, if not already active.
2. **EIP-7702**, if not already active.
3. **The Amsterdam execution set:** EIP-2780, EIP-7708, EIP-7778, EIP-7928, EIP-7976, EIP-8037 and EIP-8038, plus EIP-8246 if not taken earlier. These are 8141's dependencies and ship on Ethereum in Glamsterdam, before Hegotá.
4. **EIP-8141** (frame transactions), with the ETC profile below, in the version that Ethereum activates in Hegotá.
5. **The account-level ECDSA-retirement mechanism Ethereum adopts in Hegotá**, in the same form. On Ethereum's current devnet this is "set-code-from"; whether it ships in that form or as a simpler mechanism is undecided (see Ethereum Hegotá status).

The frames fork MAY activate:

6. Any Hegotá companion EIP that builds on frames, if Ethereum activates it in the same fork: EIP-8250 (keyed nonces) and EIP-7906 (assertions).

The frames fork MUST NOT activate:

7. EIP-7805 (FOCIL), EIP-7732 (ePBS), EIP-7843 (SLOTNUM) and EIP-8272 (recent roots, which depends on SLOTNUM), which have no proof-of-work meaning.
8. EIP-4844, EIP-7594 and other blob and data-availability EIPs.
9. Any change that disables ECDSA recovery for all accounts or contracts at once (see Security Considerations).

A SELFDESTRUCT-removal EIP on Ethereum's devnet is not required by 8141. ETC adopts it only if Ethereum ships it in Hegotá, and only after a separate ETC review of contracts that rely on SELFDESTRUCT.

### EIP table

fukuii was checked on its staging branch at `963ca12f`; core-geth on the default branches of both its active repositories. Both on Dec 3, 2026. "ETH only" means implemented for Ethereum with timestamp activation and no ETC activation path.

| EIP | What it does | ETH fork | fukuii | core-geth | ETC fork | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 2718 | Typed transaction envelope | Berlin | Yes | Yes | Active (Magneto) | Frames are type 0x06 |
| 3529 | Reduced refunds | London | Yes | Yes | Active (Mystique) | Required by 8141 |
| 1559 | Fee-market transaction and base fee | London | ETC on Olympia, with vault credit and 1 gwei floor; no pinned mode | Upstream code, no ETC activation; no pinned mode | Olympia Zero, pinned at 0 | Floor and vault deferred |
| 3198 | `BASEFEE` opcode | London | ETC on Olympia | Upstream, no ETC activation | Olympia Zero | Returns 0 |
| 3607 | Reject transactions from senders with code | All forks | Not located by name | Enforced unconditionally | Confirm in all clients | 8141 waives it for frames only |
| 7623 | Calldata floor cost | Prague | ETC on Olympia | No | Bastion (proposed) | Deferred by ECIP-1130 pending a cost model under ECIP-1017 |
| 7825 | Transaction gas cap | Osaka | ETC on Olympia | No | Bastion (proposed) | Deferred by ECIP-1130 |
| 7702 | Set-code delegation | Prague | ETC on Olympia | No | Bastion or frames fork | Ethereum's ECDSA-retirement work builds on its delegation marker |
| 7951 | P256VERIFY precompile | Osaka | ETC on Olympia | No | Bastion | For 8141's P256 (passkey) scheme |
| 8246 | Remove SELFDESTRUCT burn | Glamsterdam | ETH only | No | Bastion or frames fork | Required by 7708 |
| 2780 | Resource-based intrinsic gas | Glamsterdam | ETH only | No | Frames fork |  |
| 7708 | Transfers emit a log | Glamsterdam | ETH only | No | Frames fork | 4788 system address used as emitter only |
| 7778 | Block gas accounting without refunds | Glamsterdam | ETH only | No | Frames fork |  |
| 7928 | Block-level access lists | Glamsterdam | ETH only | No | Frames fork | Heaviest item for proof-of-work block building |
| 7976 | Calldata floor increase | Glamsterdam | ETH only | No | Frames fork | Requires 7623 |
| 8037 | Two-dimensional gas | Glamsterdam | ETH only | No | Frames fork | Base-fee rule inert while pinned |
| 8038 | State-access gas cost update | Glamsterdam | ETH only | No | Frames fork | Requires 8037 |
| 8141 | Frame transactions | Hegotá (core) | No | No | Frames fork | Draft; may be slimmed for an early Hegotá |
| Set-code-from | Copy code from another account; route to retiring ECDSA | Hegotá devnet | No | No | Frames fork, in Ethereum's final form | Undecided on Ethereum |
| 8250 | Keyed nonces | Hegotá devnet (companion) | No | No | Frames fork if Ethereum ships it | If dropped, Ethereum may keep `nonce_keys` as a dormant field |
| 7906 | Assertions (ASSERT frame mode) | Hegotá devnet (companion) | No | No | Frames fork if Ethereum ships it | Likely postponed for a March–April Hegotá |
| 8272 | Recent roots | Hegotá devnet (companion) | n/a | n/a | Not adopted | Depends on SLOTNUM |
| 8151 | Disable ECDSA recovery | Proposed | No | No | Not adopted unless opt-in | Contested on Ethereum |
| 4844 | Blob transactions | Cancun | ETH only | Upstream, no ETC activation | Not adopted |  |
| 7594 | PeerDAS | Fusaka | Consensus layer | Consensus layer | Not adopted |  |
| 7805 | FOCIL | Was Hegotá headliner | n/a | n/a | Not adopted | Being removed from Hegotá |

### Fee rules

No ETC-specific fee rule applies to frame transactions. With Olympia Zero active, `base_fee_per_gas` is 0 in every header and no blobs exist, so EIP-8141's own formulas give:

- `required_max_fee = max_gas × 0 + 0 = 0`; `max_fee` caps only the tip, and the whole fee goes to the coinbase.
- `GASPRICE` inside a frame returns `max_priority_fee // max_gas`; `BASEFEE` and `BLOBBASEFEE` return 0.
- EIP-8037's two gas limits apply. Its base-fee update rule has nothing to update while the fee is pinned, and clients MUST NOT compute a base fee from it.

If a later fork replaces the pinned value with a fee policy (ECIP-1111's floor and vault, ECIP-1120's miner distribution, or another), frames price it with no change of their own.

### ETC profile of EIP-8141

The type byte, RLP layout, opcodes, constants and signing hash MUST be identical to Ethereum's. Every rule below constrains values, not format, so an Ethereum frames library can build a valid ETC transaction by setting fields correctly.

1. **No blobs.** `blob_versioned_hashes` MUST be empty; a frame transaction with a non-empty list is invalid. `blob_base_fee` and the blob term of `required_max_fee` are 0.
2. **Fee.** As above; no deviation.
3. **Chain ID.** 61 on mainnet and 63 on Mordor.
4. **EIP-3607.** Enforced for every non-frame transaction type. Not applied to frame transactions, as 8141 specifies.
5. **Nonce fields.** ETC MUST use whatever nonce layout Ethereum activates. If Ethereum ships EIP-8250, the payload is `[chain_id, nonce_keys, nonce_seq, sender, frames, signatures, fees, blob_versioned_hashes]`. If Ethereum drops 8250 but keeps `nonce_keys` as a dormant field (required to be empty), ETC MUST keep the same dormant field. If Ethereum ships 8141's single `nonce`, so does ETC.
6. **System address.** EIP-7708 logs are emitted from the EIP-4788 `SYSTEM_ADDRESS`. ETC does not adopt 4788; the address is used only as a log emitter.
7. **Expiry verifier.** 8141 deploys `EXPIRY_VERIFIER` with a keyless pre-signed type-0 transaction (1000 gwei, 250,000 gas) that carries no chain ID. It replays on ETC at the same address, but its one-time sender must be funded with about 0.25 ETC before activation. The final ECIP MUST name who funds it, or specify an irregular state change.
8. **Opcodes and addresses.** `APPROVE` (0xaa), opcodes 0xb0–0xb5 and `ENTRY_POINT` at 0xaa do not collide with ETC's precompiles (0x01–0x09, Bastion's BLS range and P256VERIFY at 0x100) or any ETC-only opcode. Recheck against the final Bastion list and against any opcode the ECDSA-retirement mechanism adds.
9. **Validation-time opcode bans.** 8141's mempool bans on `BASEFEE`, `BLOBBASEFEE` and environment-dependent opcodes during VERIFY frames are kept unchanged, though some return constants on ETC, so account code stays portable.
10. **Block-level access lists.** EIP-7928's header field and body payload are built by mining pools on ETC, not by validator clients.

Nothing in this ECIP touches Ethash, difficulty or block rewards under ECIP-1017.

### Activation

| Network | Block |
| --- | --- |
| Mordor | TBD, after Ethereum's public testnets run Hegotá |
| Mainnet | TBD, after Ethereum mainnet activates Hegotá |

## Rationale

**Why frames cannot go into Bastion.** EIP-8141 requires 1559, 2718, 2780, 3529, 3607, 4844, 7594, 7702, 7708, 7778, 7825, 7976 and 8037; those pull in 7623, 7928, 8038 and 8246. The Glamsterdam set is not final on Ethereum until it activates, and 8037 changes block gas accounting to two dimensions. None of that is in Bastion as drafted.

**Why Olympia Zero first.** 8141 needs the 1559 transaction format and `BASEFEE`, not a fee policy. Pinning the base fee at zero ships the format and leaves the policy (ECIP-1111's floor and ECIP-1112's vault, or ECIP-1120's distribution) to a later fork. A computed base fee with a zero floor rises to 1 wei on the first busy block and compounds, so the value is pinned, not floored; BNB Chain does the same under BEP-226. Which fork carries Olympia Zero is open. If it rides Bastion, 7702 can land there too, but ECIP-1130's "No fee-market change" line must change with its authors' agreement.

**Why follow Ethereum's final scope rather than its devnet.** Ethereum's Hegotá scope is moving week to week. This ECIP names the core (8141 and Ethereum's ECDSA-retirement mechanism) as required and every companion as conditional on Ethereum shipping it, so ETC never carries an EIP that Ethereum drops, and never needs to re-open this ECIP to drop one.

**Why the ETC profile restricts values only.** A variant format would cut ETC off from Ethereum's wallets and hardware signers. Value restrictions (empty blob list, zero base fee, ETC chain ID) are already within what Ethereum tooling can produce.

**Why no protocol-wide ECDSA disablement.** Disabling ECDSA for every account or contract at once would lock funds in accounts and contracts that still rely on it, with no recovery. Opt-in per account lets holders, custodians and wallets choose when to retire their key.

### Ethereum Hegotá status (ACDE 250, Dec 3, 2026)

Taken from the call transcript, which is machine-generated and unreliable in places; nothing below was decided by vote, and the scope is expected to be set at ACDE on or about Dec 17, 2026.

- **Glamsterdam:** activates on the Hoodi testnet on Dec 15. Ethereum mainnet is penciled in for Jan 26, 2027, confirmed only if Hoodi goes well.
- **FOCIL:** its champion withdrew support for including it in Hegotá. Execution-layer teams agreed to remove it; the formal decision belongs to the consensus-layer call (ACDC) the following week.
- **Direction:** a minimal or accelerated post-quantum fork built around a core frames bundle, roughly what is on the current post-quantum devnet (devnet 3), with other considered EIPs reviewed one by one and defaulting to exclusion.
- **Companion EIPs (keyed nonces, assertions, recent roots):** implemented on the devnet but not well tested; to be postponed if they slow the core. The frames authors said that for a March–April fork they would drop assertions and recent roots and keep the keyed-nonce field dormant in the frame transaction; for a June–July fork all three could ship.
- **8141 itself:** at least one participant said it may have to be slimmed further for a March fork.
- **Set-code-from:** called the single biggest open question for the minimal scope. It is the current route to retiring an account's ECDSA key, but also lets an account copy code from another account, which adds complexity, changes code-hash semantics (a marker beside the 7702 delegation marker) and needs a snap-sync change. Unbundling the simple "retire ECDSA" part was proposed. It stays on devnet 3 for now so more people test it; that is not a scope decision.
- **EIP-8151 (disabling ECDSA recovery):** objected to as locking funds unless elliptic curves are shown to be broken; an opt-in, per-account form was proposed.
- **SELFDESTRUCT removal:** on the devnet and the most likely removal candidate, since participants want it only alongside a counterpart ("decreate") that is not on the devnet yet. Undecided.
- **leanSPHINCS:** most parameters frozen; quantum-attack analysis and the network impact of larger signatures still open, with a clearer picture expected within a week. Participants want an on-chain verifier as well.
- **Process:** an execution-layer post-quantum breakout the following Tuesday, more frequent coordination, and a final Hegotá scope decision at ACDE in two weeks.

## Backwards Compatibility

The frames fork is a hard fork. Clients that do not upgrade will reject blocks containing frame transactions, EIP-7928 access lists or EIP-8037 gas accounting.

- **Existing transactions.** Legacy, type-1 and type-2 transactions remain valid. EIP-2780, EIP-7976 and EIP-8038 change intrinsic and state-access gas costs, so gas estimates change at the fork.
- **Wallets and SDKs.** Builders keyed on type 0x06 and chain ID work unchanged. `baseFeePerGas` and `eth_feeHistory` report 0; a wallet that sets `maxFeePerGas` to twice the base fee plus the tip still produces valid transactions.
- **Contracts that read `BASEFEE`.** It returns 0; a contract that divides by `block.basefee` reverts until a later fork sets a floor.
- **Account contracts.** Post-quantum accounts written for Ethereum deploy to ETC as-is if opcodes and gas schedule match. Any difference changes verification cost and must be published.
- **Passkeys.** The P256 scheme needs P256VERIFY (EIP-7951), which Bastion includes.
- **Codeless EOAs.** 8141's default code lets an existing EOA send frame transactions with a secp256k1 signature. That is not post-quantum, but users can adopt frames before migrating keys.
- **`ORIGIN` and `tx.origin`.** 8141 changes `ORIGIN` semantics for frames; contracts that assume `tx.origin == msg.sender` for EOAs should be audited.
- **Explorers, indexers and hardware signers.** New transaction type, receipt fields, 7708 logs and 7928 payloads need parsing; hardware signers that gate frames on chain ID need ETC on their list.
- **Replay protection.** Frames carry `chain_id`, so a frame signed for Ethereum is invalid on ETC and the reverse.

## Test Cases

Not yet written. The Olympia Zero draft carries the vectors for the pinned base fee. This ECIP's vectors should cover the ETC profile, reusing Ethereum's Hegotá execution spec tests with an ETC fork map:

- A frame transaction with a non-empty `blob_versioned_hashes` is invalid, and `BLOBBASEFEE` returns 0.
- With `base_fee_per_gas = 0`, `required_max_fee` is 0, `BASEFEE` returns 0 and `GASPRICE` returns `max_priority_fee // max_gas`.
- A frame signed for chain ID 61 is invalid on Mordor (63), and the reverse.
- EIP-3607 still rejects non-frame transactions from senders with code; frame transactions are exempt.
- The frame transaction encoding, including any dormant `nonce_keys` field, round-trips byte for byte against Ethereum's Hegotá vectors.
- A block whose EIP-7928 access list does not match its execution is invalid.

## Security Considerations

- **The protection is opt-in.** Frames give each account a path off secp256k1; they do not move anyone. Accounts with exposed public keys stay exposed until their holders migrate, and an account is protected only once its ECDSA key is retired. That makes Ethereum's ECDSA-retirement mechanism part of the security property, not a convenience.
- **Unproven elliptic-curve threat.** A possible classical attack on elliptic curves was mentioned at ACDE 250 but not described. This ECIP does not depend on it; if it is confirmed, the urgency of ETC's frames fork rises and the case for any protocol-wide measure must be argued separately.
- **No protocol-wide ECDSA disablement.** Disabling ECDSA for all accounts would lock funds held by contracts and accounts that cannot migrate in time. This ECIP excludes it; a per-account opt-in is the only form considered.
- **Signature size and block propagation.** Hash-based signatures are large. On proof of work, larger blocks propagate more slowly and raise uncle and orphan rates, which favors large pools. Verification gas and block-size effects must be measured on Mordor with realistic post-quantum transactions before mainnet.
- **Code-hash changes.** If set-code-from ships as on the devnet, an account's code hash carries a new marker. Contracts and off-chain tooling that infer account type from code hash or code size must be checked.
- **Mempool denial of service.** VERIFY frames run arbitrary account code. 8141's validation-time opcode bans and gas limits must be applied exactly; ETC's lower block gas limit makes the per-transaction verification budget proportionally larger.
- **Block-level access lists on proof of work.** EIP-7928 must be validated by every node; a miner producing an invalid list produces an invalid block. Pool software must be tested on Mordor.
- **Expiry verifier.** Its deployment sender holds no key; anyone can fund it. Activation must not proceed until the deployment is confirmed on each network.

## Implementation

fukuii already has nearly everything except 8141 and the ECDSA-retirement mechanism, and needs re-gating; core-geth has none of the post-Cancun work and needs an upstream catch-up first, which is the plan's largest schedule risk. An early Hegotá makes that risk larger. Both were checked by reading source on Dec 3, 2026; neither was built or tested, and Besu was not checked.

| Work | fukuii | core-geth |
| --- | --- | --- |
| Olympia Zero | Small. Needs a pinned mode, a vault-check fix and its own fork entry | Small to moderate. Needs a pinned mode, the header rule, an ETC activation and per-chain elasticity |
| Unbundling Olympia | Moderate. One block switches on the whole ECIP-1121 set; `olympia` appears in 45 main source files | None. No Olympia code exists |
| Bastion as drafted | Small. Code exists, gated on Olympia | Moderate. Has 1153, 5656, 6780; lacks 7823, 7883, 7939, 7951; BLS must be replaced with final EIP-2537 |
| 7623, 7825, 7702 | Re-gate only | Absent; 7702 needs the set-code transaction type |
| Amsterdam set | Exists for Ethereum by timestamp; needs a block-number path for ETC | Absent, with Prague and Osaka before it |
| 8141 and ECDSA retirement | Absent | Absent |

### fukuii (staging at `963ca12f`)

- **Pinned base fee.** `BaseFeeCalculator` returns a hard-coded 1 gwei at the fork block and its increase branch adds at least 1 wei. Olympia Zero needs a pinned mode, and header validation must require 0.
- **Vault check halts the chain.** `BlockRewards.creditBaseFeeToTreasury` throws `OLYMPIA SAFETY: treasury address is zero` on ETC at the fork block before it looks at the base fee, and `etc-chain.conf` leaves the treasury unset. As written, ETC would stop at the fork block. The check must be skipped while the fee is pinned.
- **Floor in config and the pool.** ETC and Mordor set `base-fee-floor` to 1 gwei and the pool adds a 1 gwei minimum tip. Under Olympia Zero the floor is 0; the tip minimum is miner policy, and its cited source (ECIP-1122) should be confirmed.
- **Elasticity.** No one-time gas-limit scaling is configured for ETC, which matches the proposed multiplier of 1.
- **Unbundling.** The Olympia block switches on 1559 with the vault credit, the Olympia opcode set, 7702, BLS at 0x0b–0x11, P256VERIFY, 7825 and 7623. Each needs a separate fork entry. ECBP-1100 (MESS) reactivation is also keyed to the Olympia block and needs a home.
- **Later floor fork.** The floor is applied only on the decrease branch and the vault credit once per block, where ECIP-1111 requires the clamp on every path and a per-transaction credit. Inert at zero; fix before any floor fork.
- **Frames fork.** The Amsterdam EIPs exist behind timestamp checks (48 `isAmsterdam` call sites); ETC needs block-number activation. 8141 and the ECDSA-retirement mechanism are absent: transaction type, execution modes, opcodes, default code, mempool rules, the ETC profile, and the snap-sync change set-code-from would need.
- **3607.** Not located by name; to be confirmed if it is enforced for legacy types.

### core-geth

- **Repositories.** `ethereumclassic/core-geth` (main, 1.13.1-unstable, last commit Oct 12, 2026) and `etclabscore/core-geth` (master, 1.12.24-unstable, last commit Nov 8, 2026) are both active and differ in about 32 files. Both were checked, including branches and open pull-request heads; the findings hold for both. Neither has Olympia, ECIP-1111, ECIP-1121 or ECIP-1130 code. Both are on the go-ethereum v1.13 line.
- **Olympia Zero.** Upstream 1559 and 3198 exist with no ETC activation. `CalcBaseFee` returns 1 gwei at the fork block and adds at least 1 wei on increase, so a pinned mode and header rule are needed. The elasticity multiplier is a process-wide global, so a multiplier of 1 for ETC needs a per-chain value.
- **Bastion.** Transitions exist for 1153, 5656 and 6780; none for 7823, 7883, 7939 or 7951. The BLS precompiles are the old EIP-2537 draft (nine at 0x0a–0x12) and must be replaced with the final seven at 0x0b–0x11.
- **Pull-forwards.** 7623, 7825 and 7702 are absent.
- **3607.** Enforced unconditionally; frames need the waiver.
- **Frames fork.** No Prague, Osaka or Amsterdam execution EIPs exist as transitions. Upstream carried them across go-ethereum v1.15, v1.16 and v1.17, and core-geth also lacks v1.14's tracing hooks. The work is a rebase across four upstream release lines or per-EIP ports onto v1.13. Source alone does not support a day estimate.

### Other implementations

- **Besu (not checked).** fukuii's precompile code cites Besu's ETC Olympia paths. Confirm with its maintainers whether ETC is still supported.
- **Mining pools.** Block templates must include 7928 access lists and respect 8037's two gas dimensions; stratum and pool software needs an update and a Mordor rehearsal.

### Testing

Olympia Zero's test vectors (a pinned base fee on a busy block, a missing vault, the fork-block gas limit) should be shared between clients before any testnet. Ethereum's execution spec tests for Amsterdam and Hegotá can be reused with an ETC fork map. Mordor should run the frames fork until at least two independent clients agree on every frames test vector and on live blocks, including blocks carrying post-quantum signatures.

## References

- [EIP-8141: Frame Transaction](https://eips.ethereum.org/EIPS/eip-8141) (Draft)
- [EIP-8081: Hegotá Network Upgrade Meta](https://eips.ethereum.org/EIPS/eip-8081) (Draft)
- [EIP-7773: Glamsterdam Network Upgrade Meta](https://eips.ethereum.org/EIPS/eip-7773)
- [EIP-8250](https://eips.ethereum.org/EIPS/eip-8250), [EIP-7906](https://eips.ethereum.org/EIPS/eip-7906), [EIP-8272](https://eips.ethereum.org/EIPS/eip-8272), [EIP-7805](https://eips.ethereum.org/EIPS/eip-7805)
- [EIP-8037](https://eips.ethereum.org/EIPS/eip-8037), [EIP-7928](https://eips.ethereum.org/EIPS/eip-7928), [EIP-2780](https://eips.ethereum.org/EIPS/eip-2780), [EIP-7708](https://eips.ethereum.org/EIPS/eip-7708), [EIP-7778](https://eips.ethereum.org/EIPS/eip-7778), [EIP-7976](https://eips.ethereum.org/EIPS/eip-7976), [EIP-8038](https://eips.ethereum.org/EIPS/eip-8038), [EIP-8246](https://eips.ethereum.org/EIPS/eip-8246)
- [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702), [EIP-7623](https://eips.ethereum.org/EIPS/eip-7623), [EIP-7825](https://eips.ethereum.org/EIPS/eip-7825), [EIP-3607](https://eips.ethereum.org/EIPS/eip-3607), [EIP-7951](https://eips.ethereum.org/EIPS/eip-7951)
- [ECIP-1130: Bastion](https://ecips.ethereumclassic.org/ECIPs/ecip-1130) and [its discussion](https://github.com/orgs/ethereumclassic/discussions/575)
- [ECIP-1121](https://ecips.ethereumclassic.org/ECIPs/ecip-1121), [ECIP-1111](https://ecips.ethereumclassic.org/ECIPs/ecip-1111), [ECIP-1112](https://ecips.ethereumclassic.org/ECIPs/ecip-1112)
- Olympia Zero draft: [ECIP-XXXX: Olympia Zero](https://claude.ai/artifact/Ppd7qpNSQZ9zZzRzwn1GAw)
- [BEP-226: Enable EIP-1559 with base fee of 0](https://github.com/bnb-chain/BEPs/blob/master/BEPs/BEP226.md)
- [Ethereum post-quantum roadmap](https://pq.ethereum.org)
- All Core Devs Execution call 250, Dec 3, 2026 (transcript)
- core-geth: [ethereumclassic/core-geth](https://github.com/ethereumclassic/core-geth) and [etclabscore/core-geth](https://github.com/etclabscore/core-geth), default branches as of Dec 3, 2026
- fukuii, staging branch at `963ca12f`, Dec 3, 2026

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
