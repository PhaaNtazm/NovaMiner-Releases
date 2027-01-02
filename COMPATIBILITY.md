# NovaMiner · Pearl V3 · NVIDIA

[Русский](#русский) · [English](#english) · [HiveOS](HIVEOS.md) · [Linux](LINUX.md) · [Замеры / Results](BENCHMARKS.md)

## Русский

**0.7.1 Beta** предназначена для Pearl V3 на NVIDIA. [Сравнения с 0.7.0](BENCHMARKS.md#русский) проводились на отдельных опытных сборках. По ним нельзя судить о скорости итогового архива.

[Проверьте именно свою карту](HIVEOS.md#gpu_buses). У разных карт в HiveOS должны различаться номера шин. В [Linux](LINUX.md#gpu) используйте полные UUID.

**Для нового варианта** нужны RTX 3060 12 ГБ (28 SM), RTX 3070 Laptop 8 ГБ (40 SM) или RTX 5090 32 ГБ (170 SM). На остальных поддерживаемых картах и при резервном выборе сохраняется вычислительный вариант 0.7.0.

**HiveOS, 0.7.0 Beta, ревизия `b61a8faa`.** На пуле проверены десять плат трёх моделей — RTX 3060 12 ГБ, RTX 3070 8 ГБ и RTX 3070 Mobile 8 ГБ. У настольной 3070 — 46 SM, у Mobile — 40 SM. Драйвер может показывать `NVIDIA GeForce RTX 3070 Laptop GPU` даже на плате настольного формата. [Результаты под Linux](BENCHMARKS.md#русский) относятся к указанным там ревизиям.

NovaMiner проверяет карты NVIDIA с вычислительными возможностями CUDA 8.6, 8.9 и 12.0. Для конкретной платы важны свободная память, драйвер и результат проверки на устройстве. Совпадение поколения не гарантирует запуск. Для GTX 10 и RTX 20 в этом комплекте нет совместимого варианта. AMD, Windows и Pearl V4/FP8 сюда не входят.

### Перед первым запуском

Linux x86-64 или HiveOS, процессор с SSE4.1, совместимый драйвер NVIDIA, `nvidia-smi`, NVML и `libcrypto.so.3` либо `libcrypto.so.1.1`. Нужен системный CPython 3.8 или новее с обычным GIL и поддержкой расширений ABI3, в HiveOS по пути `/usr/bin/python3`. Для восстановления нужны `memfd_create`, `MFD_ALLOW_SEALING`, `fcntl` и `pread` с разрешением на их использование. Ядро Linux должно поддерживать операции `F_ADD_SEALS` и `F_GET_SEALS`. Наличие одноимённых констант в Python не обязательно.

До настройки выполните [проверку Linux](LINUX.md#commands) или [проверку установщика HiveOS](HIVEOS.md#installed-files) в соответствующем каталоге. Версии Python недостаточно. При ошибке `memfd` или `fcntl seals` проверьте системный CPython и разрешения среды. Не обходите отказ. Архивы, внешние суммы и распакованные уведомления держите вне каталога программы. Дополнительный файл в нём может помешать проверке.
### Limits

**Пределы и защита.** До нагрузки проверьте пределы производителя конкретной платы и прошивки, ограничения владельца и площадки, охлаждение, лимиты мощности и защиту. Для GPU, hotspot и памяти действуют свои пределы. Запас до предела отличается от температуры датчика. Если рабочая граница или обязательный датчик неизвестны, запускать нагрузку нельзя.
Более строгие условия задаются до настройки через `NOVA_OWNER_LIMITS`. Нужен абсолютный путь к проверенному файлу JSON за пределами установки. В файле укажите каждую выбранную карту по полному UUID и применимые ограничения `gpu_c`, `memory_c` в целых °C и `power_w` в ваттах. Файл может только ужесточить пределы. После изменения условий остановите программу и повторите проверку.

## English

**0.7.1 Beta** mines Pearl V3 on NVIDIA GPUs. The [comparisons with 0.7.0](BENCHMARKS.md#english) used individual test builds. They do not establish the performance of the release archive.

[Check the exact GPU](HIVEOS.md#gpu_buses). HiveOS requires distinct bus numbers. In [Linux](LINUX.md#gpu), use full UUIDs.

**The updated paths** target the RTX 3060 12 GB (28 SMs), RTX 3070 Laptop 8 GB (40 SMs) and RTX 5090 32 GB (170 SMs). Other supported GPUs and the fallback use the 0.7.0 implementation.

**HiveOS, 0.7.0 Beta, revision `b61a8faa`.** Pool tests covered ten boards across three models — RTX 3060 12 GB, RTX 3070 8 GB and RTX 3070 Mobile 8 GB. The desktop 3070 has 46 SMs and the Mobile has 40. A desktop board with a mobile chip can appear as `NVIDIA GeForce RTX 3070 Laptop GPU`. [Linux results](BENCHMARKS.md#english) apply to the revisions shown there.

NovaMiner checks NVIDIA GPUs with CUDA compute capability 8.6, 8.9 or 12.0. Compatibility depends on the board, free memory, driver and on-device checks. A matching GPU generation alone does not guarantee a successful start. This package has no compatible path for GTX 10 or RTX 20 cards. AMD, Windows and Pearl V4/FP8 are outside its scope.

### Before first use

Linux x86-64 or HiveOS, a CPU with SSE4.1, a compatible NVIDIA driver, `nvidia-smi`, NVML and either `libcrypto.so.3` or `libcrypto.so.1.1`. Use system CPython 3.8 or later with the standard GIL and ABI3 extension support, at `/usr/bin/python3` on HiveOS. Recovery requires working `memfd_create`, `MFD_ALLOW_SEALING`, `fcntl`, `pread` and permission to use them. The Linux kernel must support both `F_ADD_SEALS` and `F_GET_SEALS`. Python doesn’t have to expose constants with those names.

Before setup, run the [Linux check](LINUX.md#commands) or [HiveOS installer check](HIVEOS.md#installed-files) in the corresponding directory. The Python version alone is insufficient. For a `memfd` or `fcntl seals` error, check the system CPython build and runtime permissions. Do not bypass the failure. Keep archives, external checksum files and extracted notices outside the program directory. An extra file there can cause verification to fail.
### Operating limits

Before applying load, check the manufacturer’s operating limits for your board and firmware, owner and platform restrictions, cooling, power limits and protections. GPU, hotspot and memory sensors have distinct limits. Thermal headroom is a relative reading. Do not start a workload if an operating limit or a required sensor is unknown.
For stricter limits, set `NOVA_OWNER_LIMITS` before configuration to the absolute path of a verified JSON file outside the installation. Include the full UUID of each selected GPU and the applicable `gpu_c` and `memory_c` limits in whole °C and `power_w` in watts. The file can only tighten limits. If conditions change, stop the program and repeat the checks.
