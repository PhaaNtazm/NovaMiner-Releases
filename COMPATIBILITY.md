# NovaMiner 0.5.7 · GPU selection · Выбор карт

| Device reported by driver | Status | Eco | Balanced | Performance |
|---|---|---:|---:|---:|
| GeForce RTX 3060 12 GB | Eligible / Предварительно подходит | 1440 | 1800 | 1845 |
| GeForce RTX 3070 | Eligible / Предварительно подходит | 1320 | 1650 | 1710¹ |
| GeForce RTX 3070 Laptop GPU | Eligible / Предварительно подходит | 1470 | 1560 | 1680 |
| GeForce RTX 3060 Ti, RTX 3070 Ti | Offline candidates / Пока отключены | — | — | — |
| Other GPUs / Остальные модели | Disabled / Отключены | — | — | — |

The flight sheet runs R1226. The table describes eligibility for self-checks, with no speed or stability claims. Values are core targets in MHz. The default `hive` keeps existing settings. The three optional profiles request memory up to 810 MHz and honor lower Hive locks. ¹Desktop RTX 3070 Performance retains an existing fixed clock up to 1860 MHz. No automatic search for maximum clocks.

Полётный лист использует R1226. Таблица отражает предварительный отбор для самопроверки. Стабильность и скорость требуют замера на каждой конфигурации. Указаны частоты ядра в МГц. По умолчанию `hive` сохраняет настройки Hive. В трёх дополнительных профилях память ограничивается частотой до 810 МГц. Приоритет у более низких фиксаций Hive. ¹На настольной RTX 3070 профиль Performance сохраняет ранее зафиксированную частоту ядра до 1860 МГц. Автоподбора разгона нет.

## Mixed rigs · Смешанные риги

Use 1–16 compatible, available GPUs per instance. Use the decimal PCI bus, so `0A:00.0` maps to `10`. Exclude disabled and busy cards. The slot limit is a software limit.

Выберите от 1 до 16 совместимых свободных карт. Указывайте десятичный номер шины PCI. Адрес `0A:00.0` соответствует шине `10`. Исключите отключённые и занятые карты. 16 — ограничение программы. Подтверждение работы на таком числе физических карт требует отдельного испытания.

```json
{"profile":"performance","gpu_buses":[1,2,4,5,6],"overrides":{"5":"balanced"}}
```

This example assigns Balanced to bus 5 and Performance to the other four selected cards. An unsupported or absent card explicitly requested by bus prevents startup. Automatic selection skips models outside the supported list.

Пример задаёт Balanced для шины 5, Performance для остальных четырёх выбранных карт. Если указать неподдерживаемую или отсутствующую карту явно, запуск прервётся. При автоматическом выборе неподдерживаемые модели пропускаются.

## Beta checks · Границы беты

The GPU model screen is preliminary. The runtime requires compute capability 8.6, a supported device configuration and passed self-tests. Check each system separately. GPU temperature must remain below 65 °C, reported junction temperature below 85 °C and desktop 3070 fan speed at or below 80%. Each board must draw less than 220 W. Aggregate board power must remain below the sum of 155 W per desktop 3070, 97 W per 3070 Laptop and 102 W per 3060. These are beta checks. The miner leaves power limits in Hive.

Проверка модели предварительная. Требуются архитектура 8.6, поддерживаемая конфигурация и успешная самопроверка. Пороги беты для ядра ниже 65 °C, для доступного датчика перехода ниже 85 °C, для вентилятора настольной 3070 до 80%. Для каждой платы показания должны быть ниже 220 Вт. Суммарная мощность плат должен быть ниже суммы из 155 Вт на 3070, 97 Вт на 3070 Laptop и 102 Вт на 3060. Это пределы внутренней проверки. Майнер не меняет лимиты мощности.

## Offline inventory · Проверка CSV

Save the NVIDIA inventory outside the kit folder on the target rig. Read the resulting file on a trusted machine with the verified kit. The second command has no GPU dependency.

На риге сохраните таблицу NVIDIA за пределами папки комплекта. Проверьте полученный файл на доверенном компьютере с проверенным комплектом. Для второй команды видеокарта не нужна.

```sh
nvidia-smi --query-gpu=index,name,pci.bus_id,compute_cap,memory.total --format=csv,noheader,nounits > ../inventory.csv
python3 -IB preflight.py --inventory ../inventory.csv
```

Five fields in order, without headers or units. Пять полей по порядку без заголовков и единиц измерения — индекс, полное имя модели, адрес PCI, вычислительная совместимость CUDA, объём памяти в МиБ.

```csv
0,NVIDIA GeForce RTX 3070,00000000:0A:00.0,8.6,8192
1,NVIDIA GeForce RTX 3060,00000000:0B:00.0,8.6,12288
```

A 3060 must report at least 11,000 MiB. RTX 3060 Ti and 3070 Ti appear only in diagnostics. Passing the preliminary Ti checks for compute capability 8.6 and 7,168 MiB of memory never enables mining. A device check is still required.

Для RTX 3060 драйвер должен показать от 11 000 МиБ. RTX 3060 Ti и RTX 3070 Ti доступны только для диагностики. Даже если они проходят предварительные проверки на совместимость CUDA 8.6 и 7 168 МиБ памяти, запуск майнинга на них отключён. Включение Ti в список для запуска прервёт старт.
