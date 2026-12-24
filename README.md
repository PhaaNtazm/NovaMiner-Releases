# NovaMiner 0.6.3 Beta · Pearl on NVIDIA

[Русский](README.ru.md) · [Install](#install-on-hiveos) · [Compatibility](COMPATIBILITY.md) · [Results by revision](BENCHMARKS.md) · [Development log](DEVLOG.md#english)

NovaMiner mines Pearl (PRL) with PearlHash on NVIDIA GPUs in HiveOS. Set clocks and power limits in HiveOS. NovaMiner selects a compute kernel for each GPU.

**[0.6.3 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.3-beta) · [0% developer fee](DEVFEE.md).** All mining time goes to your worker. Your pool may charge its own fee.

We installed the signed 0.6.3 Beta package locally on two HiveOS rigs and confirmed pool mining on the GeForce RTX 3060, RTX 3070 and RTX 3070 Laptop. This check did not cover downloads from the release URL or long-term stability.

**About `README.txt`.** Both the file in the archive and the separate attachment say that hardware testing was still pending when the package was signed. We later verified that same archive on the GPUs listed above.

Version 0.6.2 Beta retains its [1% fee](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md). Follow the [upgrade guide](HIVEOS.md#upgrade) and confirm which version actually started.

[RTX 3060, 3070 and 3070 Laptop settings](BENCHMARKS-0.6.2.md) include measurements from an earlier 0.6.2 Beta revision. We have no published figures for 0.6.3 Beta yet.

## Install on HiveOS

1. Read the [license](BETA.md), [system requirements](SECURITY.md#requirements--требования) and [operating limits](COMPATIBILITY.md). Use authorized hardware. Save your existing flight sheet, exact installer, clock settings and power limits.
2. [Verify the archive and signed checksums](SECURITY.md#signature--подпись). Keep the installer compressed.
3. In a copy of the sheet, select **PEARL**, your wallet, **Pool → Configure in miner** and **Miner → Custom → Setup Miner Config**. Use both fields below from the same release.

**Miner name** `novaminer063beta`

**Installation URL**

```text
https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.3-beta/novaminer063beta-0.6.3.tar.gz
```

4. In the [flight sheet](HIVEOS.md#fields), enter `pearlhash` and one unencrypted Stratum TCP endpoint. Use `%WAL%.%WORKER_NAME%`, pass `x` and TLS off. Leave Extra config arguments blank or use `hive` to keep HiveOS clocks. All compatible GPUs are selected by default. To run a single card, [specify its PCI bus](HIVEOS.md#gpu_buses). Check the watchdog threshold.
5. If another miner is running, stop it and wait for clock recovery. Before applying the sheet, [check the installer, cache and any existing installation](HIVEOS.md#installed-files). After installation, run the full check and [confirm the version, selected GPUs, temperatures and pool worker](HIVEOS.md#startup). See [rollback](HIVEOS.md#rollback--откат) to restore your previous setup.

## Share your settings

We’re particularly interested in RTX 40 and 50 results. Check [model status](COMPATIBILITY.md) first. If you have two settings for one card, a line for each helps us see how board power changes with hashrate.

[Share a result on GitHub](https://github.com/PhaaNtazm/NovaMiner-Releases/issues)

`GPU model and VRAM · NovaMiner version and archive SHA-256 prefix · core/memory MHz · core/memory offsets MHz · PL W or Auto · TH/s · measured board power W`

Use measured board power, not the configured limit. For a problem, include the driver version and a redacted error. Omit wallets, workers, credentials, rig IDs, IP addresses and full logs. [Reporting guidelines](SECURITY.md#support).
