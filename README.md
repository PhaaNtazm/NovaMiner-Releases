# NovaMiner

[Русский](README.ru.md) · [HiveOS guide](HIVEOS.md) · [Verify files](SECURITY.md) · [Releases](https://github.com/PhaaNtazm/NovaMiner-Releases/releases)

**PearlHash for NVIDIA GPUs on HiveOS.** NovaMiner runs one mining client per selected GPU. If one client fails a computation check, the supervisor can isolate it and recheck that card while the others continue. A shared power, temperature or system safety check can still stop the entire instance.

> **0.5.0 is a closed beta candidate.** No public binary is available. The signed files in this repository are documentation and the release verification key. Never install a miner from an unofficial mirror.

## Hardware under evaluation

| GPU | VRAM | Beta status |
|---|---:|---|
| GeForce RTX 3060 | 12 GB | Eligible for on-device checks |
| GeForce RTX 3070 | 8 GB | Eligible for on-device checks |
| GeForce RTX 3070 Laptop GPU | 8 GB | Eligible for on-device checks |

The current candidate targets Linux x86-64, SSE4.1 and NVIDIA compute capability 8.6. A supported model must still pass device checks. Ti variants, other GPU families, Windows and AMD are outside this build.

## First flight sheet

Keep the existing Hive clocks with the default `hive` profile. The private kit includes an offline configurator in English and Russian. [See the setup and rollback guide](HIVEOS.md). Use only equipment you are authorized to administer. Mining consumes electricity and generates heat.

## Developer fee

The default is **0%**. The hardware owner can explicitly enable a **1% active-time budget per GPU**. This is separate from the pool fee. The setting does not transfer funds from a wallet. A second connection handles developer jobs. The exact recipient and destination are disclosed in the signed kit before opt-in. The user connection stays open and user shares are counted separately.

Each window requires at least 1,782 seconds of credited user work and budgets up to 18 seconds including switching. Time that is missed is forfeited. Actual scheduling can vary. A stalled driver can delay the return and cause an overrun. NovaMiner records it and suspends the fee for the rest of that client session. Remove `fee_consent` from the configuration and reapply the flight sheet to opt out.

## Release policy

Published results will identify the build, card, clocks, power source, measurement period and share quality. No performance rankings or return estimates are claimed. Review the [closed beta terms](BETA-LICENSE.md), [third-party notices](THIRD_PARTY_NOTICES.md) and [security guidance](SECURITY.md).
