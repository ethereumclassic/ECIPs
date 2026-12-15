---
lang: en
ecip: 1133
title: Fork 2 Frame Transactions and Protocol Upgrades
author: Cody Burns (@realcodywburns), Diego López León (@diega), Istora Mandiri (@IstoraMandiri), 
status: Draft
type: Meta
created: 2026-12-05
discussions-to: https://github.com/orgs/ethereumclassic/discussions/593
license: CC0-1.0
---

## Simple Summary

Enable frame transactions ([EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)), planned by the Ethereum Foundation for the **Hegotá** upgrade, together with the execution-layer EIPs they require, on the Ethereum Classic network in a hard-fork code-named _Stinger_ , to provide a path to post-quantum account protection that stays compatible across these networks.

## Abstract

Add support for frame transactions, as Ethereum activates them in _Hegotá_, and the EIPs they require that Ethereum Classic does not have after Fork 1 (ECIP-TBD). Most of those requirements come from Ethereum's _Amsterdam_ upgrade (EIP-7773); EIP-7623 and EIP-7825 come from _Prague_ and _Osaka_. The proposed changes for this Ethereum Classic upgrade include:

| EIP | Description | Status |
| --- | --- | --- |
| 8141 | Frame transaction (type `0x06`) | Include, with ETC parameters |
| 7851 | Code-controlled EOA delegation | Include |
| 7825 | Transaction gas limit cap | Include |
| 7623 | Increase calldata cost | Include |
| 7976 | Increase calldata floor cost | Include |
| 2780 | Resource-based intrinsic transaction gas | Include |
| 7708 | ETH transfers emit a log | Include, with ETC parameters |
| 7778 | Block gas accounting without refunds | Include |
| 8037 | State creation gas cost increase | Include, constants TBD |
| 8038 | State-access gas cost update | Include |
| 8246 | Remove `SELFDESTRUCT` burn | Include |
| 7928 | Block-level access lists | Include, without the header commitment |

This upgrade requires Fork 1 and the Zero Base Fee ECIP (ECIP-TBD), and may share Fork 1's activation block. This document proposes the following blocks at which to implement these changes in the Ethereum Classic networks:

- `TBD` on Mordor testnet
- `TBD` on Ethereum Classic mainnet

For more information on the transaction type, opcodes and their respective EIPs and implementations, please see the _Specification_ section of this document.

## EIP Summaries and expected action

### Included

- EIP-8141 "Frame transaction": Adds transaction type `0x06`, a list of frames in which the sender's account code, or a protocol verifier, approves the transaction. EIP-8141 defines two protocol verifiers: secp256k1 and the post-quantum leanSPHINCS scheme.
  - The revision adopted is the one Ethereum activates in _Hegotá_, taken from the execution-spec test fixtures, not from the EIP text alone.
  - EIP-8141 lists EIP-4844 and EIP-7594 among its requirements. ETC adopts neither: a frame transaction with a non-empty `blob_versioned_hashes` is invalid. The blob terms of the fee calculation are omitted, and `BLOBHASH` (`0x49`) and `BLOBBASEFEE` (`0x4A`) remain undefined.
  - With the base fee fixed at zero, `required_max_fee` is zero and the whole fee goes to the coinbase.
  - A frame transaction's sender may have code, as EIP-8141 specifies. Every other transaction type keeps EIP-3607's rule.
  - The validation-prefix opcode bans apply unchanged, including the ban on `BASEFEE`.
  - The `EXPIRY_VERIFIER` contract is deployed by EIP-8141's keyless transaction, which needs 0.25 ETC at its sender. Until its code is present, a frame transaction with an expiry frame is invalid, and clients must not evaluate the expiry check without executing the code.
- EIP-7851 "Code-Controlled EOA Delegation": Adds the delegation designator `0xef0101 || address`, which disables the address's ECDSA key, and the opcode `SETSELFDELEGATE`, with which the address's own code sets it. Required by EIP-8141.
  - Requires EIP-7702, active from Fork 1, and EIP-8038.
  - The change is one-way. The code can still change the delegate, but transactions signed with the address's ECDSA key are invalid and EIP-7702 authorizations it signs are skipped.
  - The opcode number is provisional in EIP-7851.
- EIP-7825 "Transaction gas limit cap": Caps a transaction at 2^24 (16,777,216) gas. Required by EIP-8141.
  - The cap is above ETC's current block gas limit, so it binds nothing until the gas limit rises past it.
- EIP-7623 "Increase calldata cost": Adds a calldata floor price. Required by EIP-7976, EIP-2780 and EIP-8037.
  - Its floor constants are replaced at the same fork by EIP-7976, so they never apply on ETC.
- EIP-7976 "Increase calldata floor cost": Sets a uniform calldata floor of 64 gas per byte. Required by EIP-8141.
- EIP-2780 "Resource-Based Intrinsic Transaction Gas": Prices a transaction's intrinsic gas by the resources it uses. Required by EIP-8141.
- EIP-7708 "ETH transfers emit a log": Every value transfer emits a log. Required by EIP-8141.
  - Logs use EIP-4788's `SYSTEM_ADDRESS` (`0xff…fe`) as their emitter. EIP-4788 itself is not adopted.
- EIP-7778 "Block gas accounting without refunds": Block gas is counted before refunds. Required by EIP-8141.
- EIP-8037 "State creation gas cost increase": Adds a state-gas dimension. Required by EIP-8141.
  - The header's `gasUsed` becomes the larger of a block's execution gas and state gas.
  - The constants are TBD: Ethereum's (`CPSB` = 1530) with a higher ETC gas limit, or an ETC value at the current gas limit (see Rationale).
- EIP-8038 "State-access gas cost update": Re-prices state access. Required by EIP-2780, EIP-7851 and EIP-8037.
- EIP-8246 "Remove SELFDESTRUCT Burn": `SELFDESTRUCT` no longer burns value. Required by EIP-7708.
- EIP-7928 "Block-level access lists": Required by EIP-2780 and EIP-8037.
  - ETC adopts the access tracking other EIPs depend on, and does not adopt the header field `block_access_list_hash`, the block-validity rule on the access list, or its network transport. A block carries no access list.
  - The header stays the 16-item header of the Zero Base Fee ECIP. Every other shape, including Ethereum's _Amsterdam_ header, is invalid.
  - Before this ECIP leaves Draft, it must be confirmed against the execution specifications that no gas or state result depends on the access list itself.

From this fork, the valid transaction types are 0, 1, 2, 4 and 6.

### Omitted (not applicable to ETC)

- The Proof-of-Stake and blob EIPs of _Amsterdam_ and _Hegotá_, including EIP-7805 (FOCIL) and EIP-8483 (post-quantum material registration for validators, through EIP-7685 execution requests).

### Deferred

- EIP-8288 "Signature aggregation": to a later fork, once Ethereum settles it.
- EIP-8151 "Account-code-restricted `ecRecover`": not required by EIP-8141. Until it, or a similar change, is adopted, `ecrecover` in contracts still accepts an address's ECDSA signatures after EIP-7851 disables its key. This covers `permit`-style approvals.
- Further signature-scheme precompiles: when added, they should take Ethereum's interface and address; for ML-DSA, EIP-8355.
- The rest of _Amsterdam_ (EIP-7843, EIP-8024, EIP-7954, EIP-7981, EIP-7997): not required by EIP-8141.
- EIP-2935, EIP-7910, EIP-7934 and EIP-7935: as in Fork 1.

## Motivation

Ethereum Classic accounts are secured by secp256k1 ECDSA, which a sufficiently large quantum computer could break. EIP-8141 separates a transaction's authorization from its signature scheme: the sender's account code, or a protocol verifier, approves each transaction. An account can then move to another signature scheme, including the post-quantum leanSPHINCS, without a further change to the transaction format.

Adopting Ethereum's format byte for byte, rather than an ETC-specific format or an ETC-only precompile, keeps wallets, libraries, audit tools and test fixtures shared between the two networks.

Fork 1 brings two of EIP-8141's requirements: EIP-7702 and the EIP-1559 format. This fork carries the rest of the requirements that apply to ETC, and nothing else.

## Specification

Technical specifications for each EIP can be found at those documents respectively:

- [EIP-8141](https://eips.ethereum.org/EIPS/eip-8141): Frame transaction
- [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851): Code-Controlled EOA Delegation
- [EIP-7825](https://eips.ethereum.org/EIPS/eip-7825): Transaction gas limit cap
- [EIP-7623](https://eips.ethereum.org/EIPS/eip-7623): Increase calldata cost
- [EIP-7976](https://eips.ethereum.org/EIPS/eip-7976): Increase calldata floor cost
- [EIP-2780](https://eips.ethereum.org/EIPS/eip-2780): Resource-Based Intrinsic Transaction Gas
- [EIP-7708](https://eips.ethereum.org/EIPS/eip-7708): ETH transfers emit a log
- [EIP-7778](https://eips.ethereum.org/EIPS/eip-7778): Block gas accounting without refunds
- [EIP-8037](https://eips.ethereum.org/EIPS/eip-8037): State creation gas cost increase
- [EIP-8038](https://eips.ethereum.org/EIPS/eip-8038): State-access gas cost update
- [EIP-8246](https://eips.ethereum.org/EIPS/eip-8246): Remove SELFDESTRUCT Burn
- [EIP-7928](https://eips.ethereum.org/EIPS/eip-7928): Block-level access lists, without the header commitment

This fork MUST NOT activate on a network before Fork 1 and the Zero Base Fee ECIP are active there. The chain id is 61 on Ethereum Classic mainnet and 63 on Mordor.

## Rationale

__Interoperability__: A frame transaction on ETC and on Ethereum is the same bytes with a different chain id, so signing and verification code and test fixtures are shared. ETC's parameters restrict values, never formats.

__Header__: Three layouts were considered in discussion #593: a 17-item ETC-only header with the access-list hash, Ethereum's 23-item header with unused fields fixed, or no change. No change was chosen. EIP-8141 does not use the access list directly, the other two need a transport ETC does not have, and the 23-item layout reopens header fields the Zero Base Fee ECIP forbids. A later fork can add the commitment if ETC wants parallel execution.

__EIP-8037 and the gas limit__: At ETC's gas limit of about 8 million, Ethereum's constants limit a deployed contract to about 5,108 bytes and a block to about 43 new accounts. Two routes are under discussion: keep Ethereum's constants and raise ETC's gas limit, toward about 38 million, through miners' existing vote; or set an ETC `CPSB` of up to about 300 gas per byte at the current limit, which breaks gas parity with Ethereum.

__Timing__: Two options are under discussion: activate on Ethereum's _Hegotá_ schedule, or after frame transactions have run on Ethereum mainnet without incident for an agreed period. In either case this fork is not scheduled on Mordor before Ethereum fixes the EIP-8141 revision it activates.

__Existing accounts__: A secp256k1 account keeps its address and key. Moving to a post-quantum scheme is opt-in, per account. An account can be a new frame account whose code verifies leanSPHINCS, or keep its address and take account code through EIP-7702. Through EIP-7851, that code can then disable the address's ECDSA key, so a broken key can no longer send transactions or sign delegations for it. Signatures that contracts check with `ecrecover` are not covered until EIP-8151 or a similar change is adopted. A protocol-wide disablement of ECDSA is not proposed.

## Security Considerations

- __A moving target__: EIP-8141 and EIP-7851 are Drafts and are changing between Ethereum devnets. Recent revisions of EIP-8141 removed its P-256 verifier and added EIP-7851 as a requirement.
- __EIP-7851 cannot be undone__: An address that disables its ECDSA key cannot restore it. If its account code is lost or broken, so is the account. Wallets must make this clear before the change.
- __Mempool__: Frame transactions run account code during validation. EIP-8141's validation-prefix rules must apply unchanged. With a base fee of zero, a node's minimum tip is ETC's only spam price.
- __`EXPIRY_VERIFIER`__: Until the contract is deployed, a client that skips executing it would accept transactions that other clients reject.
- __Post-quantum capacity__: A leanSPHINCS transfer costs about 519,000 gas, so a block at the current gas limit holds about 15 (estimate posted in discussion #593). A higher gas limit raises that in proportion.
- __Header__: A client that reuses Ethereum's header code must reject every shape other than 16 items.

## Implementation

Adoption of the content of this ECIP requires a hard fork as it introduces changes that are not backward compatible.

- fukuii implements EIP-8141, with the secp256k1 and leanSPHINCS verifiers, and EIP-7851 for Ethereum's _Hegotá_ devnets, as of version 0.14.56. It passes the published hegota-devnet execution-spec fixtures for both. Its Ethereum Classic Fork 2 enables only EIP-7623 and EIP-7825, and no activation is scheduled.

No client implements this fork on Ethereum Classic. Before activation on Mordor, two clients should pass the execution-spec fixtures for these EIPs, filled with ETC parameters (base fee zero, no blobs, 16-item header, no access list), and agree on a shared devnet.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
