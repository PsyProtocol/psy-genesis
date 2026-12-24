# psy-genesis

Canonical, minimal single source of truth shared across all Psy Protocol repositories.

## Files

- `config.json` — Human-maintained per-network configuration (`localhost`, `testnet`, `mainnet`): RPC endpoints, tree heights, fees, L1 governance (`l1.timelock`, per-chain `safe`, `proposer`, real mainnet `usdt`/`weth` addresses), and L2 genesis parameters (`genesis.protocol_config.asset_registry`, `genesis.protocol_config.multisig`, `validators`, `faucet.enabled`).
- `circuits.json` — Machine-generated protocol artifact manifest: `signatures`, `privacy` fingerprints, `compiler_artifact` provenance, `precompiles` index, and per-network `multisig`, `end_cap`, `cached_circuit_library`, `cached_common_data`, `bridge` fingerprints, and `faucet_sd_key`.
- `abi/` — The 7 standard ABI 2.0.0 JSON files for the genesis precompiled contracts (`PsyTokenContract.json`, `ProtocolConfig.json`, `PsyDepositTreeContract.json`, `PsyWithdrawalTreeContract.json`, `USDTTokenContract.json`, `PsyFaucetContract.json`, `ETHTokenContract.json`).
- `genesis_contracts.json` — Zstd-compressed compiled bytecode bundle for the 7 genesis precompiled contracts.
- `token.json` — Standalone deployable token contract artifact (used by JTMB/benchmarks).
- `history/contract_sets.json` — Per-network system contract sets that ran before the set in `circuits.json#precompiles`, each with the checkpoint range it covers, its ABI files under `history/`, and the contract leaf hashes read back from the chain.

## Asset registry and contract sets

`genesis.protocol_config.asset_registry` is the value written at genesis or by an in-place upgrade. It is not the current registry: governance can designate ETH later, so clients read the registry from ProtocolConfig state at the checkpoint they use. `eth` is null when ETH is not preinstalled. `disabled` is a contract ID that can never become an asset; on testnet that is 6, a user contract.

A network without an entry in `history/contract_sets.json` has always run the `circuits.json` set. An open last entry (`last_checkpoint_id: null`) means the network still runs that historical set. When an in-place upgrade height H is fixed, set `last_checkpoint_id` to H - 1; the `circuits.json` set applies from H. Checkpoints before the first entry have no verified set and must not be decoded with a later one. The testnet entry starts at 411171, where the previous upgrade replaced the contracts. Never edit an ABI under `history/`.
