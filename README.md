# NovaMiner 0.6.0 Beta

**PearlHash · NVIDIA · HiveOS · 1% developer fee**

[Русский](README.ru.md) · [Download for HiveOS](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.0-beta/novaminer060beta-0.6.0.tar.gz) · [GPU benchmarks](BENCHMARKS.md) · [Release files](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.0-beta)

NovaMiner mines PEARL on up to 16 NVIDIA GPUs per rig. Use the `hive` profile to keep your current clocks. Each GPU runs a startup check before it starts mining.

| GPU | Support |
|---|---|
| RTX 3060 12 GB, RTX 3070 8 GB, RTX 3070 Laptop 8 GB | Main beta models |
| **GeForce RTX 50 · Blackwell** | **Experimental** |
| Other compatible RTX 30 and RTX 40 models | Experimental |

[Supported architectures, clock profiles and limits](COMPATIBILITY.md) · [Verify the package](SECURITY.md) · [License](BETA.md) · [Developer fee](DEVFEE.md)

## Install on HiveOS

Save your current flight sheet for rollback. Review the license and fee before installation. Use only equipment you are authorized to operate.

1. Choose **PEARL** and your wallet. Select **Configure in miner** under Pool, then **Custom → Setup Miner Config**.
2. Paste the following direct link into **Installation URL**. Leave the archive compressed.

```text
https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.0-beta/novaminer060beta-0.6.0.tar.gz
```

3. Fill in the remaining fields. Replace `host:port` with the TCP address from your Pearl pool.

| HiveOS field | Value |
|---|---|
| Miner name | `novaminer060beta` |
| Hash algorithm | `pearlhash` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `host:port` |
| Pass | `x` |
| TLS | Off |
| Extra config arguments | `hive` |

4. Save the sheet. Stop the previous miner, wait for its clocks to be restored and apply this sheet to one rig. During startup Hive may briefly show `n/a`. Check the GPU rates, temperatures and worker name on your pool.

Keep both percent signs around each Hive variable. Use one Pearl TCP endpoint. For pools that require a wallet suffix, set it only once. See [wallet templates, worker names, mixed rigs and cache checks](HIVEOS.md).

## Developer fee

The mandatory budget is **1% of active time per GPU**, including switching. The separate `NovaMiner-dev` worker uses your chosen server and port. The time share can differ from the share of rewards. Hive shows total GPU work including developer work. [How the fee works and where it goes](DEVFEE.md).

## Upgrading from 0.5.7

Change both the miner name and the installation URL. Keep the existing wallet and pool fields if compatible. The previous version remains available under [v0.5.7](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.5.7).

[Support](SECURITY.md#support) · [Third-party notices](COMPONENTS.md) · [All releases](https://github.com/PhaaNtazm/NovaMiner-Releases/releases)
