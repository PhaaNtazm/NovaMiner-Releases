# NovaMiner 0.7.0 Beta for Pearl V3 on NVIDIA GPUs

[Русский](README.ru.md) · [GPUs](COMPATIBILITY.md#english) · [Benchmarks](BENCHMARKS.md#english) · [Terms](LICENSE.md#english)

You can now [run NovaMiner directly on Linux x86-64](LINUX.md#english) or [use HiveOS Custom Miner](HIVEOS.md#install). The **developer fee is 0%**. Pool fees are separate.

You set the clocks. NovaMiner picks a kernel for each GPU model and checks it before mining starts. You don’t need to run calibration separately.

In pool tests across **0.7.0 builds**, we kept each card at the same clocks and measured **87.04 → 88.12 TH/s** on the RTX 3070, **144.83 → 148.13** on the 4070 Ti and **216.79 → 217.75** on the 5070 Ti. [Builds, settings and board power for nine GPUs](BENCHMARKS.md#english) · [What changed](DEVLOG.md#english) · [Fees by version](DEVFEE.md#english).

## Get started

[Choose a GitHub release asset](PACKAGE.md#assets) · [Check the signature](SECURITY.md#verification)

Before installing, match the archive’s SHA-256 against the signed list and check the [GPU requirements](COMPATIBILITY.md#english). If no signed release is available, keep your current version.

- **[HiveOS Custom Miner](HIVEOS.md#install).** Copy **Miner name** and **Installation URL** from the [HiveOS fields for your chosen release](HIVEOS.md#fields). Select your own PEARL wallet. Enter the pool address as `host:port` in Custom. [Installation URL](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.0.tar.gz) · For future updates on this link, change only `0.7.0` in the filename.
- **[Linux x86-64](LINUX.md#install-and-upgrade).** Extract `NovaMiner-0.7.0-beta-linux-x86_64.tar.gz` into a separate empty directory. [Select GPUs by UUID](LINUX.md#gpu) and [enter four values](LINUX.md#first-run) at the terminal. Linux expects `stratum+tcp://host:port`.

Use a Pearl V3 pool that supports plain TCP. The connection is unencrypted, so use a trusted network.

## Upgrading from 0.6.3 Beta

Keep the old sheet and verified installation for [rollback](HIVEOS.md#rollback). When [upgrading from 0.6.3](HIVEOS.md#upgrade), edit a copy and replace both **Miner name** and **Installation URL**. Check your clocks in HiveOS. Keep the pool, worker name and the full bus list in order. Clearing Extra can start all visible NVIDIA GPUs.

## Your GPU results

If your card is missing from the table, I’d particularly appreciate a result from you. Please include the GPU model, NovaMiner version, TH/s and board power in watts. If you have the clocks, offsets and power limit handy, they make it easier to compare your result with the [benchmarks](BENCHMARKS.md#english).

**[Share a result on GitHub](https://github.com/PhaaNtazm/NovaMiner-Releases/discussions/categories/show-and-tell)** or reply on [Bitcointalk](https://bitcointalk.org/index.php?topic=5603957.0) or the [HiveOS forum](https://hiveon.com/forum/t/novaminer-for-mining-pearl-on-nvidia-gpus-in-hiveos/89949). One post is enough.

[Report a bug](https://github.com/PhaaNtazm/NovaMiner-Releases/issues). Please leave out wallets, worker names, passwords, configuration files and full logs.

[Third-party notices](THIRD_PARTY_NOTICES.md)
