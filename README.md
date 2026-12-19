# NovaMiner 0.5.7

**HiveOS · NVIDIA · PearlHash (PEARL) · Developer fee 1%**

[Русский](README.ru.md)  ·  [Download for HiveOS](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/novaminer057-0.5.7.tar.gz)  ·  [Setup kit](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/NovaMiner-0.5.7-HiveOS.zip)  ·  [Releases](https://github.com/PhaaNtazm/NovaMiner-Releases/releases)

Supports **RTX 3060 12 GB, RTX 3070 and RTX 3070 Laptop GPU** subject to hardware checks. Tested on four 3070 Laptop GPUs and one 3060. Desktop 3070 is eligible but was not measured in that run. AMD, Ti variants and Windows are outside this release.

## Install on HiveOS

Save your current flight sheet. Obtain the rig owner’s permission and read the [license](BETA.md) and [fee details](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/DEVFEE.md) before installation. In a new PEARL flight sheet, select your wallet, choose **Configure in miner → Custom**, then paste this into **Installation URL**.

```text
https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/novaminer057-0.5.7.tar.gz
```

| Field | Value |
|---|---|
| Miner name | `novaminer057` |
| Hash algorithm | `pearlhash` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | Your PEARL pool’s `host:port`, TCP without TLS |
| Pass | `x` |
| Extra config arguments | `hive` |

Save the sheet, apply to one test rig and check the version, clocks, temperature and accepted shares. The `hive` profile keeps your existing settings. Leave watchdogs and cooling enabled. Never enter private keys or seed phrases. If a box is already populated, check its value. Stop the previous miner and finish any clock recovery before switching.

**Prefer a form?** Download the [setup kit](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/NovaMiner-0.5.7-HiveOS.zip), verify it and open `Hive-Setup.html` locally. The form generates the fields for specific cards and optional profiles. GitHub’s automatic “Source code” archives contain documentation only.

## Developer fee

The mandatory **1% active GPU time budget** includes switching. After 1,782 seconds of credited user work a card can spend up to 18 seconds on the separate LuckyPool worker `NovaMiner-dev`. Cards in a group take turns. Brief dips in user hashrate may occur. Rewards vary and the miner does not debit your wallet. Pool traffic is unencrypted. If you do not accept these terms, do not install. To stop, use **Stop miner**, wait for the clients to exit, confirm the previous clocks are restored and reapply your saved flight sheet.

[Hardware and profiles](COMPATIBILITY.md) · [Verification and support](SECURITY.md) · [Third-party notices](COMPONENTS.md)

### Measured on one rig

In a 68-minute run on the five GPUs above, NovaMiner averaged **331.33 TH/s of user work at 387.26 W of GPU board power** (856.06 GH/J). Core frequencies were 1740, 1680, 1740, 1800 and 1710 MHz, with the 3060 fourth. Memory was 810 MHz. The pool accepted 79 user shares in the interval, rejected none and accepted one developer share. All ten switches returned to user work. This short run does not establish long-term reliability, pool income or a performance advantage.
