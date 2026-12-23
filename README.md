# NovaMiner 0.6.2 Beta · HiveOS

**English** · [Русский](README.ru.md) · [Install](#install-on-hiveos) · [GPU limits](COMPATIBILITY.md) · [Results by version](BENCHMARKS.md) · [Development log](DEVLOG.md#english)

[0.6.2 Beta downloads](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.2-beta) · [Verify the installer](SECURITY.md#signature--подпись) · [Upgrade from an earlier 0.6.2](HIVEOS.md#upgrade)

NovaMiner mines Pearl (PRL) with PearlHash on 1–16 compatible NVIDIA GPUs running HiveOS x86-64. Choose **PEARL**. Set clocks and power limits in HiveOS. With `hive`, the miner keeps your settings and selects a compute kernel for each GPU.

**The developer fee budget is 1% of each GPU’s active time, including switching.** The fee is mandatory. The `NovaMiner-dev` worker uses your pool server and port. HiveOS shows total GPU work including developer work. The percentage of rewards can differ from the time budget. [Recipient and fee rules](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.6.2-beta/DEVFEE.md)

| Beta models | Experimental |
|---|---|
| RTX 3060 12 GB, RTX 3070 8 GB, RTX 3070 Laptop 8 GB | Other compatible RTX 30, 40 and 50 GPUs |

The [RTX 3060, 3070 and 3070 Laptop table](BENCHMARKS-0.6.2.md) shows five clock and power configurations measured on an earlier revision of 0.6.2 Beta. Each used the same `hive` flight sheet setting. The public build changed the developer fee recipient. Your wallet and pool settings stay the same.

## Install on HiveOS

1. Use authorized hardware. If you have a local 0.6.2, [follow the upgrade steps first](HIVEOS.md#upgrade). Read the [license](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.6.2-beta/BETA.md) and [system requirements](SECURITY.md#requirements--требования). Keep your previous flight sheet and installer for rollback. [Verify the archive and signed checksums](SECURITY.md#signature--подпись).
2. Create a sheet for **PEARL** and your public wallet address. Select **Pool → Configure in miner** and **Miner → Custom → Setup Miner Config**.
3. Paste the following exact URL into **Installation URL**. Leave the installer compressed.

```text
https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.2-beta/novaminer062beta-0.6.2.tar.gz
```

| HiveOS field | Value |
|---|---|
| Miner name | `novaminer062beta` |
| Hash algorithm | `pearlhash` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | Replace `host:port` with one TCP endpoint from your pool |
| Pass | `x` |
| TLS | Off |
| Extra config arguments | `hive` |

**Mixed rigs.** The default selects all compatible GPUs, including experimental models. [Select one GPU](HIVEOS.md#gpu_buses) before applying the sheet. For [LuckyPool](HIVEOS.md#luckypool), check the port in the pool wizard.

4. Save the sheet. Stop the previous miner and wait for clock restoration. Apply the new sheet to one rig. Check the `NovaMiner-dev` recipient against the [fee terms](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.6.2-beta/DEVFEE.md). Stop on any mismatch. [First startup](HIVEOS.md#startup--запуск) can show `n/a` without a cache. Wait for positive rates on every selected card. Check temperatures and the worker at your pool.

## Upgrade and rollback

Already used a local 0.6.2 Beta? Save its exact installer and flight sheet. The same version label can identify different files. Before applying the new sheet, [check the cached archive and installation](HIVEOS.md#upgrade) against the new signed release. On a copy of the sheet, set both **Miner name and Installation URL** to the values above. Keep your wallet, pool and clocks. To roll back, stop the miner, wait for the previous clocks to return and resolve any pending recovery before applying the saved sheet. [Rollback guide](HIVEOS.md#rollback--откат)

[0.6.2 Beta release](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.2-beta) · [0.6.2 results · earlier revision](BENCHMARKS-0.6.2.md) · [0.6.1 archive](BENCHMARKS-0.6.1.md) · [Third-party notices](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.6.2-beta/COMPONENTS.md) · [Support](SECURITY.md#support)
