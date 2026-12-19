# NovaMiner 0.5.7

**HiveOS · NVIDIA · PearlHash (PEARL) · Developer fee 1%**

[Русский](README.ru.md)  ·  [Download for HiveOS](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/novaminer057-0.5.7.tar.gz)  ·  [Setup kit](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/NovaMiner-0.5.7-HiveOS.zip)  ·  [Releases](https://github.com/PhaaNtazm/NovaMiner-Releases/releases)

Supports **RTX 3060 12 GB, RTX 3070 and RTX 3070 Laptop GPU**. We verified startup from GitHub on two rigs covering all three models. Each GPU must pass a self-test. This release does not support AMD, Ti variants or Windows.

## Install on HiveOS

**First time installing 0.5.7?** Start with step 1. If this rig previously ran a different build of **0.5.7**, [check the HiveOS cache](HIVEOS.md#hiveos-cache) first. Changing the link alone can leave an older archive in use.

### 1. Create a flight sheet

Save your previous sheet for rollback. Get the rig owner’s permission and read the [license](BETA.md) and [fee details](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/DEVFEE.md). Use public addresses only. Never enter private keys or seed phrases.

In **Flight Sheets**, select **PEARL** and your wallet. Under **Pool** choose **Configure in miner**. Under **Miner** choose **Custom → Setup Miner Config**. Paste this direct archive link into **Installation URL**.

```text
https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/novaminer057-0.5.7.tar.gz
```

| HiveOS field | Value |
|---|---|
| Miner name | `novaminer057` |
| Hash algorithm | `pearlhash` |
| Wallet and worker template | Choose **one** template in step 2 |
| Pool URL | One TCP `host:port` without TLS. For example, `pearl-ru.luckypool.io:3361` for LuckyPool |
| Pass | `x` |
| Extra config arguments | `hive` keeps your HiveOS clock settings |

### 2. Choose the wallet and worker template

HiveOS replaces `%WAL%` with your saved address and `%WORKER_NAME%` with the rig name. Keep both placeholders including the `%` signs.

| Payout | Already saved in the HiveOS wallet | Template |
|---|---|---|
| PEARL only | PEARL address | `%WAL%.%WORKER_NAME%` |
| PEARL + NOCK on LuckyPool | Only the PEARL address | `%WAL%+NOCK_ADDRESS.%WORKER_NAME%` |
| PEARL + NOCK on LuckyPool | Both addresses joined by `+` | `%WAL%.%WORKER_NAME%` |

**In the second row, replace `NOCK_ADDRESS` with your public address on Nockchain.** An address starting with `0x` cannot receive this payout. For dual payouts, include the `+address` suffix exactly once before the dot, without spaces. [LuckyPool instructions and servers](https://pearl.luckypool.io/how-to-mine).

If your extra config already sets `worker` in JSON, remove `.%WORKER_NAME%` from the template. [Custom worker examples and troubleshooting](HIVEOS.md#worker-name).

### 3. Check startup

Apply the changes, name the sheet and save it. Check any autofilled fields. Stop your previous miner, wait for the clocks to return to their previous settings and apply the new sheet to one rig. Leave cooling and watchdogs enabled.

HiveOS may show `n/a` during the self-test. On five RTX 3070 cards this took about 69 seconds. Wait for per-card hashrates, then check version `0.5.7`, clocks and temperatures. Confirm that the pool accepts shares under your own address. If the address is wrong, stop the miner and correct the template.

**Prefer a form?** Download the [setup kit](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/NovaMiner-0.5.7-HiveOS.zip), verify it and open `Hive-Setup.html` locally. The form generates the fields for specific cards and optional profiles. For NOCK, check the template against the table above. GitHub’s automatic “Source code” archives contain documentation only.

## Developer fee

The mandatory **1% active GPU time budget** includes switching. After 1,782 seconds of credited user work a card can spend up to 18 seconds on the separate LuckyPool worker `NovaMiner-dev`. Cards in a group take turns. Brief dips in user hashrate may occur. Rewards vary and the miner does not debit your wallet. Pool traffic is unencrypted. If you do not accept these terms, do not install. To stop, use **Stop miner**, wait for the clients to exit, confirm the previous clocks are restored and reapply your saved flight sheet.

[Hardware and profiles](COMPATIBILITY.md) · [Verification and support](SECURITY.md) · [Third-party notices](COMPONENTS.md)

### Measured on one rig

In a 68-minute run on four RTX 3070 Laptop GPUs and one RTX 3060, NovaMiner averaged **331.33 TH/s of user work at 387.26 W of GPU board power** (856.06 GH/J). Core frequencies were 1740, 1680, 1740, 1800 and 1710 MHz, with the 3060 fourth. Memory was 810 MHz. The pool accepted 79 user shares in the interval, rejected none and accepted one developer share. All ten switches returned to user work. This short run does not establish long-term reliability, pool income or a performance advantage.
