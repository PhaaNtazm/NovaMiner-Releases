**[Download NovaMiner 0.7.1 Beta · 0% developer fee](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.7.1-beta)**

GitHub still labels 0.5.7 (1% developer fee) as **Latest** because the newer betas are pre-releases.

# NovaMiner 0.7.1 Beta · Pearl V3 · NVIDIA

[Русский](README.ru.md) · [GPUs](COMPATIBILITY.md#english) · [Benchmarks](BENCHMARKS.md#english) · [Terms](LICENSE.md#english)

[Linux x86-64](LINUX.md#english) · [HiveOS Custom Miner](HIVEOS.md#install) · **0% developer fee**. Pool fees are separate.

**Upgrading from 0.7.0?** NovaMiner picks the kernel automatically. Keep your clocks, pool and GPU selection.

The **RTX 3060 12 GB and RTX 3070 Laptop 8 GB** use a new data preparation step. On the **RTX 5090 32 GB**, NovaMiner starts preparing the next batch of work sooner. Other GPUs, including the desktop 3070, 4070, 4090 and 5070 Ti, keep the same kernel as in 0.7.0.

The [results by GPU](BENCHMARKS.md#english) are for individual test builds. [Development log](DEVLOG.md#english) · [Fees by version](DEVFEE.md#english).

**HiveOS.** Back up the working installation and duplicate your flight sheet. If the URL contains `/download/hiveos/`, change `0.7.0` to `0.7.1` in the filename. Keep `novaminer` and your settings. [Check the cache and running version, or roll back](HIVEOS.md#upgrade).

## Get started

[Choose a GitHub release asset](PACKAGE.md#assets) · [Check the signature](SECURITY.md#verification)

Before installing, match the archive’s SHA-256 against the signed list and check the [GPU requirements](COMPATIBILITY.md#english). If no signed release is available, keep your current version.

- **[HiveOS Custom Miner](HIVEOS.md#install).** Copy **Miner name** and **Installation URL** from the [HiveOS fields for your chosen release](HIVEOS.md#fields). Select your own PEARL wallet. Enter the pool address as `host:port` in Custom. [Installation URL](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.1.tar.gz).
- **[Linux x86-64](LINUX.md#install-and-upgrade).** Extract `NovaMiner-0.7.1-beta-linux-x86_64.tar.gz` into a separate empty directory. [Select GPUs by UUID](LINUX.md#gpu) and [enter four values](LINUX.md#first-run) at the terminal. Linux expects `stratum+tcp://host:port`.

Use a Pearl V3 pool that supports plain TCP. The connection is unencrypted, so use a trusted network.

## Upgrading from 0.6.3 Beta

Keep the old sheet and verified installation for [rollback](HIVEOS.md#rollback). When [upgrading from 0.6.3](HIVEOS.md#upgrade), edit a copy and replace both **Miner name** and **Installation URL**. Check your clocks in HiveOS. Keep the pool, worker name and the full bus list in order. Clearing Extra can start all visible NVIDIA GPUs.

## Your GPU results

If your card is missing from the table, I’d particularly appreciate a result from you. Please include the GPU model, NovaMiner version, TH/s and board power in watts. If you have the clocks, offsets and power limit handy, they make it easier to compare your result with the [benchmarks](BENCHMARKS.md#english).

**[Share a result on GitHub](https://github.com/PhaaNtazm/NovaMiner-Releases/discussions/categories/show-and-tell)** or reply on [Bitcointalk](https://bitcointalk.org/index.php?topic=5603957.0) or the [HiveOS forum](https://hiveon.com/forum/t/novaminer-for-mining-pearl-on-nvidia-gpus-in-hiveos/89949). One post is enough.

[Report a bug](https://github.com/PhaaNtazm/NovaMiner-Releases/issues). Please leave out wallets, worker names, passwords, configuration files and full logs.

[Third-party notices](THIRD_PARTY_NOTICES.md)
