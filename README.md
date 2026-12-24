# NovaMiner 0.6.3 Beta · Pearl on NVIDIA

[Русский](README.ru.md) · [HiveOS flight sheet](HIVEOS.md#package) · [Compatibility](COMPATIBILITY.md) · [Results by revision](BENCHMARKS.md) · [Development log](DEVLOG.md#english)

NovaMiner mines Pearl (PRL) with PearlHash on NVIDIA GPUs in HiveOS. Set clocks and power limits in HiveOS. NovaMiner selects a compute kernel for each GPU.

**[0.6.3 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.3-beta) · [0% developer fee](DEVFEE.md).** All mining time goes to your worker. Your pool may charge its own fee.

We confirmed pool mining on the GeForce RTX 3060, RTX 3070 and RTX 3070 Laptop with a local installation of the signed 0.6.3 Beta package. The clipboard check covered the preview only.

**About `README.txt`.** Both the file in the archive and the separate attachment say that hardware testing was still pending when the package was signed. We later verified that same archive on the GPUs listed above.

Version 0.6.2 Beta retains its [1% fee](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md). Follow the [upgrade guide](HIVEOS.md#upgrade) and confirm which version actually started.

[RTX 3060, 3070 and 3070 Laptop settings](BENCHMARKS-0.6.2.md) include measurements from an earlier 0.6.2 Beta revision. We have no published figures for 0.6.3 Beta yet.

## Install on HiveOS

**[Copy the 0.6.3 Beta flight sheet](HIVEOS.md#package)** · [Manual setup](HIVEOS.md#fields) · [Upgrade from 0.6.2](HIVEOS.md#upgrade)

1. Read the [license](BETA.md), [system requirements](SECURITY.md#requirements--требования) and [operating limits](COMPATIBILITY.md). Use authorized hardware. Save your existing flight sheet, exact installer, clock settings and power limits.
2. [Verify the archive and signed checksums](SECURITY.md#signature--подпись). Keep the installer compressed.
3. In your farm, choose **Flight Sheets → Import from Clipboard** and select your own PEARL wallet. In the preview, the top **Pool** field may be blank. Open **Custom → Setup Miner Config → Pool URL** and check the example server or replace it with your pool’s address.
4. Keep `%WAL%.%WORKER_NAME%` in **Wallet and worker**. If the name contains spaces, use `%WAL%.rig01` and replace only `rig01` with a short name. Save a new sheet. The `hive` profile keeps HiveOS clocks and uses all compatible GPUs. On a mixed rig, [select one GPU](HIVEOS.md#gpu_buses) and check the watchdog.
5. If another miner is running, stop it and wait for clock recovery. Before applying the sheet, [check the installer, cache and any existing installation](HIVEOS.md#installed-files). After installation, run the full check and [confirm the version, selected GPUs, temperatures and pool worker](HIVEOS.md#startup). See [rollback](HIVEOS.md#rollback--откат) to restore your previous setup.

## Share your settings

We’re particularly interested in RTX 40 and 50 results. Check [model status](COMPATIBILITY.md) first. If you have two settings for one card, a line for each helps us see how board power changes with hashrate.

[Share a result on GitHub](https://github.com/PhaaNtazm/NovaMiner-Releases/issues)

`GPU model and VRAM · NovaMiner version and archive SHA-256 prefix · core/memory MHz · core/memory offsets MHz · PL W or Auto · TH/s · measured board power W`

Use measured board power, not the configured limit. For a problem, include the driver version and a redacted error. Omit wallets, workers, credentials, rig IDs, IP addresses and full logs. [Reporting guidelines](SECURITY.md#support).
