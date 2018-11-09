## Smart Contracts

Gas cost deduction from user accounts is coming soon. As of right now, tentatively, Wavelet has the gas cost at **1 PERL** per arbitrary WebAssembly instruction.

Gas costs are deterministic and are not set by the user, s.t. validators do not have any incentive for executing/evaluating smart contracts that meet certain specifications only.

Persistent storage, and sending transactions from smart contracts to arbitrary recipients is supported in the current version of Wavelet.

If you are interested in writing, testing, and deploying out smart contracts with Wavelet, currently we only have a Rust SDK available [here][smart-contract-rs].

The SDK is intentionally simple s.t. it is easy to port the SDK over to other languages. We are openly calling for contributions/community initiatives in kickstarting programming language ports of the Rust SDK.

[smart-contract-rs]: https://github.com/perlin-network/smart-contract-rs