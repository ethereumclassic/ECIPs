---
lang: en
ecip: "?"
title: Frames (Frame Transactions on Ethereum Classic)
status: Draft
type: Meta
author: Cody Burns
created: 2026-12-05
discussions-to: https://github.com/orgs/ethereumclassic/discussions/593
requires: 1130, Olympia Zero (ECIP number TBD)
license: CC0-1.0
---

<!-- author: to be agreed with the draft 1 authors of ethereumclassic/ECIPs PR #592. -->

> **Design draft. No client implements this fork yet.** fukuii parses, validates and advertises a Frames activation
> (fork identifier), but gates nothing on it. Its EIP-8141 work waits for Ethereum's `tests-bogota-devnet@v3.*`
> fixtures and a live `bogota-devnet-3`. EIP-8141 is itself a Draft and is changing between devnets. Nothing below is
> a test result unless it says so.

## Simple Summary

Bring Ethereum's frame transactions (EIP-8141, transaction type `0x06`) to Ethereum Classic, with the EIPs they depend on, in a hard fork code-named Frames. Frame transactions let an account choose how it is authorised, which is the planned route to post-quantum account protection on ETC. The fork follows Ethereum's adoption of EIP-8141 in Hegotá (Bogotá on the execution layer).

## Abstract

Frames activates EIP-8141 in the revision Ethereum activates in Hegotá, together with the EIPs in EIP-8141's requirement closure that ETC does not have yet: EIP-7623, EIP-7702 and EIP-7825, and the Amsterdam execution EIPs listed below. It applies an ETC profile: no blob data, the base fee pinned at zero by Olympia Zero, and the EIP-3607 waiver for frame transactions only. It requires Bastion (ECIP-1130) and Olympia Zero, and may share Olympia Zero's activation. It activates by block number or by timestamp, with the same kind of activation as Bastion and Olympia Zero.

The block header layout at Frames is not decided. This draft lists the options.

## Motivation

ETC's accounts are secured by secp256k1 ECDSA. EIP-8141 separates a transaction's authorisation from that signature scheme: a transaction is a list of frames, and the sender's account code (or a default) decides whether to approve it. An account can then move to another signature scheme, including a post-quantum one, without a further change to the transaction format. EIP-8141 already defines a post-quantum protocol verifier (leanSPHINCS) beside the secp256k1 and P-256 ones. Ethereum is converging on this format for Hegotá. Adopting the same format, rather than an ETC-specific one, keeps wallets, libraries and audit tools shared between the two chains.

ECIP-1130 (Bastion) brings the post-Cancun EVM without fee-market change. Olympia Zero brings the EIP-1559 format with a base fee of zero. EIP-8141 needs both. From Bastion it needs EIP-6780, which is in its requirement closure (through EIP-2780, EIP-8037, EIP-7708 and EIP-8246), EIP-7951's `P256VERIFY`, which its P-256 verifier calls, and EIP-1153's `TLOAD`/`TSTORE`, which it references. It also needs the EIPs listed in the Specification.

## Specification

### Activation

Each network names either `FORK_BLOCK` or `FORK_TIMESTAMP` for this fork, never both, as in Olympia Zero:

- by block number, active in a block when `block.number >= FORK_BLOCK`;
- by timestamp, active in a block when `block.timestamp >= FORK_TIMESTAMP` (unsigned 64-bit).

Every rule is evaluated against the block's own `(number, timestamp)`; an ommer under its own (Olympia Zero, rule 9).

Ordering follows Olympia Zero's rule: no block-number fork after any timestamp fork, and a timestamp activation for Frames only once the forks it requires are active, at a timestamp later than the block that activated them. Where Olympia Zero is not yet active, Frames activates by block number.

1. Frames requires Bastion and Olympia Zero. Both MUST be scheduled on any network that schedules Frames, and Frames MUST NOT activate before either.
2. Frames MUST use the same kind of activation as Bastion and Olympia Zero. Where Olympia Zero activates by block number, Frames activates by block number too; where it activates by timestamp, so does Frames.
3. Frames' value MUST be greater than or equal to each required fork's. Frames MAY share an activation with Olympia Zero, with Bastion, or with both.

Fork identifier: as in Olympia Zero (block entries, then timestamp entries; no placeholder `next`).

Mordor: TBD, after Ethereum's testnets run Hegotá. ETC mainnet: TBD, after Ethereum mainnet activates Hegotá.

### EIPs activated

"EIP status" is the status at EIPs master `7188434f` (2026-12-05).

| EIP | Title | EIP status | Why it is here | Status on ETC before Frames |
| --- | --- | --- | --- | --- |
| 8141 | Frame transaction | Draft | The purpose of the fork | absent |
| 7702 | Set EOA account code | Final | Required by EIP-8141 (a delegated target runs its delegated code) | deferred by ECIP-1130 |
| 7825 | Transaction gas limit cap (2^24) | Final | Required by EIP-8141 (`TX_MAX_GAS_LIMIT`) | deferred by ECIP-1130 |
| 7623 | Increase calldata cost (floor) | Final | Required by EIP-7976, EIP-2780 and EIP-8037, which EIP-8141 requires | deferred by ECIP-1130 |
| 7976 | Calldata floor 64/64 gas per byte | Last Call | Required by EIP-8141 (the floor of `max_gas`) | absent |
| 2780 | Resource-based intrinsic gas | Last Call | Required by EIP-8141 (`TX_VALUE_COST`) | absent |
| 7708 | ETH transfers emit a log | Last Call | Required by EIP-8141 | absent |
| 7778 | Block gas without refunds | Last Call | Required by EIP-8141 | absent |
| 8037 | State creation gas, state-gas dimension | Last Call | Required by EIP-8141 (frame `limits = [execution, state]`) | absent |
| 7928 | Block-level access lists | Last Call | Required by EIP-2780 and EIP-8037, which EIP-8141 requires; EIP-8141 also specifies BAL recording. Whether ETC carries the header commitment depends on the header decision below. | absent |
| 8038 | State-access repricing | Last Call | Required by EIP-2780 and EIP-8037 | absent |
| 8246 | Remove SELFDESTRUCT burn cases | Last Call | Required by EIP-7708 | absent |

EIP-7623's own floor constants (10 and 40 gas per token) never apply on ETC: EIP-7976 replaces them at the same fork, with a uniform 64/64 floor.

**Requirement closure.** EIP-8141's direct requirements are EIP-1559, EIP-2718, EIP-2780, EIP-3529, EIP-3607, EIP-4844, EIP-7594, EIP-7702, EIP-7708, EIP-7778, EIP-7825, EIP-7976 and EIP-8037. Following `requires` from those adds:

| Added by the closure | Through | On ETC |
| --- | --- | --- |
| EIP-7623 | EIP-7976, EIP-2780, EIP-8037 | Frames |
| EIP-7928, EIP-8038 | EIP-2780, EIP-8037 | Frames |
| EIP-8246 | EIP-7708 | Frames |
| EIP-6780 | EIP-2780, EIP-8037, EIP-7708, EIP-8246 | Bastion |
| EIP-4788 | EIP-7708, only for the `SYSTEM_ADDRESS` constant | not adopted (profile item 8) |
| EIP-2929, EIP-2930, EIP-3541, EIP-1052, EIP-684, EIP-161 | several | already active |

Of the direct requirements, EIP-1559 comes from Olympia Zero; EIP-2718 and EIP-3529 are active on ETC (Magneto, Mystique); EIP-3607 is covered by the profile below; EIP-4844 and EIP-7594 are needed only for blobs, which the profile excludes. Apart from EIP-8141 and the EIPs Ethereum already runs (EIP-7623, EIP-7702, EIP-7825), every EIP in the table belongs to Ethereum's Glamsterdam set (EIP-7773), not to Hegotá. In Hegotá, EIP-8081 schedules only EIP-7805 (FOCIL) and EIP-8141. EIP-8250, EIP-8298, EIP-7906, EIP-8151 and EIP-8272 are companions Ethereum is considering, not requirements.

Not activated: EIP-2935, EIP-7910, EIP-7934 and EIP-7935, which ECIP-1130 left out and which ECIPs discussion #593 does not propose to add back. The rest of Ethereum's Amsterdam fork (EIP-7843 `SLOTNUM`, EIP-8024 `DUPN`/`SWAPN`/`EXCHANGE`, EIP-7954, EIP-7981, EIP-7997's deterministic factory, the proof-of-stake and blob EIPs) and the Hegotá EIPs other than EIP-8141 (EIP-7805 FOCIL among them) are not part of this fork. EIP-8141's mempool `deploy` frame typically uses EIP-7997's factory, but nothing in EIP-8141 depends on it. EIP-8250 (keyed nonces) and the account-level ECDSA retirement mechanism are listed under Open Questions.

The EIP-8141 revision is the one Ethereum activates in Hegotá. Until Ethereum fixes it, this ECIP cannot pin a commit. fukuii will pin the revision that `tests-bogota-devnet@v3.0.0` is filled from (unreleased as of 2026-12-05), and re-pin per devnet. EIPs master `7188434f` already carries PROOF frames (EIPs#12714); SETCODEFROM (EIP-8298, EIPs#12716) is open. The EIP text and EELS `forks/bogota` still differ on frame-mode numbering, so the fixtures' EELS commit, not the EIP text alone, is the pin.

### ETC profile of EIP-8141

The profile restricts values, not formats: the transaction type, its RLP, the signature hash, the opcodes and the constants are Ethereum's.

1. **No blobs.** A frame transaction with a non-empty `blob_versioned_hashes` is invalid. `blob_base_fee` is not defined on ETC (no `excessBlobGas`); the blob terms of `required_max_fee` and `base_fee_paid` are omitted.
2. **Blob opcodes.** `BLOBHASH` (`0x49`) and `BLOBBASEFEE` (`0x4a`) remain undefined; a frame executing either halts exceptionally. On Ethereum, `BLOBHASH` in a frame of a transaction with no blobs pushes 0.
3. **Base fee zero.** Olympia Zero pins `baseFeePerGas` to 0, so EIP-8141's `required_max_fee` is 0, `max_fee` bounds only the priority fee, and the whole fee goes to the coinbase. Where EIP-8037 would change the base-fee update, it has no effect: the base fee is not computed.
4. **EIP-3607 waiver for type 6 only.** As EIP-8141 specifies, a frame transaction's sender may have code. Every other transaction type keeps EIP-3607's rule (a sender with code other than an EIP-7702 delegation indicator is invalid).
5. **Chain id** 61 on ETC mainnet, 63 on Mordor.
6. **No address or opcode collisions.** `APPROVE` (`0xaa`), the introspection opcodes (`0xb0`–`0xb4` at EIPs master `7188434f`), `ENTRY_POINT` (address `0xaa`) and the protocol-verifier addresses (`0x81a1`–`0x81a3`, provisional in EIP-8141) are unused on ETC. Final allocations are taken from the pinned revision and re-checked against ETC's precompiles (`0x01`–`0x09`, `0x0b`–`0x11`, `0x100`) and any ETC-only proposals (e.g. EIP-8355 at `0x13`).
7. **Validation-prefix bans unchanged.** EIP-8141's opcode bans for the validation prefix apply unchanged. `BASEFEE` stays banned although it is constant on ETC; `BLOBBASEFEE` and `SLOTNUM` are undefined on ETC and halt.
8. **EIP-7708 logs** use the EIP-4788 `SYSTEM_ADDRESS` (`0xff…fe`) as their emitter. EIP-4788 itself is not adopted.
9. **`EXPIRY_VERIFIER`.** `EXPIRY_VERIFIER` is deployed by EIP-8141's keyless pre-EIP-155 transaction, which is valid on ETC and needs 0.25 ETC at its sender; anyone may fund it, before or after activation. Until code is present at `EXPIRY_VERIFIER`, a frame transaction with an expiry frame is invalid, and clients MUST NOT evaluate the expiry check without executing the code unless the canonical runtime code is present.

### Header (deferred to this ECIP)

**Not decided.** Olympia Zero fixes the ETC header at 16 items (the 15 pre-London fields and `baseFeePerGas`) and makes every post-merge shape invalid. EIP-7928 adds `block_access_list_hash` to the header. Ethereum's Amsterdam header has 23 items: after `baseFeePerGas` come `withdrawalsRoot`, `blobGasUsed`, `excessBlobGas`, `parentBeaconBlockRoot`, `requestsHash`, `blockAccessListHash` and `slotNumber`, and ETC has no use for six of them. Bogotá adds no header field. The options:

| Option | Header at Frames | For | Against |
| --- | --- | --- | --- |
| A | 17 items: the 16-item header, then `blockAccessListHash` | Carries only what ETC uses | An ETC-only layout: field positions differ from Ethereum's, so shared decoders need a chain-specific case |
| B | Ethereum's 23-item layout, with the six unused fields fixed (empty-trie withdrawals root and no withdrawals, zero blob gas, a zero parent beacon root, the empty requests hash, a fixed slot number) | Ethereum's decoders and tooling read it unchanged | Six fields with fixed values; reopens the post-merge shapes Olympia Zero forbids, so every one of them needs a stated value and a validity rule. A header with `withdrawalsRoot` implies a withdrawals list in the body, which Olympia Zero rule 8 forbids, so the body shape must be stated too |
| C | No header change: EIP-7928's header commitment is not adopted, the header stays at 16 items | Smallest header change. EIP-8141 does not use the BAL directly, but EIP-2780 and EIP-8037 require EIP-7928: option C adopts them without its header commitment, a deviation this ECIP must state (and confirm against EELS that no gas or state result depends on the BAL) | Diverges from Ethereum's Amsterdam execution set; block access lists are not available for parallel execution on ETC |

Under options A and B, the block access list also needs a transport. Ethereum moves it through the Engine API and eth/71 (EIP-8159), not in the block body, and heals it over snap/2 (EIP-8189). ETC has no Engine API. EIP-7928 also adds a block-validity rule, `bal_items <= block_gas_limit // 2000`: about 4,000 items at a gas limit of 8M.

What fukuii needs decided before it can implement the ETC Frames header:

- whether EIP-7928's header commitment is part of Frames;
- the exact item count and order of the header at and after Frames, and the value of any fixed field;
- the block body shape at and after Frames;
- under options A and B, the BAL transport: whether ETC adopts eth/71 and snap/2 BAL healing;
- the shape rule at the boundary (16 items before Frames, the chosen shape from it), including ommers on either side;
- the meaning of `gasUsed` at Frames: EIP-7778 counts execution gas before refunds, and EIP-8037 makes a block's gas used the larger of its execution and state gas. A receipt's `cumulative_gas_used` then no longer sums to the header's `gasUsed` (EIP-8037, "Receipt semantics").

fukuii decodes and validates the ETC header separately from Ethereum's today (`BlockHeader.validateFieldCount` and `BlockHeaderValidatorSkeleton.validateExtraFields` do not apply the Ethereum shapes on ETC), so any of the three options is implementable; option B is the one that needs the most new validation.

### Requirements on other forks

- **Olympia Zero.** Required; may share the activation. Frames uses the same kind of activation (Activation, rule 2).
- **Bastion.** Required; may share the activation. EIP-8141's `P256_VERIFIER` (6,900 gas) verifies through `P256VERIFY` (EIP-7951), which Bastion brings.

## Rationale

**Follow Ethereum's EIP-8141.** A frame transaction on ETC and on Ethereum should be the same bytes with a different chain id, so that the signing and verification code is shared. The profile only restricts values.

**EIP-8141 and its requirement closure, nothing else.** The fork carries what EIP-8141 needs and no more. EIP-7623, EIP-7825 and EIP-7702, which ECIP-1130 deferred, return here because EIP-8141 requires them. EIP-7928, EIP-8038 and EIP-8246 are in the closure through EIP-2780, EIP-8037 and EIP-7708. EIP-2935, EIP-7910, EIP-7934 and EIP-7935 stay off, because EIP-8141 does not need them. EIP-7928's header commitment is tied to the header decision.

**Block or timestamp activation.** Ethereum schedules Hegotá by time. Allowing a timestamp activation lets ETC follow Ethereum's schedule closely if it chooses; block activation stays available. Frames must use the same kind as Olympia Zero, because a timestamp fork that requires a block-number fork can become active first if hashrate drops (Olympia Zero, Rationale).

## Backwards Compatibility

A hard fork. New transaction type `0x06`, new opcodes, new receipt shape for frame transactions (EIP-8141: per-frame status and gas, a payer, no transaction-level status), changed gas accounting (EIP-2780, EIP-7623/7976, EIP-7778, EIP-8037, EIP-8038), and possibly a changed header. Existing transaction types stay valid. EIP-7825's 2^24 cap applies to a transaction's execution gas (as amended by EIP-8037), and `tx.gas` is capped at 2^32 − 1; while ETC's block gas limit stays below 2^24, the block limit is the binding bound. Wallets and indexers that read receipts must handle the frame receipt. Three further effects matter to tools:

- the frame transaction hash is a two-level hash, not `keccak(0x06 ‖ payload)`;
- EIP-7708 adds a log to every value transfer of every transaction type, which changes receipts and blooms;
- with EIP-8246, `SELFDESTRUCT` no longer burns.

## Implementation considerations

These come from fukuii's work so far and apply to any client that shares an implementation of these EIPs between Ethereum and ETC.

- **Flags that must split.** An implementation of Ethereum's Amsterdam fork may switch its EIPs on together. ETC Frames enables a subset, so every place that assumes they move together must be split. In fukuii three readers still do: the Amsterdam calldata floor adds EIP-7981's access-list cost under the EIP-7976 gate; the VM orders go-ethereum's Amsterdam code-store errors on the EIP-8037 flag; and the `TX_MAX_GAS_LIMIT` check rides on EIP-8037. The block-level Amsterdam gates (the access list, the header shape, EIP-7778's validators) are keyed on Ethereum's Amsterdam timestamp and need per-EIP predicates.
- **EIP-7825 has two copies.** fukuii states the transaction gas cap once for block validation (`StdSignedTransactionValidator.validateTxGasLimitCap`) and once for the pool and `eth_estimateGas` (`TxAdmission.txGasLimitCapped`). Both move to Frames together, or the pool admits what blocks refuse.
- **The calldata floor and the stateless pre-filter.** fukuii's ETC transaction pre-filter is built at "all configured ETC forks" and keeps the calldata floor (EIP-7623, as amended by EIP-7976) off on purpose until a fork that carries it is active. When Frames enables EIP-7976, the filter must not switch on a floor that is scheduled but not yet active.
- **Miner coordinates.** A block producer picks its timestamp before it decides the header shape and the rules, and selects ommers and its gas-limit target at the block's `(number, timestamp)`. fukuii does the first and not yet the second; both are required before any timestamp-activated ETC fork.
- **EIP-8037 on a small gas limit.** EIP-8037 bounds a transaction's state gas by the block gas limit. With Ethereum's `CPSB` = 1530 and ETC's gas limit of about 8M, a new account costs 120 × 1530 = 183,600 state gas, so no transaction can deploy more than about (8,000,000 − 183,600) / 1530 ≈ 5,108 bytes of code (EIP-170 allows 24,576). A new storage slot costs 64 × 1530 = 97,920 state gas, so a block can create at most about 81 new storage slots. Adopting Ethereum's constants unchanged therefore requires a higher ETC gas limit; otherwise this ECIP must set an ETC `CPSB`, which changes no format but changes every state-creation cost.
- **Pool admission** of frame transactions follows EIP-8141's validation-prefix rules, judged at the pending block's point on ETC (Olympia Zero, non-normative guidance).

## Test Cases

**Planned, not run.** No client implements this fork.

1. **Fixtures.** `ethereum/execution-specs` `tests-bogota-devnet@v3.*` blockchain and engine fixtures for EIP-8141, run against each client as a CI gate; the first pinned target is `bogota-devnet-3` with `tests-bogota-devnet@v3.0.0` (unreleased as of 2026-12-05). These run on Ethereum's profile (a 23-item proof-of-stake header, a non-zero base fee, blobs). They check the code shared with Ethereum, not the ETC profile. Engine fixtures apply to Ethereum only, since ETC has no Engine API.
2. **ETC-profile fixtures.** The EEST EIP-8141, EIP-8037, EIP-2780, EIP-7708 and EIP-7976 tests filled against an ETC-profile fork definition (base fee 0, no blobs, the chosen header), cross-checked against core-geth's `t8n`.
3. **hive.** The EELS consume simulators (`consume-engine`, `consume-rlp`) with the Bogotá fork, for the Ethereum side; devp2p for type `0x06` gossip and frame receipts.
4. **Ethereum devnet.** Follow `bogota-devnet-3` for 24 hours beside the other execution clients on it, with every block's hash, state root and receipts root matching; then propose blocks with frame transactions that the other clients import. The devnet-3 client lineup is not yet known; ethrex ran on devnet-2.
5. **Differential RPC.** A corpus of frame transactions (each mode and signature scheme, atomic batches, a paymaster, a failing VERIFY frame) sent to two clients, comparing receipts, traces and gas used.
6. **ETC profile.**
   - a non-empty `blob_versioned_hashes` is invalid;
   - `required_max_fee` is 0 under Olympia Zero; `max_fee = 0` is valid and the coinbase receives 0;
   - with a non-zero tip, the coinbase receives the whole fee;
   - `BLOBHASH` and `BLOBBASEFEE` in a frame halt;
   - an expiry frame before and after `EXPIRY_VERIFIER` is deployed;
   - a type-6 sender with code is valid; a type-2 sender with code other than a delegation indicator is invalid;
   - an EIP-7708 log on a legacy value transfer;
   - header `gasUsed = max(execution, state)`;
   - the 64/64 calldata floor from Frames;
   - EIP-7702 (type 4), EIP-7623 and EIP-7825 off before Frames and on from it.
7. **Ordering matrix.** As for Bastion and Olympia Zero: Frames with each required fork before it and at the same activation, by block and by timestamp; a schedule that mixes kinds between Frames and a required fork is refused.
8. **ETC cross-client.** The same comparison against core-geth on a shared Gorgoroth devnet once core-geth implements the profile.

## Reference Implementation

None yet. fukuii has the activation and ordering rules (`EtcForkSchedule`: `frames-block-number` or `frames-timestamp`, PR [#2216](https://github.com/chippr-robotics/fukuii/pull/2216)), the fork identifier entries, and an empty Frames EVM overlay (`EvmConfig.FramesOverlay`, PR [#2220](https://github.com/chippr-robotics/fukuii/pull/2220)). Its Ethereum Bogotá timestamp is configured dormant (PR [#2217](https://github.com/chippr-robotics/fukuii/pull/2217)). The plan is one EIP-8141 implementation shared by Ethereum's Bogotá and ETC's Frames.

fukuii's ordering check predates this draft's rule 2. It still accepts Frames by timestamp after Bastion and Olympia Zero by block number, and its Frames activation check (`EtcForkSchedule.isFramesActive`) reads only the timestamp for a timestamp schedule. Both must follow the Activation rules when Frames is implemented.

## Security Considerations

- **A moving target.** EIP-8141 is a Draft. EIPs master `7188434f` replaced its signature list with PROOF frames (EIPs#12714), and EIP-8250 may change the nonce field. ETC should not schedule Frames on Mordor before Ethereum fixes the revision it activates.
- **Mempool.** Frame transactions run account code during validation. EIP-8141's validation-prefix rules, gas limits on VERIFY frames and banned opcodes protect the pool; they must apply unchanged on ETC. EIP-8141's exposure and reservation rules key on `max_fee`, and its replacement bump is 10% of both fee fields. At zero fees they bind nothing, so a node's minimum tip is ETC's only spam price.
- **`EXPIRY_VERIFIER` before deployment.** EIP-8141 lets clients skip executing the expiry verifier and evaluate the deadline directly. Until the contract is deployed on ETC, an expiry frame targets empty code and the transaction is invalid; a client that skips execution would accept what others reject (profile item 9).
- **Signature schemes.** Accounts that keep secp256k1 remain exactly as exposed as today. The post-quantum benefit comes only when accounts move to a scheme that resists quantum attack. EIP-8141's leanSPHINCS verifier is native, but an account still needs code that checks `HASCLAIM` for it, and its ECDSA key stays live until it is retired through account code or a later ECDSA-retirement mechanism.
- **Header.** Whichever option is chosen, a client that reuses Ethereum's header code must reject every shape other than the chosen one (Olympia Zero, Security Considerations, on post-merge shapes).
- **State growth.** EIP-8037's constants at ETC's gas limit cap contract size at about 5,108 bytes and new storage slots at about 81 per block (Implementation considerations).

## Open Questions

1. **The header layout** (options A, B, C above), and with it whether EIP-7928's header commitment is part of Frames. Option C is a deviation from EIP-8141's requirement closure that this ECIP would have to state.
2. **Shared activation with Olympia Zero.** Istora Mandiri's question in discussion #593: one fork with everything, or a smaller bundle first and EIP-1559 later beside the post-quantum work. If Olympia Zero shares Frames' activation, the second is "Bastion, then Olympia Zero and Frames together".
3. **EIP-8038 and EIP-8246.** None. EIP-8038 and EIP-8246 are in EIP-8141's requirement closure.
4. **Nonce layout** (EIP-8141's single nonce or EIP-8250's keyed nonces) and the **account-level ECDSA retirement** mechanism (EIP-8298 `SETCODEFROM`, proposed for `bogota-devnet-3`, EIPs#12716, open). Follow Ethereum's choice, opt-in per account; a protocol-wide disablement of ECDSA is excluded.
5. **`EXPIRY_VERIFIER` funding.** Who funds the deployment's 0.25 ETC, and whether before or after activation.
6. **EIP-8037's constants** on ETC's gas limit. EIP-8037 bounds a transaction's state gas by the block gas limit. With Ethereum's `CPSB` = 1530 and ETC's gas limit of about 8M, no transaction can deploy more than about 5,108 bytes of code (EIP-170 allows 24,576) and a block can create at most about 81 new storage slots. Adopting Ethereum's constants unchanged therefore requires a higher ETC gas limit; otherwise this ECIP must set an ETC `CPSB`, which changes no format but changes every state-creation cost.
7. **ECIP type.** The profile and the header are consensus rules. They may belong in a companion Standards Track Core ECIP that this Meta ECIP lists, as Olympia Zero is to Bastion.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
