# psy-genesis

Canonical, minimal single source of truth shared across all Psy Protocol repositories.

## Files

- `config.json` — Human-maintained per-network configuration (`localhost`, `testnet`, `mainnet`): RPC endpoints, tree heights, fees, L1 governance (`l1.timelock`, per-chain `safe`, `proposer`, real mainnet `usdt`/`weth` addresses), and L2 genesis parameters (`genesis.protocol_config.multisig`, `validators`, `faucet.enabled`).
- `circuits.json` — Machine-generated protocol artifact manifest: `signatures`, `privacy` fingerprints, `compiler_artifact` provenance, `precompiles` index, and per-network `multisig`, `end_cap`, `cached_circuit_library`, `cached_common_data`, `bridge` fingerprints, and `faucet_sd_key`.
- `abi/` — The 7 standard ABI 2.0.0 JSON files for the genesis precompiled contracts (`PsyTokenContract.json`, `ProtocolConfig.json`, `PsyDepositTreeContract.json`, `PsyWithdrawalTreeContract.json`, `USDTTokenContract.json`, `PsyFaucetContract.json`, `ETHTokenContract.json`).
- `genesis_contracts.json` — Zstd-compressed compiled bytecode bundle for the 7 genesis precompiled contracts.
- `token.json` — Standalone deployable token contract artifact (used by JTMB/benchmarks).
