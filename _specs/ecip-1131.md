---
lang: en
ecip: 1131
title: Zero Base Fee
author: Cody Burns (@realcodywburns), Diego López León (@diega),Istora Mandiri (@IstoraMandiri), 
status: Draft
type: Standards Track
category: Core
created: 2026-12-03
discussions-to: https://github.com/orgs/ethereumclassic/discussions/593
license: CC0-1.0
---

## Simple Summary

Enable the EIP-1559 transaction format and the `baseFeePerGas` header field on the Ethereum Classic network, with the base fee fixed at zero in every block, so that the network can adopt Ethereum upgrades that depend on that format without changing how fees are paid.

## Abstract

This ECIP activates [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559) on Ethereum Classic with one change: from the activation block, the header field `baseFeePerGas` of every block is the constant `0`. It is not computed from the parent block and cannot rise.

With a base fee of zero, the base-fee portion of every transaction is zero, nothing is burned, and the miner receives the whole effective gas price, as today. The elasticity multiplier is `1`, so block capacity does not change. The header gains exactly one field, and the header fields and block-body withdrawals Ethereum added after the Merge remain invalid on Ethereum Classic.

This ECIP specifies the fee format only. The activation block is set by the Meta ECIP that lists it.

## Motivation

The upgrades proposed for Ethereum Classic in discussion #593 depend on the EIP-1559 format, not on any fee level:

- [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702) (Set code for an EOA) is a typed transaction that carries the EIP-1559 fee fields.
- [EIP-8141](https://eips.ethereum.org/EIPS/eip-8141) (Frame transaction), the proposed route to post-quantum account protection, requires EIP-1559 and reads the base fee from the header.
- Wallets, libraries and clients shared with Ethereum already expect the type-2 transaction and the `baseFeePerGas` field.

Neither EIP-7702 nor EIP-8141 uses the `BASEFEE` opcode ([EIP-3198](https://eips.ethereum.org/EIPS/eip-3198)). Whether that opcode is enabled is decided by the Meta ECIP that lists this one (see Rationale).

[ECIP-1104](https://ecips.ethereumclassic.org/ECIPs/ecip-1104) (_Mystique_) omitted EIP-1559 because a burned base fee conflicts with the monetary policy of [ECIP-1017](https://ecips.ethereumclassic.org/ECIPs/ecip-1017). A base fee fixed at zero burns nothing, so the format can be adopted without that conflict. BNB Chain took the same approach in BEP-226 (base fee fixed at zero, "will not adjust based on network congestion").

## Specification

### Parameters

| Name | Value |
| --- | --- |
| `FORK_BLOCK` | Set by the Meta ECIP that lists this ECIP |
| `PINNED_BASE_FEE` | `0` |
| `ELASTICITY_MULTIPLIER` | `1` |

The fork is active in a block when `block.number >= FORK_BLOCK`. Every rule is evaluated against the block's own number. `FORK_BLOCK` enters the [EIP-2124](https://eips.ethereum.org/EIPS/eip-2124) fork identifier as a block entry; no placeholder value for an unscheduled fork is advertised as `next`.

### Rules

From `FORK_BLOCK`, EIP-1559 is active as specified, except as follows.

1. **Base fee.** The header field `baseFeePerGas` MUST equal `PINNED_BASE_FEE` in every block, including the first. It is not computed from the parent: the EIP-1559 update formula, including its minimum increase of 1 wei, is not applied. A block whose header carries any other value, or omits the field, is invalid.
2. **Transaction types.** Type 2 (EIP-1559) transactions become valid. A type-2 transaction requires `maxFeePerGas >= maxPriorityFeePerGas`. Type 0 and type 1 transactions remain valid. This ECIP does not enable type 3 ([EIP-4844](https://eips.ethereum.org/EIPS/eip-4844)) or type 4 (EIP-7702).
3. **Fee payment.** The effective gas price is `min(maxFeePerGas, maxPriorityFeePerGas)` for a type-2 transaction and `gasPrice` for type 0 and type 1. The block's coinbase receives `effectiveGasPrice × gasUsed` for each transaction. Nothing is burned, and no other account is credited or touched on account of the fee.
4. **Gas limit.** The gas target equals the gas limit. Every block, the first included, satisfies the existing rule against its parent: `|gasLimit − parent.gasLimit| < floor(parent.gasLimit / 1024)` and `gasLimit >= 5000`. The gas limit is not doubled at `FORK_BLOCK`.
5. **Header.** A header is the RLP list of the 15 existing fields followed by `baseFeePerGas`, 16 items in all. A header carrying `withdrawalsRoot` ([EIP-4895](https://eips.ethereum.org/EIPS/eip-4895)), `blobGasUsed`, `excessBlobGas` (EIP-4844), `parentBeaconBlockRoot` ([EIP-4788](https://eips.ethereum.org/EIPS/eip-4788)) or `requestsHash` ([EIP-7685](https://eips.ethereum.org/EIPS/eip-7685)) is invalid. Before `FORK_BLOCK`, a header MUST NOT carry `baseFeePerGas`.
6. **Block body.** A block remains `[header, transactions, ommers]`. A block with a withdrawals list, empty or not, is invalid.
7. **Ommers.** An ommer header is validated under the rules of its own block number. Ommer rewards are unchanged.
8. **Genesis.** Where `FORK_BLOCK` is 0, the genesis header carries `baseFeePerGas = 0`.

`baseFeePerGas = 0` is encoded as the RLP empty string `0x80`.

Where EIP-3198 is active, `BASEFEE` (`0x48`) returns the block's `baseFeePerGas`, which is 0. This ECIP does not itself activate EIP-3198.

## Rationale

__Pinned, not floored__: Setting EIP-1559's initial base fee to zero does not keep it at zero. The increase rule has a minimum step of 1 wei, so the first block above target raises the base fee to 1 wei, and it then grows by up to 12.5% per block. A non-zero base fee must be burned or paid somewhere, which is a monetary decision this ECIP does not make. Fixing the value removes the formula and the decision.

__Elasticity of one__: With the base fee fixed, the gas target drives nothing. The only remaining effect of EIP-1559's multiplier of 2 would be a one-time doubling of block capacity, which on a proof-of-work chain has its own state-growth, uncle-rate and propagation questions. Block capacity stays the miners' existing per-block vote.

__One header field__: Ethereum's later header fields belong to proof-of-stake and blob data availability, neither of which Ethereum Classic has. A client that shares code with Ethereum may accept those header shapes, and credit withdrawals, wherever the EIP-1559 field is allowed, which would let a miner create coins and split the network. Rules 5 and 6 state the boundary.

__`BASEFEE` left to the Meta ECIP__: The opcode is a separate EIP. The Fork 1 Meta ECIP defers it until Ethereum Classic decides what its base fee means, so that contracts do not come to rely on a value of zero. This ECIP works whether or not the opcode is enabled.

__Block-number activation__: Every Ethereum Classic fork has activated by block number. Timestamp activation ([EIP-6122](https://eips.ethereum.org/EIPS/eip-6122)) was discussed in #593 and is not adopted here.

__Interoperability__: Frame transactions work unchanged with a base fee of zero: EIP-8141's `required_max_fee` is zero, and the whole fee budget is priority fee paid to the miner.

## Backwards Compatibility

This ECIP requires a hard fork: the header gains a field, and nodes that have not upgraded reject blocks from `FORK_BLOCK`.

- Type 0 and type 1 transactions remain valid, and their full `gasPrice` still goes to the miner.
- Wallets and RPC methods report a base fee of 0. A wallet that sets `maxFeePerGas` from the base fee and a tip still produces valid transactions, at the price of the tip.
- Transactions with a gas price of zero remain consensus-valid. Including them remains miner policy.
- If EIP-3198 is active, a contract that divides by `block.basefee` reverts.

## Test Cases

1. First block of the fork, parent without a base fee: `baseFeePerGas = 0`, header valid.
2. Parent base fee 0, gas limit 8,000,000, parent `gasUsed` 6,000,000: `baseFeePerGas = 0`, not 1 wei. A client that floors the base fee at zero and keeps EIP-1559's multiplier of 2 computes 1 wei and fails this case.
3. Parent base fee 0, full parent block: `baseFeePerGas = 0`.
4. Header after the fork with `baseFeePerGas = 1`, or without the field: block invalid.
5. Header before the fork with `baseFeePerGas = 0`: block invalid.
6. Type-2 transaction, `maxFeePerGas` 10 gwei, `maxPriorityFeePerGas` 2 gwei, 21,000 gas: the miner receives 2 gwei × 21,000, and the sender pays the same.
7. Type-0 transaction, `gasPrice` 1 gwei, 21,000 gas: the miner receives 1 gwei × 21,000.
8. A block with transactions under the fork: no account other than senders and the coinbase changes.
9. Type-2 transaction with `maxPriorityFeePerGas > maxFeePerGas`: invalid.
10. Type-2 transaction before the fork: invalid.
11. First block of the fork, parent gas limit 8,000,000: valid from 7,992,189 to 8,007,811; 16,000,000 invalid.
12. A 17-, 20- or 21-item header at or after the fork: invalid.
13. A 16-item header with a withdrawals list in the body: invalid.
14. Fork active at genesis: the genesis header has 16 items with `baseFeePerGas = 0`; a genesis declaring another value is refused.

## Security Considerations

- __No new value flow__: Nothing is burned, credited or redistributed.
- __Spam pricing__: Unchanged. The price of inclusion is set by miners' minimum gas price, as today.
- __Floor-at-zero implementations__: A client that floors the base fee instead of pinning it computes 1 wei on the first block above target and leaves consensus (test case 2).
- __Post-merge header shapes__: A client that accepts Ethereum's later header shapes or credits withdrawals can be made to fork off by a single block (test cases 12 and 13).

## Implementation

Adoption of the content of this ECIP requires a hard fork as it introduces changes that are not backward compatible.

- fukuii implements this ECIP, with the test cases above, on pre-release builds. It is scheduled on no public network, and was run on a two-node fukuii devnet on 2026-12-05.

A second client implementation is required before activation on Mordor.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
