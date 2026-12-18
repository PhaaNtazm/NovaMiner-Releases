# NovaMiner

[Русский](README.ru.md) · [HiveOS guide](HIVEOS.md) · [Verify files](SECURITY.md) · [Releases](https://github.com/PhaaNtazm/NovaMiner-Releases/releases)

**NovaMiner 0.5.1 for HiveOS** mines PEARL on NVIDIA GPUs using PearlHash. This is a closed beta candidate. No public binary or installation URL is available. This repository contains documentation and the public verification key.

> **Version 0.5.1 has a mandatory developer fee of 1% of active mining time per GPU.** Participation was optional in 0.5.0. Version 0.5.1 has no fee switch. Read the [beta terms](BETA-LICENSE.md) and check the payout details in the signed kit before installation. If you decline these terms, keep your previous build.

## Hardware under evaluation

| GPU | VRAM | Beta status |
|---|---:|---|
| GeForce RTX 3060 | 12 GB | Eligible for on-device checks |
| GeForce RTX 3070 | 8 GB | Eligible for on-device checks |
| GeForce RTX 3070 Laptop GPU | 8 GB | Eligible for on-device checks |

Use HiveOS on Linux x86-64 with an SSE4.1 CPU, Python 3.8 or later and the NVIDIA driver. Each card must support CUDA compute capability 8.6 and pass the device checks. Ti variants, other GPU families, Windows and AMD are outside this build.

## First flight sheet

Invited testers can start with the [HiveOS guide](HIVEOS.md). The `hive` profile keeps your existing clock settings. Mining consumes electricity and generates heat. Obtain the equipment owner’s permission before running the miner.

NovaMiner runs one client per selected GPU. If a computation check fails on one card, the supervisor can recheck it while other clients continue. A shared temperature, power or system safety check can still stop the entire instance.

## How the fee works

- Each GPU mines for you first. For every 1,782 seconds of credited user work, the miner budgets up to 18 seconds for developer jobs and switching. Missed windows expire without a catch-up charge. A driver stall can delay the return. The client records any overrun and suspends developer work for the rest of that session.
- Developer jobs use a separate LuckyPool connection under `NovaMiner-dev`, even when the PEARL payout destinations match. The user’s NOCK suffix stays on the user connection. NovaMiner tracks user and developer shares separately.
- NovaMiner never debits your wallet. The proportion of accepted shares or earnings can differ from 1%. Pool fees are separate. To discontinue the fee, [stop mining and restore your previous flight sheet](HIVEOS.md).

## Verification and results

[Check signatures and hashes](SECURITY.md) and review the [third-party notices](THIRD_PARTY_NOTICES.md). Published measurements will identify the build, GPU, clocks, power measurement method, duration and share statistics. No profit or ranking is guaranteed.
