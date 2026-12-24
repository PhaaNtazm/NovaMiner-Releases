# NovaMiner · Development log / Журнал разработки

[English](#english) · [Русский](#русский) · [Results by revision / Данные по ревизиям](BENCHMARKS.md)

## English

### 24 December 2026 · [NovaMiner 0.6.3 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.3-beta)

The developer fee for this build is **0%**. NovaMiner reserves no GPU time for the developer, runs no developer jobs and never switches to a developer worker. Your pool’s own fees still apply.

We confirmed pool mining on the RTX 3060, RTX 3070 and RTX 3070 Laptop after installing the signed package locally on two HiveOS rigs. The [published benchmarks](BENCHMARKS.md) cover earlier revisions.

[0.6.2 Beta still has a 1% developer fee](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md). [Update the installer and check the running version](HIVEOS.md#upgrade). Save your old flight sheet and begin with your usual clocks so you can compare the same GPU at the same settings.

#### Share your results

We’re collecting paired hashrate and power readings for RTX 40 and 50 GPUs at different clock settings. Check [compatibility](COMPATIBILITY.md) and [share a line for each configuration](https://github.com/PhaaNtazm/NovaMiner-Releases/issues).

`GPU model and VRAM · NovaMiner version and archive SHA-256 prefix · core/memory MHz · core/memory offsets MHz · PL W or Auto · TH/s · measured board power W`

Please omit wallet addresses, worker names, credentials and full logs. For a startup issue, add your driver version and a redacted error message.

[Installation](README.md#install-on-hiveos) · [0.6.3 Beta · 0%](DEVFEE.md) · [Package verification](SECURITY.md#verification)

### 24 December 2026 · Next beta

> At the time of this announcement the next beta was still in development. Its release entry is above.

We’re preparing a NovaMiner beta for Pearl with a **0% developer fee**. The intended change removes time reserved for the developer, developer jobs and worker switching. Pool fees will still depend on your pool.

The new installer is still in development. If you run 0.6.2 Beta, its [1% terms](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md) still apply. Keep your current flight sheet and installer for rollback.

### 23 December 2026 · NovaMiner 0.6.2 Beta for Pearl

We build NovaMiner for people mining Pearl (PRL) on NVIDIA GPUs in HiveOS. For this release, we compared two sets of HiveOS clocks on the RTX 3070 and two on the RTX 3070 Laptop.

#### PearlHash results

All five measurements below come from the [earlier revision of 0.6.2 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/BENCHMARKS-0.6.2.md). The public package changed the developer fee recipient. Its compute kernels stayed the same. We have yet to repeat these measurements on that package.

| GPU | Core / memory (MHz) | Core offset (MHz) | PL (W) | TH/s | Board power (W) | GH/J |
|---|---:|---:|---:|---:|---:|---:|
| RTX 3060 12 GB | 1800 / 810 | +300 | 100 | 51.71 | 89.69 | 576.53 |
| RTX 3070 8 GB | 1695 / 810 | +200 | 140 | 79.75 | 120.00 | 664.57 |
| RTX 3070 8 GB | 1860 / 810 | +200 | 150 | 87.21 | 146.72 | 594.40 |
| RTX 3070 Laptop 8 GB | 1680 / 810 | +270 | Auto | 69.11 | 68.43 | 1009.91 |
| RTX 3070 Laptop 8 GB | 1740 / 810 | +225 | Auto | 71.51 | 74.67 | 957.69 |

We set clocks and power limits in HiveOS. The same flight sheet worked for both settings on each RTX 3070 model. NovaMiner selected a kernel for each GPU.

PL is the power limit. Board power is the measured draw. Auto means we left the limit unset in HiveOS. Memory offset was 0 MHz throughout.

#### What changed since 0.6.1

If a card shows 0 TH/s at startup, you can now see whether NovaMiner is calibrating, running a self-check or waiting for the mining client. Diagnostics also show which kernel each card selected and whether it reused a previous result. If one card encounters a local error, NovaMiner can restart mining on that card while the others keep working.

#### Development priorities at the time

- **RTX 40 and 50.** We’re comparing kernels at the same clock settings to see where higher hashrate also improves performance per watt. Support for these series and other compatible RTX 30 models outside the table is experimental.
- **Pearl V4 and FP8.** Version 0.6.2 Beta uses V3. Its results cannot be used to predict FP8 performance.
- **AMD Radeon.** We’re exploring Radeon support separately. The 0.6.2 package is for NVIDIA on HiveOS.

#### Installation and fee for 0.6.2 Beta

Version 0.6.2 Beta reserves 1% of each GPU’s active time for the mandatory developer fee, including switching. The developer worker uses your pool server and port.

[Download](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.2-beta) · [HiveOS setup](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/README.md#install-on-hiveos) · [Upgrade from an earlier 0.6.2](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/HIVEOS.md#upgrade) · [Fee details](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md) · [Report an issue](https://github.com/PhaaNtazm/NovaMiner-Releases/issues)

## Русский

### 24 декабря 2026 · [NovaMiner 0.6.3 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.3-beta)

Комиссия разработчика в этой сборке составляет **0%**. NovaMiner не резервирует время GPU для разработчика, не выполняет задания в его пользу и не переключается на его воркер. У пула может быть своя комиссия.

Мы установили подписанный пакет локально на двух ригах HiveOS и подтвердили работу с пулом на RTX 3060, RTX 3070 и RTX 3070 Laptop. [Опубликованные замеры](BENCHMARKS.md) относятся к прежним ревизиям.

[В 0.6.2 Beta сохраняется комиссия разработчика 1%](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md). [Обновите установщик и проверьте запущенную версию](HIVEOS.md#обновление). Сохраните старый полётный лист и начните с привычных частот. Так вы сможете сравнить одну карту при одинаковых настройках.

#### Результаты пользователей

Особенно интересны данные по RTX 40 и 50. Сверьте [совместимость](COMPATIBILITY.md) и [поделитесь результатами](https://github.com/PhaaNtazm/NovaMiner-Releases/issues) по одной строке на каждую конфигурацию.

`Модель и память GPU · версия NovaMiner и начало SHA-256 архива · ядро/память, МГц · смещения ядра/памяти, МГц · PL, Вт или Auto · TH/s · фактическая мощность платы, Вт`

Не указывайте кошельки, имена воркеров и данные доступа. Не прикладывайте полные журналы. При проблеме с запуском добавьте версию драйвера и обезличенный текст ошибки.

[Установка](README.ru.md#установка-в-hiveos) · [0.6.3 Beta · 0%](DEVFEE.md) · [Проверка пакета](SECURITY.md#verification)

### 24 декабря 2026 · Следующая бета

> На момент анонса следующая бета ещё находилась в разработке. Запись о выпуске приведена выше.

В следующей бета-версии NovaMiner для Pearl мы планируем снизить **комиссию разработчика до 0%**. Хотим полностью убрать переключения на воркер разработчика и резерв времени GPU. Комиссии пула по-прежнему определяет сам пул.

Пакет ещё в разработке. Если у вас 0.6.2 Beta, в ней действуют [прежние условия с 1%](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md). Сохраните текущий полётный лист и установщик для отката.

### 23 декабря 2026 · NovaMiner 0.6.2 Beta для Pearl

Мы разрабатываем NovaMiner для добычи Pearl (PRL) на видеокартах NVIDIA в HiveOS. Для настольной RTX 3070 и RTX 3070 Laptop мы сравнили по два варианта разгона в HiveOS.

#### Результаты на PearlHash

Все пять замеров сделаны на [предыдущей ревизии 0.6.2 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/BENCHMARKS-0.6.2.md). В публичной сборке изменился получатель комиссии, а вычислительные ядра остались прежними. На этой сборке мы ещё не повторяли замеры из таблицы.

| Видеокарта | Ядро / память, МГц | Смещение ядра, МГц | PL, Вт | TH/s | Потребление платы, Вт | GH/Дж |
|---|---:|---:|---:|---:|---:|---:|
| RTX 3060 12 ГБ | 1800 / 810 | +300 | 100 | 51,71 | 89,69 | 576,53 |
| RTX 3070 8 ГБ | 1695 / 810 | +200 | 140 | 79,75 | 120,00 | 664,57 |
| RTX 3070 8 ГБ | 1860 / 810 | +200 | 150 | 87,21 | 146,72 | 594,40 |
| RTX 3070 Laptop 8 ГБ | 1680 / 810 | +270 | Auto | 69,11 | 68,43 | 1009,91 |
| RTX 3070 Laptop 8 ГБ | 1740 / 810 | +225 | Auto | 71,51 | 74,67 | 957,69 |

Частоты и лимиты мощности мы задавали в HiveOS. На каждой модели RTX 3070 обе настройки проверили с одним и тем же полётным листом. Вычислительное ядро для каждой карты майнер подбирал сам.

PL обозначает лимит мощности. В столбце «Потребление платы» указаны фактические показания. Auto означает, что лимит в HiveOS мы не задавали. Смещение памяти во всех случаях составляло 0 МГц.

#### Что изменилось по сравнению с 0.6.1

Если при запуске карта показывает 0 TH/s, теперь можно увидеть, чем занят майнер. Он может выполнять калибровку, проверять работу карты или ждать запуска клиента. В диагностике видно, какое ядро выбрано для каждой карты и использовал ли майнер результат предыдущего подбора. При локальном сбое NovaMiner может возобновить добычу на одной карте, пока остальные продолжают работать.

#### Направления работы на момент выпуска

- **RTX 40 и 50.** Сравниваем вычислительные ядра при одинаковых частотах. Ищем варианты, которые одновременно повышают хешрейт и энергоэффективность. Поддержка этих серий и остальных совместимых RTX 30 за пределами таблицы пока экспериментальная.
- **Pearl V4 и FP8.** Версия 0.6.2 Beta работает с V3. Её результаты не позволяют прогнозировать скорость на FP8.
- **AMD Radeon.** Отдельно изучаем поддержку Radeon. Пакет 0.6.2 предназначен для NVIDIA в HiveOS.

#### Установка и комиссия в 0.6.2 Beta

В версии 0.6.2 Beta на обязательную комиссию разработчика отводится 1% активного времени каждой карты с учётом переключений. Воркер разработчика использует тот же сервер и порт пула, что и ваш воркер.

[Скачать](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.2-beta) · [Установить в HiveOS](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/README.ru.md#установка-в-hiveos) · [Обновить предыдущую 0.6.2](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/HIVEOS.md#upgrade) · [Условия комиссии](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md) · [Сообщить об ошибке](https://github.com/PhaaNtazm/NovaMiner-Releases/issues)
