# Project credits

GeroWallet's browser check and the older Gero Prover app use the ownership
proof circuit and public parameters from Midgard Labs' [proof-tool][proof]. Its
[credits][credits] acknowledge Charles Hoskinson and the contributors to
[proof-zk-recovery][recovery] for the earlier proof system and Cardano
integration.

The browser check uses proof-tool's WebAssembly workers to generate and
verify the proof on your CPU. On supported devices, multiple workers run
in parallel. The browser check needs no desktop app.

The older desktop app uses Consensys gnark and gnark-crypto with proof-tool's
circuit patches. Its CUDA support builds on the Midnight Foundation's
midnight-zk backend, Midnight Mobile's table cache, and Supranational's blst
and sppark. Binary releases include third-party license texts and notices.

[proof]: https://github.com/Anastasia-Labs/proof-tool/tree/b73a225fa0e1f717182709be02c7573edd87bcfa
[credits]: https://github.com/Anastasia-Labs/proof-tool/blob/b73a225fa0e1f717182709be02c7573edd87bcfa/docs/README.md#credit
[recovery]: https://github.com/CharlesHoskinson/proof-zk-recovery
