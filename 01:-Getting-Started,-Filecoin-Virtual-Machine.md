## Quicklinks
- Website: https://fvm.filecoin.io/
- Specs:  https://github.com/filecoin-project/fvm-specs
- VM Discussion Thread: https://github.com/filecoin-project/FIPs/discussions/244
- ref-fvm: https://github.com/filecoin-project/ref-fvm

## Introduction

The FVM is a revision of the Filecoin VM subsystem to enable the deployment of user-defined actors to the network, consider it complimentary to the current [system actors](https://spec.filecoin.io/#section-systems.filecoin_vm.sysactors) based programmability. 

The base feature requirements for the FVM as detailed on this [introduction](https://github.com/filecoin-project/fvm-specs/blob/main/00-introduction.md) doc are: 

* Must support multiple VM runtimes, making it possible to deploy EVM bytecode (contracts likely written in Solidity) with full execution parity in 95% of cases, as well as contracts written natively and specifically for Filecoin.
* Must enable interfacing seamlessly with built-in system actors.
* Must support calls across contracts targeting different VM runtimes.
* Must support synchronous calls, and should eventually support asynchronous calls.
* Must be simple, approachable, and enjoyable to program for.

## Specification Overview

The FVM is s a WASM-based polyglot execution environment for IPLD data. It is designed to support native Filecoin actors written in languages that compile to WASM, as well as smart contracts written for foreign runtimes including the Ethereum Virtual Machine (EVM), Secure EcmaScript (SES), and eBPF environments.

* **Reference Implementation:** The [reference FVM](https://github.com/filecoin-project/ref-fvm) and SDK are written in Rust. Comunity grants available for other implementations development. 
* **EVM Compatibility:** FVM supports contracts written in Solidity, Vyper, and Yul. Developer tooling availability for developers include Remix, Truffle, Hardhat, OpenZeppelin SDK and more. FVM will also support multiple foreign runtimes. 

## Use Cases Exploration

FVM actors will enable development of solutions across multiple vertical like consumer storage, developer tools, and decentralized computation.

* **Consumer Solutions:** This will include sector based services like insurance protocols, storage derivatives, perpetual storage, and new storage market primitives. 
* **Developer Tools:** The use of programmable actors will enable development of L2 networks, workers replications, staking protocols, repair workers and more. 
* **Decentralized Computation:** With FVM actors compute for distributed data will be pushed to the edges and coordinating its execution will be a new to distribute data at lower costs, higher availability and geographical distribution. 

## 2022 Roadmap

### Milestone 0: Launching Lotus canaries with FVM support (Jan 2022)
The reference FVM implementation will be integrated into a fork of Lotus (the Filecoin reference client). A fleet of canary nodes will be launched on mainnet, running WASM-compiled built-in actors on the FVM. The canaries will be monitored for consensus faults and to gather telemetry. This milestone is a testing milestone that's critical to collect raw execution data to feed into the overhaul of the gas model, in preparation for user-programmability. It implies no network upgrade.

### Milestone 1: Introduction of non-programmable WASM-based FVM (Mar 2022)
Mainnet will atomically switch from the current built-in VMs to the WASM-based reference FVM. A new gas model will be activated that accounts for actual WASM execution costs. Only built-in actors will be supported at this time. This milestone requires a network upgrade.

### Milestone 2: Ability to deploy user actors and EVM contracts to mainnet (Jun 2022)
The FVM will become user-programmable for the first time. Developers will be able to deploy custom code to the Filecoin mainnet through native actors and EVM contracts. SDKs, tutorials, and other developer materials will be generally available. This milestone requires a network upgrade.

### Milestone 3+: Incremental protocol refactors to enhance programmability (2022)
A series of incremental protocol upgrades to move system functionality from privileged space to user space. The result will be a lighter and less opinionated base Filecoin protocol, where storage markets, deal-making, incentives, etc. are extensible, modular, and highly customizable through user-deployed actors. Enhanced programmability features such as user-provided cron, async call patterns, and more will start to be developed at this stage.

