---
lang: en
ecip: "?"
title: Fork 1 EVM and Protocol Upgrades
author: Cody Burns (@realcodywburns), Diego López León (@diega), Istora Mandiri (@IstoraMandiri), 
status: Draft
type: Meta
created: 2026-12-09
discussions-to: https://github.com/orgs/ethereumclassic/discussions/593
license: CC0-1.0
---

## Simple Summary

Enable the EIP-1559 transaction format with the base fee fixed at zero, EIP-7702, EIP-6780, EIP-5656 and EIP-1153 on the Ethereum Classic network, in a hard-fork code-named _Wasp_ (proposed). This prepares existing addresses for post-quantum account code and lets developers compile with current Solidity defaults.

## Abstract

Add a small set of protocol changes introduced in the Ethereum Foundation (ETH) network via the _London_ (Aug 2021), _Cancun_ (Mar 2024) and _Prague_ (May 2025) network upgrades. This fork has two goals: to prepare Ethereum Classic accounts for threats to its current signature scheme, and to let developers compile with current Solidity defaults. The proposed changes for this Ethereum Classic upgrade are:

| EIP | Description | Status |
| --- | --- | --- |
| 1153 | Transient storage opcodes | Include |
| 5656 | `MCOPY` - memory copying instruction | Include |
| 6780 | `SELFDESTRUCT` only in same transaction | Include |
| 1559 | Fee market change | Include, with the base fee fixed at zero (ECIP-TBD, Zero Base Fee) |
| 7702 | Set code for an EOA | Include |

The Zero Base Fee ECIP (ECIP-TBD) is a Standards Track Core ECIP listed by this document. It specifies how EIP-1559 applies on Ethereum Classic.

This document proposes the following blocks at which to implement these changes in the Ethereum Classic networks:

- `TBD` on Mordor testnet
- `TBD` on Ethereum Classic mainnet

For more information on the opcodes, precompiles and their respective EIPs and implementations, please see the _Specification_ section of this document.

## EIP Summaries and expected action

### Included

- EIP-1153 "Transient storage opcodes": Adds `TLOAD` (`0x5C`) and `TSTORE` (`0x5D`), a per-transaction key/value store discarded at the end of the transaction.
- EIP-5656 "MCOPY opcode": Adds `MCOPY` (`0x5E`), a memory-to-memory copy instruction.
- EIP-6780 "SELFDESTRUCT only in same transaction": `SELFDESTRUCT` (`0xFF`) deletes account, storage and code only when the contract was created in the same transaction; otherwise it only transfers the balance.
- EIP-1559 "Fee market change": Adds transaction type 2 and the header field `baseFeePerGas`.
  - The base fee is fixed at zero, nothing is burned, the elasticity multiplier is 1, and the header has 16 items, as specified by the Zero Base Fee ECIP.
- EIP-7702 "Set code for an EOA": Adds transaction type 4, which lets an existing address delegate to contract code.
  - Requires EIP-1559, which this fork activates through the Zero Base Fee ECIP.

From this fork, the valid transaction types are 0, 1, 2 and 4.

### Omitted (not applicable to ETC)

The following EIPs from the source upgrades assume Proof-of-Stake, the Beacon Chain or blob data availability, none of which ETC has adopted, and are therefore omitted:

- From _Shanghai_: EIP-4895 (Beacon chain withdrawals).
- From _Cancun_: EIP-4788 (Beacon block root in the EVM), EIP-4844 (Shard Blob Transactions), EIP-7516 (BLOBBASEFEE).
- From _Prague_: EIP-6110, EIP-7002, EIP-7251, EIP-7549, EIP-7685, EIP-7691, EIP-7840.
- From _Osaka_: EIP-7594, EIP-7892, EIP-7918.

### Deferred

- EIP-2537, EIP-7823, EIP-7883, EIP-7939 and EIP-7951: EVM alignment with Ethereum. Post-quantum accounts do not need them, and current compilers do not emit them on their own, so they are proposed for a later fork. Until EIP-7823 and EIP-7883 are enabled, `MODEXP` keeps its current pricing.
- EIP-3198 "BASEFEE opcode": Deferred until Ethereum Classic decides what its base fee means. Neither EIP-7702 nor EIP-8141 uses the opcode. Deferring it means no contract comes to rely on a base fee of zero. Until it is enabled, `0x48` remains an invalid opcode, so a contract that reads `block.basefee` reverts. This includes ERC-4337 EntryPoint contracts.
- EIP-7623 "Increase calldata cost" and EIP-7825 "Transaction gas limit cap": required by EIP-8141, and proposed with it in a following fork.
- EIP-2935 "Serve historical block hashes from state": ETC has not committed to a stateless transition.
- EIP-7934 "RLP execution block size limit": ETC blocks are far below the limit.
- EIP-7935 "Default gas limit to 60M": advisory only; on ETC, miners set the gas limit.
- EIP-7910 "eth_config JSON-RPC method": an RPC method, not a consensus change.

## Motivation

This fork is kept to what post-quantum accounts require, plus two opcodes that current compilers and libraries already use. A smaller fork leaves less to review and test, and leaves time for the post-quantum work in the following fork. Other EVM alignment changes follow in a later fork.

EIP-7702 lets an existing address use account code without moving its assets, for batched calls, sponsored transactions and smart-account features. It is also the path by which an existing address can later use post-quantum account code, and, with EIP-7851 in the following fork, retire its ECDSA key.

EIP-5656 is included because Solidity 0.8.25 and later emits `MCOPY` on its own when it encodes or decodes byte arrays in memory, for any target from cancun on. Without it, developers must pin the compiler to the shanghai target, and a contract compiled with current defaults fails with an invalid opcode.

EIP-1153 is included because Solidity has supported transient state variables since 0.8.28, and current library contracts use `TLOAD` and `TSTORE`. EIP-8151, if adopted in a following fork, would require it.

Together they let developers compile for the cancun target. Hardhat and Foundry offer EIP-7702 only under the prague setting, which also enables both opcodes, so local tests match the network more closely.

EIP-1559 is included in its transaction format only, with the base fee fixed at zero. EIP-7702, and frame transactions (EIP-8141) in a following fork, require that format. Fixing the base fee at zero adopts the format without changing how fees are paid.

## Specification

Technical specifications for each EIP can be found at those documents respectively:

- [EIP-1153](https://eips.ethereum.org/EIPS/eip-1153): Transient storage opcodes
- [EIP-5656](https://eips.ethereum.org/EIPS/eip-5656): MCOPY - Memory copying instruction
- [EIP-6780](https://eips.ethereum.org/EIPS/eip-6780): SELFDESTRUCT only in same transaction
- [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559): Fee market change, as modified by the Zero Base Fee ECIP (ECIP-TBD)
- [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702): Set code for an EOA

## Rationale

__Interoperability__: Maintaining interoperable behavior between Ethereum clients reduces friction for developers and end-users across the participating chains (e.g., ETH and ETC, Sepolia and Mordor).

__Immutability__: EIP-6780 and EIP-7702 change the behavior of existing contracts and addresses, as described under Security Considerations.

__Monetary policy__: _Mystique_ ([ECIP-1104](https://ecips.ethereumclassic.org/ECIPs/ecip-1104)) omitted EIP-1559 because a burned base fee conflicts with [ECIP-1017](https://ecips.ethereumclassic.org/ECIPs/ecip-1017). With the base fee fixed at zero, nothing is burned and miners receive the whole fee, so ECIP-1017 is unaffected.

__Block capacity unchanged__: The elasticity multiplier is 1, so the gas limit is not doubled at the fork.

## Security Considerations

- __EIP-7702 and `tx.origin`__: After EIP-7702, an address with a key can run code, so `tx.origin == msg.sender` no longer proves that the caller has no code. A survey posted in discussion #593 found the check in 123 of about 38,000 distinct bytecodes on ETC, and in 75 of 5,728 verified contracts from 28 projects; none of the checks read guards a withdrawal. The projects should be named here and contacted before this ECIP leaves Draft.
- __EIP-7702 delegation__: A signed authorization hands an address's behavior to the delegated code. Wallets must show what is being authorized. Ethereum has carried this exposure since _Prague_.
- __EIP-6780__: Contracts that rely on redeploying at the same address after `SELFDESTRUCT` stop working, as on Ethereum since _Cancun_.

## Implementation

Adoption of the content of this ECIP requires a hard fork as it introduces changes that are not backward compatible.

- fukuii implements every included EIP in its Ethereum Classic Fork 1, by block number, as of version 0.14.56. That Fork 1 also enables `BASEFEE` and the EIPs this document defers, which would move to a later fork. No activation is scheduled.

A second client implementation is required before activation on Mordor.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
