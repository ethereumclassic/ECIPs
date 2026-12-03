# ECIP-XXXX: Olympia Zero (Pinned Zero Base Fee)
```yaml
---
lang: en
ecip: TBD
title: EIP-1559 With a Pinned Zero Base Fee ("Olympia Zero")
status: Draft
type: Standards Track
category: Core
author: TBD
created: 2026-12-03
discussions-to: TBD
license: CC0-1.0
---
```

## Simple Summary

Turn on the EIP-1559 transaction type, the `baseFeePerGas` header field and the `BASEFEE` opcode on Ethereum Classic, with the base fee fixed at zero. Miners keep receiving the whole fee, exactly as today. Nothing is credited anywhere, so no vault has to exist yet. Whether ETC should have a non-zero base fee, how large, and where it goes, is left to a later fork.

## Abstract

This ECIP activates EIP-1559 and EIP-3198 on Ethereum Classic, as ECIP-1111 does, with one change: from the activation block, every header's `baseFeePerGas` is the constant `PINNED_BASE_FEE = 0`. It is not computed from the parent block, so it cannot drift upward on a busy block.

With a base fee of zero, the base-fee portion of every transaction is zero. The credit that ECIP-1111 sends to `SOVEREIGNTY_VAULT` therefore moves no value, and no vault address is required at activation. The miner receives the full effective gas price, which is the priority fee, so miner revenue per transaction is unchanged from today.

The fee policy (the floor, and whether base-fee revenue goes to the ECIP-1112 vault, to miners as in ECIP-1120, or elsewhere) is deferred. A later fork can switch on ECIP-1111's computation as a step change from zero, which ECIP-1111 already provides for. Meanwhile ETC gains the 1559 transaction format and the `BASEFEE` opcode that EIP-7702 and EIP-8141 (frame transactions) depend on, without taking a fee-market decision now.

## Motivation

Olympia bundles two different things.

- **A fee format:** the type-2 transaction, the `baseFeePerGas` header field and the `BASEFEE` opcode. Other upgrades depend on it, and it is not contested.
- **A fee policy:** a 1 gwei floor, a credit of base-fee revenue to a treasury contract, and governance of that contract. This is contested. ECIP-1111 and ECIP-1112 propose the treasury, ECIP-1120 proposes distributing base-fee revenue to miners, and some participants prefer no change.

Because they ship together, the dispute over the policy holds up the format. ECIP-1130 (Bastion) states "No fee-market change" and defers EIP-7702, in part because 7702 references the 1559 fee fields and `BASEFEE`.

At ETC's current load, the policy is almost entirely the floor. ECIP-1111's own measurement (August 2026) puts average gas utilization at 0.4427% with 76.3% of blocks empty. At that load a computed base fee would sit at its floor permanently. A floor of zero is therefore, in practice, the status quo price, now expressed in the 1559 format.

The format matters for what comes next. EIP-8141 frame transactions require EIP-1559 and are the planned route to post-quantum account protection on ETC. Shipping the format with no policy content lets that path proceed without waiting for the fee debate to settle.

There is precedent. BNB Chain activated EIP-1559 with a base fee fixed at zero under BEP-226 (status Enabled, created 2023-04-17). Its header field is required to be zero and "will not adjust based on network congestion".

## Specification

### Parameters

| Name | Value | Notes |
| --- | --- | --- |
| `FORK_BLOCK` | TBD | Activation by block number, as on every ETC fork. |
| `PINNED_BASE_FEE` | `0` | Fixed. Not a floor. |
| `ELASTICITY_MULTIPLIER` | `1` (proposed) | `2` is the alternative. See Rationale. |

### Rules

From `FORK_BLOCK` onward, EIP-1559 and EIP-3198 are active as specified, except as changed below.

1. **Base fee.** For every block with `number >= FORK_BLOCK`, including the fork block itself, the header field `baseFeePerGas` MUST equal `PINNED_BASE_FEE`. It MUST NOT be computed from the parent block: the EIP-1559 update formula is not applied, and in particular the increase rule's minimum delta of 1 wei does not apply. A block whose header carries any other value, or omits the field, is invalid. This rule applies identically when producing and when validating blocks.
2. **`BASEFEE` opcode.** Returns `PINNED_BASE_FEE`.
3. **Transaction validity.** As in EIP-1559 with a base fee of zero. A type-2 transaction requires `maxFeePerGas >= maxPriorityFeePerGas`. The condition `maxFeePerGas >= baseFeePerGas` holds for every transaction. Legacy (type 0) and access-list (type 1) transactions remain valid. The sender's balance check is unchanged from EIP-1559.
4. **Fee payment.** The effective gas price is `min(maxFeePerGas, maxPriorityFeePerGas)` for a type-2 transaction and `gasPrice` for a type 0 or type 1 transaction. All of it is priority fee. The block's coinbase receives `effectiveGasPrice × gasUsed` for each transaction, as today.
5. **No credit.** The base-fee portion of each transaction is `0 × gasUsed = 0`. Implementations MUST NOT require `SOVEREIGNTY_VAULT` (ECIP-1111) to be configured for this fork, and MUST NOT fail block production or validation because it is absent. Where an ECIP-1111 implementation is present, its credit step is a no-op while `baseFeePerGas == 0`.
6. **Gas limit.** With `ELASTICITY_MULTIPLIER = 1`, nothing changes at the fork block: the gas target equals the gas limit, and the existing gas-limit adjustment bound (parent gas limit ± parent/1024) applies unchanged. With `ELASTICITY_MULTIPLIER = 2`, the fork block's gas-limit check uses twice the parent's gas limit, as at EIP-1559's own fork block, and the gas target is half the gas limit. In either case the target has no effect on the fee, because the base fee is fixed.

### Relationship to ECIP-1111

This ECIP takes ECIP-1111's place at the fork where it activates. ECIP-1111's base-fee computation, `INITIAL_BASE_FEE`, `MIN_BASE_FEE` and the credit to `SOVEREIGNTY_VAULT` activate at a later fork, as a step change of the minimum base fee from zero (ECIP-1111, "Step Changes to the Minimum Base Fee": "A future hard fork that changes `MIN_BASE_FEE` applies the new value as an immediate step at the activation block").

At that later fork the parent's base fee is zero, so ECIP-1111's clamp `max(eip1559BaseFee(parent), MIN_BASE_FEE)` produces `MIN_BASE_FEE` on its first block. That fork's own specification governs; nothing here fixes its parameters.

## Rationale

### Why the base fee is pinned, not floored at zero

Setting ECIP-1111's `INITIAL_BASE_FEE` and `MIN_BASE_FEE` to zero does not keep the base fee at zero. EIP-1559's increase rule is `delta = max(parentBaseFee × (gasUsed − target) ÷ target ÷ 8, 1)`, so the first block above target lifts the base fee from 0 to 1 wei. From there it compounds by up to 12.5% per block for as long as blocks stay above target. ECIP-1111's clamp only stops it falling below the floor.

A non-zero base fee with no destination configured would have to be credited somewhere or destroyed, which is exactly the policy question this ECIP defers. Pinning removes the formula entirely, so there is nothing to decide.

### Why keep the header field at all

EIP-7702, EIP-8141 and standard 1559 tooling read `baseFeePerGas` and `BASEFEE`. A field present and equal to zero is what lets them run unchanged. BEP-226 took the same approach.

### Why a new Core ECIP

A Meta ECIP (ECIP-1121, ECIP-1130) lists the EIPs and ECIPs in a fork. This proposal changes the base-fee rule and removes the vault requirement, which are consensus changes, so it needs a Standards Track Core document that a Meta can then list.

It is written as a separate ECIP rather than an edit to ECIP-1111 so that ECIP-1111 stays intact as the specification for the later fork that turns on a floor. This ECIP changes when ECIP-1111's policy takes effect, not what that policy is.

### Elasticity multiplier

Under EIP-1559 the multiplier does two things: it doubles the gas limit once at the fork block, and it sets the gas target to the limit divided by the multiplier. With the base fee pinned, the target drives nothing, because it only feeds the base-fee update. The one effect left is the one-time increase in maximum block gas.

- **`1` (proposed).** No capacity change. Block capacity is its own decision with its own security analysis on a proof-of-work chain (state growth, uncle rate, propagation), and ECIP-1120 already proposes a different value (4, marked provisional). A fee-format ECIP that otherwise changes no economics should not double capacity as a side effect. It also matches fukuii's current ETC and Mordor configuration, which applies no one-time scaling at Olympia. The later floor fork can choose its own multiplier and apply it then.
- **`2` (alternative).** Keeps the London fork-block code path exactly as upstream implements it, so clients reusing upstream code change less. The cost is a one-time doubling of block capacity now.

### Frame transactions (EIP-8141)

EIP-8141 computes a frame transaction's required fee as `required_max_fee = max_gas × base_fee_per_gas + blob_gas × blob_base_fee`. With the base fee at zero and no blobs on ETC, `required_max_fee` is zero, so the whole fee budget is priority fee paid to the miner, and `GASPRICE` returns `max_priority_fee // max_gas`. Frame transactions work with no fee policy in place. When a later fork turns on a floor, they price it in the ordinary way.

### EIP-7702

Bastion defers EIP-7702 in part because it references EIP-1559 and `BASEFEE`. Once this ECIP is active, that dependency is met.

## Backwards Compatibility

This is a hard fork: the header gains `baseFeePerGas`, and nodes that have not upgraded reject blocks from `FORK_BLOCK` onward.

- **Existing transactions.** Type 0 and type 1 transactions stay valid, and their full `gasPrice` still goes to the miner.
- **Zero-price transactions.** Consensus-valid today and still valid. Whether a miner includes them stays a miner policy choice.
- **Wallets and tooling.** Reading `baseFeePerGas` returns 0, and `eth_feeHistory` reports zero base fees. A wallet that sets `maxFeePerGas` to twice the base fee plus the tip still produces valid transactions; the effective price is the tip.
- **Contracts.** `BASEFEE` returns 0. A contract that divides by `block.basefee` reverts, the same exposure BSC has carried since BEP-226.
- **Clients that implement ECIP-1111.** They need a pinned mode, and any check that halts when the vault address is unset must not fire for this fork. See Implementation.

## Test Cases

| # | Case | Expected |
| --- | --- | --- |
| 1 | Fork block; parent has no base fee | `baseFeePerGas = 0` |
| 2 | Parent base fee 0; `gasUsed` above target | `baseFeePerGas = 0` (not 1 wei) |
| 3 | Parent base fee 0; full block | `baseFeePerGas = 0` |
| 4 | Parent base fee 0; empty block | `baseFeePerGas = 0` |
| 5 | Header after fork with `baseFeePerGas = 1` | Block invalid |
| 6 | Header after fork without `baseFeePerGas` | Block invalid |
| 7 | Type-2 tx, `maxFeePerGas` 10 gwei, `maxPriorityFeePerGas` 2 gwei | Effective price 2 gwei; miner receives 2 gwei × gasUsed; sender pays 2 gwei × gasUsed |
| 8 | Legacy tx, `gasPrice` 1 gwei | Miner receives 1 gwei × gasUsed |
| 9 | `BASEFEE` executed | Pushes 0 |
| 10 | `SOVEREIGNTY_VAULT` unset | Block processes normally; only sender, coinbase and ommer balances change |
| 11 | Type-2 tx with `maxPriorityFeePerGas > maxFeePerGas` | Transaction invalid (unchanged EIP-1559 rule) |
| 12 | Fork block gas limit | Multiplier 1: within parent ± parent/1024. Multiplier 2: within 2 × parent ± (2 × parent)/1024 |

Case 2 is the one that separates a correct implementation from a floor of zero.

## Security Considerations

- **No new value flow.** Nothing is credited, burned or redistributed. A sender pays the priority fee and the miner receives it, as today.
- **Spam and denial of service.** Unchanged from today. With no base fee, the price of inclusion is set by miners' minimum gas price policy, as it is now. Pinning removes EIP-1559's congestion price signal, but at ETC's measured utilization a computed base fee would sit at its floor anyway.
- **Consensus split from a floor-at-zero implementation.** A client that floors at zero instead of pinning computes 1 wei on the first block above target and forks off. Test case 2 exists to catch this, and it should be in the shared test vectors before any testnet activation.
- **Halting on a missing vault.** A client that still enforces an ECIP-1111 vault-address check stops at the fork block. At least one current implementation does (see Implementation).
- **Later step change.** When/if a later fork raises the base fee from zero to a floor in one block, pending transactions with `maxFeePerGas` below the new floor become unincludable. That is ECIP-1111's accepted step-change property, and the later fork's concern.
- **Contracts dividing by `BASEFEE`.** They revert while the base fee is zero.

## Implementation

Activation blocks for Mordor and ETC mainnet are TBD. As with ECIP-1111, two independent client implementations should exist before this ECIP moves to Final.

### fukuii (checked against `staging` at `963ca12f`, 2026-12-03)

- **Base fee.** `BaseFeeCalculator` hardcodes the initial base fee at 1 gwei and has no pinned mode, so this ECIP needs one (for example a `pinned-base-fee` chain-config value that, when set, returns it unconditionally).
- **Floor placement.** The same calculator applies `base-fee-floor` only on the decrease branch; the increase branch uses `max(…, 1)` with no clamp. That is harmless while the fork-block value is at or above the floor, but it diverges from ECIP-1111's "clamp on every path" when a later fork raises the floor as a step change: a parent at 1 gwei with a new floor of 2 gwei would increase by the formula, not jump to 2 gwei. Worth fixing before any floor fork.
- **Vault check.** `BlockRewards.creditBaseFeeToTreasury` throws `OLYMPIA SAFETY: treasury address is zero` on ETC at Olympia before it looks at the base fee. Under this ECIP that check must be skipped when the base fee is pinned at zero.
- **Credit granularity.** The credit is applied once per block (`baseFee × gasUsed`), whereas ECIP-1111 requires a per-transaction credit. Inert at zero; relevant to the later floor fork.
- **Elasticity.** ETC and Mordor configure no one-time gas-limit scaling at Olympia, which already matches the proposed multiplier of 1.

### core-geth (checked 2026-12-03)

Checked against `etclabscore/core-geth` `master` at `4720ac33` (2026-11-08) 

**What exists today**

- **EIP-1559 and EIP-3198 are implemented and switchable per chain.** The core-geth chain config has `EIP1559FBlock` and `EIP3198FBlock`, the 1559 signer is selected from `GetEIP1559Transition`, and the jump table enables `BASEFEE` from `GetEIP3198Transition`. ETC (`config_classic.go`) and Mordor (`config_mordor.go`) set neither, so both are off.
- **One function decides the base fee.** `eip1559.CalcBaseFee` is upstream go-ethereum's: on the first 1559 block it returns `vars.InitialBaseFee` (1 gwei, a global constant), and after that it applies the formula, with `max(…, 1)` on the increase branch. There is no floor and no pinned mode. Every path that produces or checks a base fee calls it: header verification (`VerifyEIP1559Header`, used by the ethash engine), the miner, the chain maker, both transaction pools, fee history, GraphQL, the RPC API and the `t8n` tool.
- **The elasticity multiplier is global, as the earlier finding said.** Both configurator types return `vars.DefaultElasticityMultiplier` (2) through the global configurator, and `SetElasticityMultiplier` is a no-op. It cannot be set per chain today. The fork-block gas-limit doubling uses it in `VerifyEIP1559Header`, `miner/worker.go` and `core/chain_makers.go`.
- **No fee collector or treasury hook.** In `core/state_transition.go` the coinbase receives only the effective tip; the base-fee portion is simply not credited, which burns it. There is nothing that reads a vault address, so nothing would halt the chain at Zero's fork block.

**Minimum patch set for this ECIP**

1. **Activation.** Set `EIP1559FBlock` and `EIP3198FBlock` to `FORK_BLOCK` in the ETC and Mordor configs. The fields exist, so this is configuration only.
2. **Pinned base fee.** Add one transition (for example `ECIPxxxxFBlock`) to the core-geth chain config, with a getter and setter on the `ChainConfigurator` interface. The interface has three implementations (`coregeth`, `goethereum`, `genesisT`), so each needs the pair. Then add one early return at the top of `CalcBaseFee`: if the transition is active at `parent.Number + 1`, return 0. It must come before the `InitialBaseFee` branch, so the fork block is covered. Because every producer and validator path goes through `CalcBaseFee`, no caller changes.
3. **Elasticity.** With a multiplier of 2, nothing to do: the London path already doubles the gas limit at the fork block. With 1, the multiplier has to become a per-chain value: a field on the core-geth chain config and real implementations of `Get/SetElasticityMultiplier` in place of the global constant. The three call sites already read it through the interface, so they don't change.
4. **Tests.** Unit tests for test cases 1 to 4 and 12 against `CalcBaseFee` and `VerifyEIP1559Header` under a Mordor-shaped config.

Not verified: whether the `confp` config conversion and equivalence code needs changes for a new interface field, and the state-test and `t8n` fixtures.

**For the later floor fork.** Implementing ECIP-1111 in core-geth is more work than this ECIP: it needs a floor clamp in `CalcBaseFee`, a configurable initial base fee in place of the global constant, and a new per-transaction credit to the vault in `core/state_transition.go`, none of which exists in the repository.

### Other clients

Not checked. BNB Chain's client is a working reference for a pinned zero base fee under BEP-226.
