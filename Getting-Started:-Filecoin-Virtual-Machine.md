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

## Use Cases Exploration
