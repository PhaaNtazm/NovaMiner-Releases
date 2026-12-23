# HiveOS · NovaMiner 0.6.2 Beta

[Installation](README.md#install-on-hiveos) · [Установка](README.ru.md#установка-в-hiveos) · [License / Лицензия](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/main/BETA.md) · [Commission / Комиссия](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/main/DEVFEE.md) · [Limits / Ограничения](COMPATIBILITY.md)

## Package

[Verify signature and checksums / Проверить подпись и суммы](SECURITY.md#signature--подпись) · [Upgrade / Обновление](#upgrade) · [Rollback / Откат](#rollback--откат)

**Miner name / Имя майнера** — `novaminer062beta`

**Installation URL / Установочный URL**

```text
https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.2-beta/novaminer062beta-0.6.2.tar.gz
```

The developer fee is mandatory. Its budget is 1% of each GPU’s active time, including switching. `NovaMiner-dev` uses the same pool server and port.  
Бюджет обязательной комиссии разработчика составляет 1% активного времени каждой карты с учётом переключений. Воркер `NovaMiner-dev` использует тот же сервер и порт пула.

## Fields

Save the current flight sheet and keep its installer. Choose PEARL and your public address. Select **Pool → Configure in miner** and **Miner → Custom → Setup Miner Config**. Keep the installer compressed.  
Сохраните действующий лист и его установщик. Выберите PEARL и свой публичный адрес. Укажите **Пул → Настроить майнер** и **Майнер → Custom → Настроить**. Архив оставьте сжатым.

| HiveOS | Value / Значение |
|---|---|
| Miner name / Имя майнера | `novaminer062beta` |
| Hash algorithm / Алгоритм | `pearlhash` |
| Wallet and worker / Кошелёк и воркер | `%WAL%.%WORKER_NAME%` |
| Pool URL / Адрес пула | One TCP endpoint / Один адрес TCP `host:port` |
| Pass / Пароль | `x` |
| TLS | Off / Выключен |
| Extra config arguments / Дополнительные параметры | `hive` or [one GPU / одна карта](#gpu_buses) |

## Mixed rigs · Смешанные риги

By default `hive` keeps your clock settings and selects all compatible GPUs. Before applying the sheet, select a single card on a mixed rig.  
По умолчанию `hive` сохраняет частоты и выбирает все совместимые карты. На смешанном риге до применения листа выберите одну карту.

### gpu_buses

**Select one GPU first · Начните с одной карты**

List the GPU names and PCI addresses. Use the bus number between the first two colons, in decimal. For example, `00000000:0A:00.0` maps to `10`. Replace `10` below with your GPU’s bus, then paste the JSON into **Extra config arguments** in place of `hive`.

Сверьте названия карт и адреса PCI. Переведите номер шины между первым и вторым двоеточиями из шестнадцатеричного вида в десятичный. Например, для `00000000:0A:00.0` нужен номер `10`. Замените `10` в примере номером своей карты. Поместите JSON в **Дополнительные параметры** вместо `hive`.

```sh
nvidia-smi --query-gpu=name,pci.bus_id --format=csv
```

```json
{"profile":"hive","gpu_buses":[10]}
```

Use 1–16 distinct bus numbers. Without `gpu_buses`, compatible experimental cards are also selected. Check rig-wide watchdog thresholds before using only a subset. Keep protections active. If the expected rate is too low for the watchdog, use a separate rig.

Допустимы 1–16 разных номеров шин. Без `gpu_buses` в работу попадут и совместимые экспериментальные карты. При выборе части карт проверьте порог watchdog для всего рига. Оставьте защиту включённой. Если ожидаемая скорость ниже порога, используйте отдельный риг.

When setting a custom worker as well, keep both options in the same JSON object.  
Если также задаёте имя воркера, объедините оба параметра в одном JSON.

## Wallet and worker · Кошелёк и воркер

Use your public PEARL address. Keep seed phrases and private keys out of flight sheets. Use a single compatible Pearl Stratum TCP endpoint as `host:port` or `stratum+tcp://host:port`. Pass can be blank or `x`. Traffic is unencrypted. TLS, account passwords and lists of fallback servers are unsupported.

Используйте публичный адрес PEARL. Не вводите в полётный лист фразу восстановления или приватные ключи. Для Pearl Stratum TCP укажите один адрес в виде `host:port` или `stratum+tcp://host:port`. Пароль можно оставить пустым или поставить `x`. Трафик не шифруется. TLS, пароли учётных записей и списки резервных серверов не поддерживаются.

| Payout / Выплата | Saved wallet / Кошелёк в HiveOS | Template / Шаблон |
|---|---|---|
| PEARL | PEARL address / Адрес PEARL | `%WAL%.%WORKER_NAME%` |
| PEARL + NOCK¹ | PEARL address / Адрес PEARL | `%WAL%+NOCK_ADDRESS.%WORKER_NAME%` |
| PEARL + NOCK¹ | PEARL + NOCK already joined with `+` / Оба адреса через `+` | `%WAL%.%WORKER_NAME%` |

¹ Only on pools that support this suffix. Replace `NOCK_ADDRESS` with your own public Nockchain address. Use a single `+` with no spaces. Check the [pool guide](https://pearl.luckypool.io/how-to-mine) for the applicable format.

¹ Только для пулов, поддерживающих этот суффикс. Замените `NOCK_ADDRESS` своим публичным адресом Nockchain. Поставьте один знак `+` без пробелов. Сверьте формат в [инструкции пула](https://pearl.luckypool.io/how-to-mine).

## Worker name · Имя воркера

Use 1–48 ASCII letters, digits, hyphens or underscores. If your rig name contains spaces, set **Extra config arguments** as shown below and remove `.%WORKER_NAME%` from the wallet template. Each GPU appends its decimal PCI bus, for example `rig01-b3`.

Допустимы 1–48 латинских букв, цифр, дефисов и подчёркиваний. Если имя рига содержит пробелы, введите в **Доп. параметры конфигурации** следующий JSON и удалите `.%WORKER_NAME%` из шаблона. Каждая карта добавит номер шины PCI, например `rig01-b3`.

```json
{"profile":"hive","worker":"rig01"}
```

With the example bus selected / Для одной карты из примера

```json
{"profile":"hive","worker":"rig01","gpu_buses":[10]}
```

## LuckyPool

Use the [pool wizard](https://pearl.luckypool.io/how-to-mine) for the TCP endpoint. Each GPU opens a separate connection. At a port boundary, including 1000 TH/s, ask the pool which connection rate to use. Configure one endpoint. There is no automatic failover.

Выберите TCP-сервер и порт в [мастере пула](https://pearl.luckypool.io/how-to-mine). Каждая карта открывает отдельное соединение. На границе диапазонов, включая 1000 TH/s, уточните у пула, какую скорость учитывать при выборе порта. Укажите один адрес. Автоматического переключения серверов нет.

## Startup · Запуск

Stop the previous miner and wait for clock restoration. Apply the saved configuration to one rig. The first launch without a cache may show `n/a` in HiveOS. Check each selected PCI bus and wait for a positive rate on every selected card. Confirm temperatures and the worker name in the pool dashboard. If failures repeat, temperatures rise past the limits or sensors stop reporting, stop the miner. Check cooling, clocks, drivers and file integrity before restarting. Keep safeguards enabled.

Остановите прежний майнер и дождитесь возврата частот. Примените подготовленный лист к одному ригу. При первом запуске без кэша в HiveOS возможно `n/a`. Сверьте выбранные шины PCI и дождитесь положительной скорости каждой выбранной карты. Проверьте температуры и имя воркера в панели пула. При повторных сбоях, перегреве или потере данных датчиков остановите майнер. Перед перезапуском проверьте охлаждение, частоты, драйвер и целостность файлов. Оставьте защиту включённой.

## Upgrade

**Replacing a cached 0.6.2 Beta · Переход с локальной 0.6.2 Beta**

The miner name, version and archive filename are unchanged. The developer fee recipient has changed. A running copy uses its original recipient until you replace the package. The old archive may also have a valid signature.

У обеих ревизий совпадают имя майнера, версия и имя архива. Получатель комиссии изменился. До замены пакета запущенная копия использует прежнего получателя. Подпись старого архива тоже может быть действительной.

1. Save the original sheet, its exact archive, signatures and signed checksums outside the installation and download cache. Check which sheet HiveOS will apply. A saved cloud sheet can still point to the earlier package.
2. On a copy, set **Miner name and Installation URL** together. Keep your wallet, pool and clocks. Verify the new archive and its signed list. A local 0.6.2 Beta may have the same version or filename. Changing the sheet alone does not confirm replacement.
3. Stop the miner and complete [clock recovery](#rollback--откат). Compare the cached archive with the new verified file. Move the old `novaminer062beta` directory, cached installer and `downloads/novaminer062beta.url`, if present, together to a rollback folder outside `/hive/miners/custom`. Place the new verified installer in `/hive/miners/custom/downloads/` and use HiveOS `custom-get` with the exact Installation URL above for a clean install. Reapplying a sheet can reuse old files. Keep unrelated downloads and recovery files intact. Do not copy startup data from the earlier installation.
4. [Check the installed files](#installed-files) against the new archive before applying the sheet. A missing download cache is normal on a fresh system. If any file differs, keep the miner stopped and check the package and installation.
5. Apply the sheet only after these checks. Compare the `NovaMiner-dev` recipient shown at startup with the [updated fee terms](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/main/DEVFEE.md). Check your worker on the pool. Stop if anything differs.

**Кэш и замена пакета**

1. Сохраните старый лист, соответствующий архив, подписи и список сумм вне установки и кэша загрузок. Проверьте, какой лист применит HiveOS. Сохранённый в облаке лист может указывать на прежний пакет.
2. В копии листа задайте **имя майнера и установочный URL** вместе. Сохраните кошелёк, пул и частоты. Проверьте новый архив и подписанный список. У локальной 0.6.2 Beta могут совпадать версия или имя файла. Изменение листа само по себе не подтверждает замену.
3. Остановите майнер и завершите [возврат частот](#rollback--откат). Сравните архив в кэше с новым проверенным файлом. Перенесите прежний каталог `novaminer062beta`, установщик из кэша и `downloads/novaminer062beta.url`, если они есть, в одну папку отката за пределами `/hive/miners/custom`. Поместите новый проверенный архив в `/hive/miners/custom/downloads/` и выполните чистую установку через `custom-get` с точным установочным URL выше. Повторное применение листа может оставить старые файлы. Сохраните остальные загрузки и файлы восстановления. Не переносите данные запуска GPU из прежней установки.
4. Перед возобновлением работы [сверьте установленные файлы](#installed-files) с новым архивом. На новой системе кэш загрузок может отсутствовать. При расхождении оставьте майнер остановленным и проверьте пакет и установку.
5. Применяйте лист только после успешной проверки. Сверьте получателя `NovaMiner-dev` при запуске с [новыми условиями комиссии](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/main/DEVFEE.md). Проверьте свой воркер на пуле. При несовпадении остановите майнер.

## Installed files

**Проверка установленных файлов**

First [verify the release signature and checksums](SECURITY.md#signature--подпись). In the directory with the verified installer, compare the cached archive, the installed manifest and every listed file. A missing download cache is acceptable. Stop on any mismatch. Keep the saved sheet and original package. Reinstall from the [release](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.2-beta) after shutdown and clock recovery.

Сначала [проверьте подпись и контрольные суммы](SECURITY.md#signature--подпись). Из каталога с проверенным установщиком на риге сравните архив в кэше, установленный список сумм и каждый файл из него. Отсутствие скачанного архива в кэше допустимо. При несовпадении остановите майнер. Сохраните исходный пакет и полётник. После возврата частот повторите установку со [страницы выпуска](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.2-beta).

```sh
(
  set -eu
  archive='novaminer062beta-0.6.2.tar.gz'
  cache="/hive/miners/custom/downloads/$archive"
  installed='/hive/miners/custom/novaminer062beta'
  if [ -e "$cache" ]; then cmp "$archive" "$cache"; fi
  tar -xOzf "$archive" 'novaminer062beta/SHA256SUMS' | cmp - "$installed/SHA256SUMS"
  cd "$installed"
  sha256sum -c SHA256SUMS
)
```

## Rollback · Откат

Choose **Stop miner**, wait for all clients to exit, confirm the original clocks and check `/run/novaminer062beta/clock-undo.json`. If present, let this version complete recovery. Keep the journal intact. After recovery, verify the saved installer against its original signed list, restore the matching cached archive, URL record and installation, then apply the saved sheet. Confirm the previous fee recipient and your pool worker. If the old URL now serves a different file, use the saved original archive.

Нажмите **Stop miner**, дождитесь остановки всех клиентов, сверьте исходные частоты и проверьте наличие `/run/novaminer062beta/clock-undo.json`. Если файл существует, завершите восстановление в текущей версии. Сохраните журнал. После восстановления проверьте сохранённый установщик по исходному подписанному списку, верните соответствующие ему архив в кэше, файл URL и каталог установки, затем примените прежний лист. Сверьте прежнего получателя комиссии и свой воркер на пуле. Если прежний URL ведёт на другой файл, используйте сохранённый исходный архив.

Never overwrite an active installation. After restoring the previous sheet, confirm the worker and clocks. For rollback to [0.6.1 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.1-beta), keep its original `novaminer061beta` package and matching URL. Its embedded README.txt contains obsolete 0.6.0 instructions.

Не перезаписывайте работающую установку. После возврата прежнего листа проверьте воркера и частоты. Для отката на [0.6.1 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.1-beta) сохраните её пакет `novaminer061beta` и соответствующий URL. Внутри этого старого архива README.txt содержит устаревшие указания для 0.6.0.
