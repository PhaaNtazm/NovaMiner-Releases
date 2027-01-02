# NovaMiner · Development log / Журнал разработки

[English](#english) · [Русский](#русский) · [0.6.3 Beta and earlier / 0.6.3 Beta и раньше](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/DEVLOG.md)

## English

### [NovaMiner 0.7.1 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.7.1-beta)

**2 January 2027 · Development update.** I changed how NovaMiner prepares data on the RTX 3060 12 GB and RTX 3070 Laptop 8 GB. The RTX 5090 32 GB starts preparing its next batch of work sooner. Other cards, including the desktop 3070 and 4090, keep the 0.7.0 kernel. No new settings are needed. [Test builds and results](BENCHMARKS.md#english) · [HiveOS](HIVEOS.md#upgrade) · [Linux](LINUX.md#install-and-upgrade).

I plan to spend about 90% of my development time on FP8 and 10% on V3, one model at a time. This release mines Pearl V3 only.

### 0.7.0 Beta · Pearl V3 · NVIDIA

The same change made the **RTX 4070 Ti faster** and the **RTX 4070 slower**. We kept it on the Ti and reverted it on the 4070.

We compared two Linux builds of **0.7.0 Beta** on a pool (`3b089e22` → `e48dfb40`). On each card we kept the clocks, offsets and power limit fixed.

| RTX | Core/memory MHz · core offset MHz · PL W | TH/s | Board W | Hashrate change |
|---|---:|---:|---:|---:|
| 3090 | 1755/810 · +270 · 270 | 144.23 → 146.97 | 214.59 → 220.51 | **+1.90%** |
| 4070 Ti | 2745/810 · +200 · 190 | 144.83 → 148.13 | 165.15 → 169.09 | **+2.28%** |
| 4070 | 2700/5001 · +100 · 200 | 128.37 → 126.95 | 143.38 → 141.98 | **−1.11%** |
| 5090 | 2977/810 · +345 · 575 | 428.71 → 430.30 | 526.64 → 529.54 | **+0.37%** |

Power draw rose on all three cards that gained speed. For the 4070 we went back to the configuration that delivered **128.37 TH/s at 143.38 W**. The 5090 beat the first build in this pair, though an earlier RC.14 run at the same core clock reached 430.86 TH/s.

NovaMiner checks the kernel selected for each GPU model at startup. You can start mining without a separate calibration run. The standalone Linux build and HiveOS Custom Miner both have a [0% developer fee](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/DEVFEE.md#english).

[Results by build](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/BENCHMARKS.md#english) · [Linux](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/LINUX.md#english) · [Upgrade HiveOS](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/HIVEOS.md#upgrade) · [Share a result](https://github.com/PhaaNtazm/NovaMiner-Releases/discussions/categories/show-and-tell) · [Report a bug](https://github.com/PhaaNtazm/NovaMiner-Releases/issues)

[Previous entries](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/DEVLOG.md#english)

## Русский

### [NovaMiner 0.7.1 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.7.1-beta)

**2 января 2027 · Изменения в разработке.** Для RTX 3060 12 ГБ и RTX 3070 Laptop 8 ГБ я изменил подготовку данных. На RTX 5090 32 ГБ майнер раньше начинает готовить следующую работу. На остальных картах, включая настольную 3070 и 4090, сохранил ядро из 0.7.0. Новых настроек нет. [Опытные сборки и результаты](BENCHMARKS.md#русский) · [HiveOS](HIVEOS.md#обновление) · [Linux](LINUX.md#установка-и-обновление).

Около 90% времени на разработку я планирую уделить FP8 и 10% — V3, по одной модели за раз. Этот выпуск работает только с Pearl V3.

### 0.7.0 Beta · Pearl V3 · NVIDIA

Одно и то же изменение **ускорило RTX 4070 Ti** и **замедлило обычную RTX 4070**. На Ti его оставили, на 4070 вернули прежний вариант.

Сравнили на пуле две сборки **0.7.0 Beta** под Linux (`3b089e22` → `e48dfb40`). На каждой карте сохранили частоты, смещения и лимит мощности.

| RTX | Ядро/память, МГц · смещение ядра, МГц · PL, Вт | TH/s | Вт платы | Δ скорости |
|---|---:|---:|---:|---:|
| 3090 | 1755/810 · +270 · 270 | 144,23 → 146,97 | 214,59 → 220,51 | **+1,90%** |
| 4070 Ti | 2745/810 · +200 · 190 | 144,83 → 148,13 | 165,15 → 169,09 | **+2,28%** |
| 4070 | 2700/5001 · +100 · 200 | 128,37 → 126,95 | 143,38 → 141,98 | **−1,11%** |
| 5090 | 2977/810 · +345 · 575 | 428,71 → 430,30 | 526,64 → 529,54 | **+0,37%** |

На всех трёх картах, где скорость выросла, увеличилось и потребление. Для 4070 сохранили вариант с **128,37 TH/s при 143,38 Вт**. На 5090 вторая сборка обошла первую, но на RC.14 при той же частоте ядра мы уже получали 430,86 TH/s.

При запуске NovaMiner проверяет ядро, выбранное для модели каждой карты. Отдельно запускать калибровку не нужно. У клиента для Linux и у Custom Miner для HiveOS [комиссия разработчика 0%](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/DEVFEE.md#русский).

[Замеры по сборкам](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/BENCHMARKS.md#русский) · [Linux](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/LINUX.md#русский) · [Обновление в HiveOS](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/HIVEOS.md#обновление) · [Поделиться замером](https://github.com/PhaaNtazm/NovaMiner-Releases/discussions/categories/show-and-tell) · [Сообщить об ошибке](https://github.com/PhaaNtazm/NovaMiner-Releases/issues)

[Предыдущие записи](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/DEVLOG.md#русский)
