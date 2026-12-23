# NovaMiner 0.6.2 Beta · NVIDIA

[Install](README.md#install-on-hiveos) · [Установка](README.ru.md#установка-в-hiveos) · [Results by version / Результаты по версиям](BENCHMARKS.md) · [HiveOS](HIVEOS.md#gpu_buses)

[0.6.2 Beta · Release / Выпуск](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.2-beta)

[0.6.2 Beta · Earlier revision / Предыдущая ревизия](BENCHMARKS-0.6.2.md) · [0.6.1 Beta](BENCHMARKS-0.6.1.md) · [0.6.0 archive / Архив 0.6.0](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.6.1-beta/BENCHMARKS.md)

**HiveOS x86-64 · CUDA Compute Capability 8.6, 8.9, 12.0 · 1–16 GPUs**

| GPU | Support / Поддержка | Eco | Balanced | Performance |
|---|---|---:|---:|---:|
| RTX 3060 12 GB | Beta | 1440 | 1800 | 1845 |
| RTX 3070 8 GB | Beta | 1320 | 1650 | 1710¹ |
| RTX 3070 Laptop 8 GB | Beta | 1470 | 1560 | 1680 |
| Other compatible RTX 30 and RTX 40 | Experimental / Экспериментальная | — | — | — |
| **GeForce RTX 50 · Blackwell** | **Experimental / Экспериментальная** | — | — | — |

The default `hive` profile preserves Hive clocks. Use it for mixed rigs and experimental cards. Other profiles are optional and available only for the first three models. The table gives core clock targets in MHz. These profiles request up to 810 MHz memory and respect lower existing locks. ¹For the desktop RTX 3070, Performance keeps an existing core lock up to 1860 MHz.

По умолчанию профиль `hive` сохраняет частоты HiveOS. Используйте его для смешанных ригов и экспериментальных моделей. Режимы `eco`, `balanced` и `performance` доступны только для первых трёх моделей. В таблице приведены целевые частоты ядра в МГц. Эти режимы запрашивают до 810 МГц по памяти и учитывают более низкие фиксации частот. ¹Для настольной RTX 3070 режим Performance сохраняет ранее установленную частоту ядра до 1860 МГц.

Startup requires a compatible NVIDIA driver, usable GPU resources, valid telemetry and a successful self-check. Support for a GPU architecture does not guarantee every board will run. This release covers HiveOS only. AMD and Windows builds are separate.

Для запуска нужны совместимый драйвер NVIDIA, достаточные ресурсы GPU, рабочие датчики и успешная самопроверка. Совместимость архитектуры не гарантирует запуск на каждой плате. В этот выпуск входит только версия для HiveOS с NVIDIA.

[Select one GPU before applying the sheet / Выберите одну карту до применения листа](HIVEOS.md#gpu_buses) · [System requirements / Системные требования](SECURITY.md#requirements--требования)

The mandatory developer fee uses a budget of 1% of each GPU’s active time, including switching. The developer worker uses your pool server and port.  
Бюджет обязательной комиссии разработчика составляет 1% активного времени каждой карты с учётом переключений. Воркер разработчика использует тот же сервер и порт пула. [Fee terms / Условия комиссии](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/main/DEVFEE.md)

## Operating limits · Ограничения

The miner may stop at these limits. Allow a safety margin when choosing settings. Keep cooling and hardware protections active.

При выходе за эти пределы майнер может остановиться. В таблице указаны пороги защиты. Оставляйте охлаждение и аппаратные защиты включёнными.

| Sensor or GPU / Датчик или модель | Limit / Порог |
|---|---|
| RTX 3060 12 GB, 3070, 3070 Laptop, 3080 10/12 GB, 4080, 5070 Ti, 5080, 5090 | GPU ≤ 64 °C |
| RTX 4070, 4090, other unprofiled cards / остальные карты без отдельного профиля | GPU ≤ 75 °C |
| Junction, if reported / Температура перехода при наличии датчика | < 85 °C |
| Desktop RTX 3070 fan / Вентилятор настольной RTX 3070 | ≤ 80% |

For the first three models combined, total board draw must stay below the sum of their allowances. Each GPU must also stay below 220 W.

На трёх основных моделях суммарная мощность должна быть ниже суммы допусков для этих карт. Каждая из них должна потреблять менее 220 Вт.

The allowances below are contributions to a combined protection threshold. Set PL separately.  
Значения ниже определяют общий порог защиты. PL настраивается отдельно.

| GPU | Per-card allowance / Вклад в общий лимит |
|---|---:|
| RTX 3060 12 GB | 102 W |
| RTX 3070 8 GB | 155 W |
| RTX 3070 Laptop 8 GB | 97 W |

Other GPUs require a readable power limit and board draw no greater than 101% of that limit. The following models also have maximum configured power limits.

На остальных картах нужен читаемый лимит мощности. Потребление платы должно быть в пределах 101% этого лимита. Для перечисленных ниже моделей также ограничен сам заданный лимит.

| GPU | Maximum PL / Максимальный PL |
|---|---:|
| RTX 3080 10 GB / 12 GB | 320 / 350 W |
| RTX 4070 / 4080 / 4090 | 215 / 320 / 450 W |
| RTX 5070 Ti / 5080 / 5090 | 300 / 360 / 600 W |
