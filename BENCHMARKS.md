# NovaMiner · Pearl V3 · NVIDIA

[Русский](#русский) · [English](#english) · [Совместимость / Compatibility](COMPATIBILITY.md)

## Русский

### 0.7.0 Beta и опытные сборки 0.7.1-dev

База для всех пар — 0.7.0 Beta (`7a827f31`). В каждой строке — одна физическая карта на пуле Pearl V3. При смене клиента сохранили фактические частоты ядра и памяти, смещения и лимит мощности. Скорость рассчитана по выполненной работе за всё время измерения, мощность — по показаниям платы. Проценты рассчитаны до округления.

**Столбец «Опыт» относится к отдельным сборкам 0.7.1-dev.** Для итоговых архивов 0.7.1 Beta здесь нет замеров. На двух картах в HiveOS сделали по одному сравнению. На RTX 5090 под Linux проверили один вариант дважды.

| RTX | Ядро / память, МГц | Сдвиг ядра, МГц | PL, Вт | 0.7.0 · TH/s / Вт | Опыт · TH/s / Вт | Δ TH/s, % |
|---|---:|---:|---:|---:|---:|---:|
| 3060 12 GB | 1800/810 | +300 | 100 | 52,276 / 90,33 | 52,602 / 91,00 | +0,624% |
| 3070 Laptop | 1740/810 | +270 | 115\* | 71,846 / 74,00 | 72,264 / 74,00 | +0,582% |
| 5090 (1) | 2977/810 | +345 | 575 | 429,964 / 529,57 | 431,180 / 531,73 | +0,283% |
| 5090 (2) | 2977/810 | +345 | 575 | 429,873 / 528,87 | 431,399 / 529,89 | +0,355% |

\* На RTX 3070 Laptop действовал автоматический лимит 115 Вт. Смещение памяти везде 0 МГц. Настройки нужны для сравнения. На 5090 в обоих сравнениях действовало ограничение по мощности.

- **RTX 5090.** В первом сравнении за основу взяли среднее двух запусков 0.7.0 до и после опыта. Обе пары дали около +0,3% при 2977/810 МГц. Во второй поменяли порядок запусков. В обоих случаях выросла и мощность. Опытная сборка `8f4babc0`.
- **RTX 3060 12 ГБ и 3070 Laptop.** На каждой карте один раз сравнили 0.7.0 с опытной сборкой `2cf80258`. Этого мало для вывода по всей модели. Приём работы пулом для каждой карты отдельно в этих парах не подтверждён.

### История 0.7.0

Сравнили сборки **0.7.0** на пуле. В каждой паре использовали одну и ту же карту с одинаковыми частотами, смещениями и лимитом мощности. Слева от стрелки — результат первой сборки из заголовка, справа — второй. Версия 0.6.3 в этих парах не участвовала. Эти ранние сравнения предшествовали выпуску 0.7.0. Для новой серии выше использовали выпущенную 0.7.0.

Указаны фактические частоты и мощность платы. Смещение памяти во всех парах 0 МГц. PL — лимит мощности в ваттах. Изменение скорости рассчитано до округления.

### A · HiveOS · `4898fb9f` → `b61a8faa`

| RTX | Ядро / память, МГц | Смещение ядра, МГц | PL, Вт | TH/s до → после | Вт платы до → после | Δ скорости |
|---|---:|---:|---:|---:|---:|---:|
| 3060 12 ГБ | 1800/810 | +300 | 100 | 51,96 → 52,06 | 90,14 → 90,12 | **+0,20%** |
| 3070 | 1860/810 | +200 | 150 | 87,04 → 88,12 | 147,00 → 147,00 | **+1,24%** |
| 3070 Mobile (Laptop) | 1740/810 | +225 | авто (115) | 71,45 → 71,85 | 75,00 → 73,12 | **+0,56%** |

На десяти платах проверили три модели. Для каждой выбрали самый быстрый результат среди пар с одинаковыми настройками. Две 3070 Mobile показали одинаковую скорость. В таблицу вошла карта со смещением +225 МГц и меньшим потреблением. Лимит 115 Вт действовал автоматически.

### B · Linux · `3b089e22` → `e48dfb40`

| RTX | Ядро / память, МГц | Смещение ядра, МГц | PL, Вт | TH/s до → после | Вт платы до → после | Δ скорости |
|---|---:|---:|---:|---:|---:|---:|
| 3090 | 1755/810 | +270 | 270 | 144,23 → 146,97 | 214,59 → 220,51 | **+1,90%** |
| 4070 | 2700/5001 | +100 | 200 | 128,37 → 126,95 | 143,38 → 141,98 | **−1,11%** |
| 4070 Ti | 2745/810 | +200 | 190 | 144,83 → 148,13 | 165,15 → 169,09 | **+2,28%** |
| 4090 | 2670/810 | +230 | 350 | 336,45 → 343,71 | 329,90 → 338,48 | **+2,16%** |
| 5090 | 2977/810 | +345 | 575 | 428,71 → 430,30 | 526,64 → 529,54 | **+0,37%** |

**RTX 4070.** Второй вариант оказался медленнее. Его убрали и вернули прежний с результатом **128,37 TH/s при 143,38 Вт**. На 4070 Ti изменение оставили.

**RTX 5090.** Прибавка 0,37% рассчитана относительно `3b089e22`. На 0.7.0 RC.14 при тех же 2977 МГц по ядру результат был чуть выше — 430,86 TH/s при 528,06 Вт.

### C · Linux · `4898fb9f` → `302bd326`

| RTX | Ядро / память, МГц | Смещение ядра, МГц | PL, Вт | TH/s до → после | Вт платы до → после | Δ скорости |
|---|---:|---:|---:|---:|---:|---:|
| 5070 Ti | 3082/810 | +400 | 300 | 216,79 → 217,75 | 274,45 → 272,97 | **+0,44%** |

Для `302bd326` объединили два запуска на той же плате. Суммарную работу разделили на общее время, мощность усреднили с учётом времени каждого запуска.

### Из первой публикации на форуме HiveOS

В [первом сообщении](https://hiveon.com/forum/t/novaminer-for-mining-pearl-on-nvidia-gpus-in-hiveos/89949) встречаются те же настройки, что и выше. Это отдельные замеры на пуле из разных серий. По ним нельзя отделить влияние программы от других условий. Для 3070 Mobile совпадает профиль со смещением +225 МГц и автоматическим лимитом.

| RTX | Прежняя версия | Раньше, TH/s и Вт | Сборка 0.7.0 | Позже, TH/s и Вт |
|---|---|---:|---|---:|
| 3060 12 ГБ | 0.6.2 Beta, ранняя | 51,71 / 89,69 | `b61a8faa` | 52,06 / 90,12 |
| 3070 | 0.6.2 Beta, ранняя | 87,21 / 146,72 | `b61a8faa` | 88,12 / 147,00 |
| 3070 Mobile (Laptop) | 0.6.2 Beta, ранняя | 71,51 / 74,67 | `b61a8faa` | 71,85 / 73,12 |
| 5070 Ti | 0.7.0, опытная | 212,56 / 275,95 | `302bd326` | 217,75 / 272,97 |

У 3090, 4070, 4090 и 5090 в старой таблице отличались частоты или лимиты. Ранние цифры 4070 Ti и 3090 Ti получены без пула. Для этих карт сравнения с первым постом в процентах нет.

### Прежние сборки на пуле

Для этих карт пока есть только результаты прежних клиентов. Частоты указаны в порядке ядро / память.

| RTX | Версия | МГц | PL, Вт | TH/s | Вт платы |
|---|---|---:|---:|---:|---:|
| 3080 10 ГБ | 0.6.0-next | 547 / 9251 | 125 | 38,32 | 124,82 |
| 3090 Ti | 0.7.0 RC.15 | 1740 / 810 | 350 | 146,65 | 189,51 |
| 4060 Ti 16 ГБ | 0.6.0, опытная | 2805 / 8751 | 165 | 98,64 | 159,21 |
| 5070 | 0.6.0, опытная | 2783 / 14001 | 250 | 123,36 | 190,53 |
| 5080 | 0.6.0, опытная | 2672 / 14801 | 300 | 212,14 | 283,24 |

У RTX 3080 действовал жёсткий лимит 125 Вт. По этому замеру нельзя судить об обычной скорости карты. У 3090 Ti на RC.15 клиент получил работу от пула, подтверждения приёма результата в этом запуске нет.

### Только автономная проверка

Диагностическая 0.6.0, без пула. Эти цифры не показывают скорость работы клиента на пуле.

| RTX | МГц | PL, Вт | TH/s | Вт платы |
|---|---:|---:|---:|---:|
| 3060 Ti GDDR6 | 1759 / 6801 | 160 | 69,45 | 159,60 |
| 4070 Ti SUPER | 2766 / 10251 | 285 | 187,43 | 284,26 |

**[Добавить свой замер](https://github.com/PhaaNtazm/NovaMiner-Releases/discussions/categories/show-and-tell)** · [Bitcointalk](https://bitcointalk.org/index.php?topic=5603960.0) · [HiveOS](https://hiveon.com/forum/t/novaminer-for-mining-pearl-on-nvidia-gpus-in-hiveos/89949). Достаточно модели, версии, TH/s и ватт. Если помните разгон, добавьте его. Не прикладывайте настройки кошелька и полные журналы.

## English

### 0.7.0 Beta versus individual 0.7.1-dev builds

The baseline is 0.7.0 Beta (`7a827f31`). Each row compares builds on the same board on a Pearl V3 pool. We kept actual core and memory clocks, offsets and the power limit fixed. Hashrate comes from work completed over the full measurement window. Power is the board reading. Percentages use unrounded values.

**The test column covers several experiments.** These figures don’t measure the final 0.7.1 Beta downloads. We ran one comparison on each of the two HiveOS cards. On Linux we tested a separate change twice on the 5090.

| RTX | Core / memory, MHz | Core offset, MHz | PL, W | 0.7.0 · TH/s / W | Test build · TH/s / W | Δ TH/s, % |
|---|---:|---:|---:|---:|---:|---:|
| 3060 12 GB | 1800/810 | +300 | 100 | 52.276 / 90.33 | 52.602 / 91.00 | +0.624% |
| 3070 Laptop | 1740/810 | +270 | 115\* | 71.846 / 74.00 | 72.264 / 74.00 | +0.582% |
| 5090 (1) | 2977/810 | +345 | 575 | 429.964 / 529.57 | 431.180 / 531.73 | +0.283% |
| 5090 (2) | 2977/810 | +345 | 575 | 429.873 / 528.87 | 431.399 / 529.89 | +0.355% |

\* The automatic power limit on the RTX 3070 Laptop was 115 W. Memory offset was zero throughout. These settings are for comparison. The 5090 was power limited in both comparisons.

- **RTX 5090.** In the first comparison we averaged two baseline runs, one before and one after the test. The test build gained about 0.3% twice at 2977/810 MHz, including a second comparison with the run order reversed. Power rose both times. Test build `8f4babc0`.
- **RTX 3060 12 GB and RTX 3070 Laptop.** We have one comparison per card for `2cf80258`. That’s too little to predict results for the whole model. These runs don’t confirm pool acceptance for each card separately.

### Earlier 0.7.0 builds

We compared **0.7.0 builds** on a pool. Each row follows one GPU from the first build to the second at the same clocks, offsets and power limit. These are comparisons within 0.7.0. These tests predated the 0.7.0 release. The newer comparison above uses the released 0.7.0 as its baseline.

Clocks and board power are measured values. The memory offset was 0 MHz throughout. PL is the power limit in watts. We calculated the change in hashrate before rounding.

### A · HiveOS · `4898fb9f` → `b61a8faa`

| RTX | Core / memory, MHz | Core offset, MHz | PL, W | TH/s before → after | Board W before → after | Hashrate change |
|---|---:|---:|---:|---:|---:|---:|
| 3060 12 GB | 1800/810 | +300 | 100 | 51.96 → 52.06 | 90.14 → 90.12 | **+0.20%** |
| 3070 | 1860/810 | +200 | 150 | 87.04 → 88.12 | 147.00 → 147.00 | **+1.24%** |
| 3070 Mobile (Laptop) | 1740/810 | +225 | auto (115) | 71.45 → 71.85 | 75.00 → 73.12 | **+0.56%** |

We tested ten boards across three models. Each row shows the fastest profile for that model with matching settings across builds. Two 3070 Mobile cards tied. The row shows the one with the +225 MHz offset and lower board power. Its automatic limit was 115 W.

### B · Linux · `3b089e22` → `e48dfb40`

| RTX | Core / memory, MHz | Core offset, MHz | PL, W | TH/s before → after | Board W before → after | Hashrate change |
|---|---:|---:|---:|---:|---:|---:|
| 3090 | 1755/810 | +270 | 270 | 144.23 → 146.97 | 214.59 → 220.51 | **+1.90%** |
| 4070 | 2700/5001 | +100 | 200 | 128.37 → 126.95 | 143.38 → 141.98 | **−1.11%** |
| 4070 Ti | 2745/810 | +200 | 190 | 144.83 → 148.13 | 165.15 → 169.09 | **+2.28%** |
| 4090 | 2670/810 | +230 | 350 | 336.45 → 343.71 | 329.90 → 338.48 | **+2.16%** |
| 5090 | 2977/810 | +345 | 575 | 428.71 → 430.30 | 526.64 → 529.54 | **+0.37%** |

**RTX 4070.** The second build was slower, so we reverted the change for this card. The earlier configuration delivered **128.37 TH/s at 143.38 W**. We kept the change for the 4070 Ti.

**RTX 5090.** The 0.37% gain is relative to `3b089e22`. At the same 2977 MHz core clock, an earlier 0.7.0 RC.14 build reached a slightly higher 430.86 TH/s at 528.06 W.

### C · Linux · `4898fb9f` → `302bd326`

| RTX | Core / memory, MHz | Core offset, MHz | PL, W | TH/s before → after | Board W before → after | Hashrate change |
|---|---:|---:|---:|---:|---:|---:|
| 5070 Ti | 3082/810 | +400 | 300 | 216.79 → 217.75 | 274.45 → 272.97 | **+0.44%** |

The `302bd326` figures combine two runs on the same board. We divided total work by total measured time and weighted board power by time.

### From the original HiveOS forum post

These entries from the [original post](https://hiveon.com/forum/t/novaminer-for-mining-pearl-on-nvidia-gpus-in-hiveos/89949) used the same settings as the later measurements. The pool tests took place in separate sessions, so other factors could have affected the results. For the 3070 Mobile, the matching profile used a +225 MHz offset and an automatic power limit.

| RTX | Earlier build | Earlier TH/s and W | 0.7.0 build | Later TH/s and W |
|---|---|---:|---|---:|
| 3060 12 GB | Early 0.6.2 Beta | 51.71 / 89.69 | `b61a8faa` | 52.06 / 90.12 |
| 3070 | Early 0.6.2 Beta | 87.21 / 146.72 | `b61a8faa` | 88.12 / 147.00 |
| 3070 Mobile (Laptop) | Early 0.6.2 Beta | 71.51 / 74.67 | `b61a8faa` | 71.85 / 73.12 |
| 5070 Ti | Experimental 0.7.0 | 212.56 / 275.95 | `302bd326` | 217.75 / 272.97 |

Clocks or limits differed for the 3090, 4070, 4090 and 5090 in the original table. The early 4070 Ti and 3090 Ti readings were offline. We’ve left those comparisons out.

### Earlier builds on a pool

These cards have no comparable row in the 0.7.0 Beta table yet. Clocks are listed in core / memory order.

| RTX | Version | MHz | PL, W | TH/s | Board W |
|---|---|---:|---:|---:|---:|
| 3080 10 GB | 0.6.0-next | 547 / 9251 | 125 | 38.32 | 124.82 |
| 3090 Ti | 0.7.0 RC.15 | 1740 / 810 | 350 | 146.65 | 189.51 |
| 4060 Ti 16 GB | 0.6.0 experimental | 2805 / 8751 | 165 | 98.64 | 159.21 |
| 5070 | 0.6.0 experimental | 2783 / 14001 | 250 | 123.36 | 190.53 |
| 5080 | 0.6.0 experimental | 2672 / 14801 | 300 | 212.14 | 283.24 |

The RTX 3080 ran under a hard 125 W cap, so this figure says little about its usual speed. On the 3090 Ti with RC.15 the client received work from the pool. Pool acceptance was unconfirmed in that run.

### Offline checks only

Diagnostic build 0.6.0, offline. These figures cannot predict client hashrate on a pool.

| RTX | MHz | PL, W | TH/s | Board W |
|---|---:|---:|---:|---:|
| 3060 Ti GDDR6 | 1759 / 6801 | 160 | 69.45 | 159.60 |
| 4070 Ti SUPER | 2766 / 10251 | 285 | 187.43 | 284.26 |

**[Share a result](https://github.com/PhaaNtazm/NovaMiner-Releases/discussions/categories/show-and-tell)** · [Bitcointalk](https://bitcointalk.org/index.php?topic=5603957.0) · [HiveOS](https://hiveon.com/forum/t/novaminer-for-mining-pearl-on-nvidia-gpus-in-hiveos/89949). Please include the model, version, TH/s and board power, plus clock settings if you have them. Leave out wallet details and full logs.

## Архив / Archive

Ранняя 0.6.2 Beta для HiveOS — комиссия разработчика 1%. Замеры относятся к прежним версиям.  
The early 0.6.2 Beta for HiveOS had a 1% developer fee. Historical results belong to the versions shown.

[0.6.2 · исходная таблица / original results](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/BENCHMARKS-0.6.2.md) · [0.6.1 · архив / archive](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/BENCHMARKS-0.6.1.md)
