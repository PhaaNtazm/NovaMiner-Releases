# NovaMiner 0.5.7

[Русский](README.ru.md) · [HiveOS setup](HIVEOS.md) · [Verify signatures](SECURITY.md) · [Beta terms](BETA-LICENSE.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

**PearlHash for NVIDIA on HiveOS · Closed commercial beta · Mandatory 1% developer fee**

The beta is available by invitation. This repository provides documentation and the verification key. There is no public miner download or installation URL. GitHub’s source archives contain documentation only.

## Start with one rig

1. Read the [terms](BETA-LICENSE.md) and obtain the equipment owner’s explicit consent to mining, the fee and any clock changes.
2. Check the invitation and [verify your private kit](SECURITY.md). Confirm both PEARL destinations and the pool in the signed files.
3. [Prepare the Hive cache and a separate flight sheet](HIVEOS.md). Use the offline form in the kit. The default `hive` profile keeps your existing settings.

| Hardware | 0.5.7 status |
|---|---|
| RTX 3070 Laptop GPU and RTX 3060 12 GB | Tested together on one five-GPU rig |
| Desktop RTX 3070 | Eligible for self-check. No result from this run |
| Ti models, AMD and other GPUs | Outside this beta |

Requires x86-64 with SSE4.1, Python 3.8+, NVIDIA SM 8.6, Hive telemetry and the Linux features listed in the [setup guide](HIVEOS.md).

## How the fee works

Every profile budgets **1% of active GPU time** for developer work from the first run. There is no opt-out switch. After 1,782 seconds of credited user work a GPU may spend up to 18 seconds on the developer connection, including switching. The group schedules one GPU at a time and waits 60 seconds after a normal return. A momentary dip in the user rate is expected. Missed intervals expire. If a driver delay causes an overrun, the miner records it and suspends the fee on that client for the session.

The separate `NovaMiner-dev` worker connects to `pearl-ru.luckypool.io:3361` even if payout addresses match. The user’s NOCK suffix is omitted from developer work. TCP is unencrypted. See `DEVFEE.md` in the verified kit for the destination and accounting. The time budget does not guarantee a percentage of rewards. To discontinue, stop mining and [restore your previous setup](HIVEOS.md#rollback).

## What we measured

One rig ran four RTX 3070 Laptop GPUs and one RTX 3060 12 GB with the same Hive profile across builds. Core clocks in slot order were 1740 / 1680 / 1740 / 1800 / 1710 MHz, with the 3060 in the fourth slot. Memory was 810 MHz. Each interval covers the first 68 minutes with all five GPUs working.

| Rig metric | 0.5.5 | 0.5.7 |
|---|---:|---:|
| User work, TH/s | 331.74 | 331.33 |
| GPU board power, W | 386.26 | 387.26 |
| User efficiency, GH/J | 857.94 | 856.06 |
| Lowest 60-second mean, TH/s | 285.25 | 311.44 |
| Dips below 310 TH/s | 8 | 10 |
| Longest dip, seconds | 46.5 | 32.0 |
| User shares accepted / rejected during interval | 51 / 0 | 79 / 0 |
| Pool reconnects | 2 | 0 |

All ten fee windows on 0.5.7 returned to user work. The minute average held up better while brief drops remained. The runs had different network conditions. They do not establish greater speed, energy efficiency or long-term stability. Rates use completed user work over elapsed time. NVML measures the GPU boards only. Pool estimates vary.
