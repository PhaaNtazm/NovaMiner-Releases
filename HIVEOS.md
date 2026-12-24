# HiveOS · NovaMiner 0.6.3 Beta

[0.6.2 Beta · previous instructions / прежняя инструкция](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/HIVEOS.md) · [0.6.2 Beta · 1%](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md)

[README EN](README.md#install-on-hiveos) · [README RU](README.ru.md#установка-в-hiveos) · [License / Лицензия](BETA.md) · [0.6.3 Beta · 0%](DEVFEE.md) · [Limits / Ограничения](COMPATIBILITY.md)

## Package

[Release page · Страница выпуска v0.6.3-beta](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.3-beta) · [Verify before installing / Проверка](SECURITY.md#signature--подпись) · [Upgrade](#upgrade) · [Обновление](#обновление) · [Rollback / Откат](#rollback--откат)

### Copy flight sheet · Скопировать полётный лист

**0.6.3 Beta · PearlHash · NVIDIA · 0% developer fee / комиссия разработчика 0%**. Pool fees are separate. Условия пула действуют отдельно.

**EN** · Copy the **entire block below** with the copy button. In your farm, choose **Flight Sheets → Import from Clipboard** and select **your own PEARL wallet**. The archive URL is already included.

**RU** · Скопируйте **весь блок ниже** кнопкой копирования. В ферме откройте **Flight Sheets → Import from Clipboard** и выберите **свой кошелёк PEARL**. Ссылка на архив уже внутри.

```json
{
  "name": "NovaMiner 0.6.3 Beta - PEARL",
  "isFavorite": false,
  "items": [
    {
      "coin": "PEARL",
      "pool_ssl": false,
      "pool_urls": [
        "de.pearl.herominers.com:1200"
      ],
      "dpool_ssl": false,
      "miner": "custom",
      "miner_alt": "novaminer063beta",
      "miner_config": {
        "url": "de.pearl.herominers.com:1200",
        "algo": "pearlhash",
        "pass": "x",
        "miner": "novaminer063beta",
        "template": "%WAL%.%WORKER_NAME%",
        "install_url": "https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.3-beta/novaminer063beta-0.6.3.tar.gz",
        "user_config": "hive"
      },
      "pool_geo": []
    }
  ]
}
```

**EN** · In the preview, the top **Pool** field may be blank. Open **Custom → Setup Miner Config → Pool URL** to check or change the server. Edit the fields in HiveOS and leave the copied JSON as it is.

**RU** · В предпросмотре верхнее поле **Пул** может остаться пустым. Адрес сервера находится в **Custom → Настроить → Адрес пула**. Проверьте или замените его прямо в форме HiveOS. Править JSON не нужно.

| Field / Поле | English | Русский |
|---|---|---|
| **Pool URL / Адрес пула** | `de.pearl.herominers.com:1200` is an example. To use another pool, enter one TCP `host:port`. Leave TLS off. Traffic is unencrypted. | `de.pearl.herominers.com:1200` — пример. Для другого пула укажите один адрес `сервер:порт` по TCP. Оставьте TLS выключенным. Трафик не шифруется. |
| **Wallet and worker / Кошелёк и воркер** | Keep `%WAL%.%WORKER_NAME%` for the HiveOS name. If the name contains spaces or you prefer a different name, use `%WAL%.rig01` and replace only `rig01` with a short name. | Для имени из HiveOS оставьте `%WAL%.%WORKER_NAME%`. Если в нём пробелы или нужно другое имя, укажите `%WAL%.rig01` и замените только `rig01` коротким именем. |
| **Installation URL / Установочный URL** | Keep the included `novaminer063beta-0.6.3.tar.gz` link. | Оставьте ссылку на архив `novaminer063beta-0.6.3.tar.gz`. |

**EN** · Save a new sheet and reopen it. Check the wallet, pool, worker and `novaminer063beta`. The `hive` profile selects **all compatible GPUs**. On a mixed rig [select one card first](#gpu_buses). Before applying, [check the signed package and cache](#installed-files) and [follow startup checks](#startup). [Manual setup](#fields) · [Help](#help).

**RU** · Сохраните новый лист и откройте его снова. Сверьте кошелёк, пул, воркер и `novaminer063beta`. Профиль `hive` выбирает **все совместимые карты**. На смешанном риге [сначала выберите одну](#gpu_buses). До применения сверьте [подписанный пакет и кэш](#installed-files) и [условия запуска](#startup). [Вручную](#fields) · [Помощь](#help).

**0% developer fee for 0.6.3 Beta.** No developer time, worker switches or developer jobs. Pool fees are separate. If you have 0.6.2 Beta, start with [Upgrade](#upgrade). It keeps its 1% fee until you switch packages.

**Комиссия разработчика в 0.6.3 Beta составляет 0%.** Нет резерва времени GPU, переключений на воркер разработчика и заданий в его пользу. Условия пула действуют отдельно. Если у вас 0.6.2 Beta, начните с [обновления](#обновление). До смены пакета в ней сохраняется 1%.

We confirmed pool mining on the GeForce RTX 3060, RTX 3070 and RTX 3070 Laptop with a local installation of the signed 0.6.3 Beta package. The clipboard check covered the preview only.

**About `README.txt`.** Both the file in the archive and the separate attachment say that hardware testing was still pending when the package was signed. We later verified that same archive on the GPUs listed above.

При локальной установке подписанного пакета 0.6.3 Beta мы подтвердили работу с пулом на GeForce RTX 3060, RTX 3070 и RTX 3070 Laptop. Для импорта из буфера обмена проверили только предпросмотр.

**О файле `README.txt`.** В архиве и в отдельном вложении осталось предупреждение о том, что на момент подписания пакета проверка на оборудовании ещё не состоялась. Позднее мы проверили именно этот архив.

## Fields

**Manual setup · Ручная настройка**

Save the current flight sheet and keep its installer. Choose PEARL and your public address. Select **Pool → Configure in miner** and **Miner → Custom → Setup Miner Config**. Keep the installer compressed.

Сохраните действующий лист и его установщик. Выберите PEARL и свой публичный адрес. Укажите **Пул → Настроить майнер** и **Майнер → Custom → Настроить**. Архив оставьте сжатым.

**Installation URL** · Direct archive link for this field only. Прямая ссылка на архив только для этого поля.

```text
https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.3-beta/novaminer063beta-0.6.3.tar.gz
```

| HiveOS | Value / Значение |
|---|---|
| Miner name / Имя майнера | `novaminer063beta` |
| Hash algorithm / Алгоритм | `pearlhash` |
| Wallet and worker / Кошелёк и воркер | `%WAL%.%WORKER_NAME%` |
| Pool URL / Адрес пула | One TCP endpoint / Один адрес TCP `host:port` |
| Pass / Пароль | `x` |
| TLS | Off / Выключен |
| Extra config arguments / Дополнительные параметры | `hive` (default if blank / по умолчанию) or [one GPU / одна карта](#gpu_buses) |

For a name with spaces, use [a short worker name](#worker-name--имя-воркера). [Check before applying](#startup).

Если в имени есть пробелы, [задайте короткое имя воркера](#worker-name--имя-воркера). [Проверка перед применением](#startup).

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

If you set the worker in Extra config arguments, put both options in the same JSON object.

Если имя воркера задано в дополнительных параметрах, объедините оба параметра в одном JSON.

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

Use 1–48 ASCII letters, digits, hyphens or underscores. For a name with spaces, use `%WAL%.rig01` in **Wallet and worker** and replace `rig01` with a short name. Alternatively, use just `%WAL%` and set **Extra config arguments** as shown below. Each GPU appends its decimal PCI bus, for example `rig01-b3`.

Допустимы 1–48 латинских букв, цифр, дефисов и подчёркиваний. Если в имени рига есть пробелы, укажите `%WAL%.rig01` в поле **Кошелёк и воркер** и замените `rig01` коротким именем. Другой вариант — оставить только `%WAL%` и задать имя в дополнительных параметрах, как показано ниже. Каждая карта добавит номер шины PCI, например `rig01-b3`.

```json
{"profile":"hive","worker":"rig01"}
```

With the example bus selected / Для одной карты из примера

```json
{"profile":"hive","worker":"rig01","gpu_buses":[10]}
```

## Help

| Symptom / Симптом | English | Русский |
|---|---|---|
| No import or missing fields / Нет импорта или полей | Copy the [full block](#package), including both outer braces, or use [manual setup](#fields). | Скопируйте [блок](#package) с обеими внешними скобками или [заполните поля вручную](#fields). |
| Empty Pool or wrong server / Поле «Пул» пустое или сервер другой | Check **Custom → Setup Miner Config → Pool URL**. If the example returns after you changed it, use [manual setup](#fields) before applying. | Сверьте **Custom → Настроить → Адрес пула**. Если после замены снова виден пример, до применения [создайте лист вручную](#fields). |
| Invalid worker / Ошибка имени | Use `%WAL%.rig01` with a [short name](#worker-name--имя-воркера). | Задайте `%WAL%.rig01` с [коротким именем](#worker-name--имя-воркера). |
| 0.6.2 or 1% / Старая версия | Stop. Check [both fields](#fields), [cache and installed files](#installed-files). Follow [Upgrade](#upgrade) and confirm 0.6.3 and 0% at startup. | Остановите майнер. Сверьте [имя и URL](#fields), [кэш и файлы](#installed-files). Пройдите [обновление](#обновление) и проверьте 0.6.3 и 0% при запуске. |

## LuckyPool

Use the [pool wizard](https://pearl.luckypool.io/how-to-mine) for the TCP endpoint. Each GPU opens a separate connection. At a port boundary, including 1000 TH/s, ask the pool which connection rate to use. Configure one endpoint. There is no automatic failover.

Выберите TCP-сервер и порт в [мастере пула](https://pearl.luckypool.io/how-to-mine). Каждая карта открывает отдельное соединение. На границе диапазонов, включая 1000 TH/s, уточните у пула, какую скорость учитывать при выборе порта. Укажите один адрес. Автоматического переключения серверов нет.

## Startup

**Before applying / До применения.** Save a copy of the old sheet, installer, signed list and signatures outside the cache. Record clocks, offsets, power and fan limits. Check the [model limits](COMPATIBILITY.md#limits), cooling, telemetry and rig watchdog for the selected cards. Stop the previous miner and wait for clock recovery.

Вне кэша сохраните копию старого листа, установщик, подписанный список и подписи. Запишите частоты, смещения, лимиты мощности и настройки вентиляторов. Сверьте [пределы модели](COMPATIBILITY.md#limits), охлаждение, датчики и порог watchdog для выбранных карт. Остановите прежний майнер и дождитесь возврата частот.

Before applying the sheet, check the signed installer and [any cached or installed files](#installed-files) for this version. Stop if they differ. Apply the sheet to one rig, [verify the installation](#installed-files) and confirm **0.6.3** in the running miner. Check PCI buses, positive rates on selected cards, temperatures and your worker at the pool. Stop if the version differs, an unexpected developer connection appears, failures recur, limits are exceeded or telemetry disappears. Keep protection enabled.

До применения листа сверьте подписанный установщик и [имеющиеся файлы этой версии в кэше и каталоге установки](#installed-files). При расхождении остановитесь. Примените лист к одному ригу. [Сверьте установку](#installed-files) и убедитесь, что запущена **0.6.3**. Проверьте шины PCI, положительную скорость выбранных карт, температуру и свой воркер на пуле. При несовпадении версии, неожиданном подключении разработчика, повторных сбоях, превышении порогов или пропаже датчиков остановите майнер. Не отключайте защиту.

During a first start, calibration and device checks can show zero until a client starts work. Follow the startup phase in the console. Check the selected kernel and whether the client reused a calibration. Keep the watchdog enabled.

При первом запуске во время калибровки и проверки карты скорость может оставаться нулевой. Следите за этапами в консоли. Проверьте выбранное ядро и использование кэша калибровки. Оставьте watchdog включённым.

## Upgrade

1. Read the new [license](BETA.md) and [fee terms](DEVFEE.md). Keep your previous installation available for rollback. For 0.6.2 follow its [shutdown and recovery instructions](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/HIVEOS.md#rollback--откат) before changing files.
2. In a copy of the sheet replace **both** the miner name and URL with the [matching pair](#fields). Keep the same wallet, pool and initial clocks. An edited sheet alone cannot identify what is running.
3. After shutdown, verify the installer against the signed list for **v0.6.3-beta**. Keep the previous archive, matching cache, URL record and installation together. Never overwrite an active installation or remove recovery records. If HiveOS reuses old files, stop and resolve the mismatch before continuing.
4. Run the [update check](#update-check) before applying the sheet. Follow [Startup](#startup). A 0.6.2 process still operates under its 1% terms even if you have downloaded the new package.

### Обновление

1. Прочитайте новую [лицензию](BETA.md) и [условия комиссии](DEVFEE.md). Сохраните прежнюю установку для отката. На 0.6.2 перед сменой файлов [завершите остановку и восстановление частот](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/HIVEOS.md#rollback--откат).
2. В копии листа замените **одновременно имя майнера и URL** [из одного выпуска](#fields). Сохраните кошелёк, пул и исходные частоты. Одного изменения листа недостаточно для проверки запущенной версии.
3. После остановки сверьте установщик с подписанным списком **v0.6.3-beta**. Храните предыдущие архив, кэш, запись URL и установку вместе. Не перезаписывайте активную установку и не удаляйте записи восстановления. Если HiveOS использует прежние файлы, остановитесь и устраните расхождение.
4. До применения листа выполните [проверку при обновлении](#update-check). Затем выполните [проверки запуска](#startup). Пока работает процесс 0.6.2, в нём действует 1%, даже если новый пакет уже скачан.

## Installed files

### Before applying the sheet · До применения листа

First [verify the signatures](SECURITY.md#signature--подпись). Use Bash. Keep the verified archive in the current directory outside the HiveOS cache. Run the two blocks separately. The first checks the archive and any cached copy. On a first install the cache and installation directory can both be absent. Stop on any error.

Сначала [проверьте подписи](SECURITY.md#signature--подпись). Используйте Bash. Оставьте проверенный архив в текущем каталоге вне кэша HiveOS. Выполняйте два блока по отдельности. Первый сверяет архив и копию в кэше, если она есть. До первой установки кэша и каталога майнера может ещё не быть. При любой ошибке остановитесь и устраните причину.

```sh
(
  set -euo pipefail
  archive='novaminer063beta-0.6.3.tar.gz'
  test -f "$archive" && test -s "$archive" || exit 1
  test ! -L "$archive"
  printf '%s  %s\n' '984d74243bf304210953c6200be4b57696518fa84b94f62fc00c30deafb2da65' "$archive" | sha256sum -c -
  cache="/hive/miners/custom/downloads/$archive"
  if [ -e "$cache" ] || [ -L "$cache" ]; then
    test ! -L "$cache"
    test -f "$cache"
    cmp "$archive" "$cache"
  fi
)
```

### Update check

**Updating or reinstalling / Обновление или повторная установка**

Before applying a sheet, complete [Upgrade](#upgrade) steps 1–3 and the first check. If `novaminer063beta` is already installed, run the full check below **before** reusing the installation and again after startup. For a first switch from 0.6.2 with no 0.6.3 installation, run the full check only after installation. Keep the previous installer, matching cache, URL record, sheet and directory together for rollback. Never copy calibration or clock recovery data to the new version.

До применения листа выполните шаги 1–3 раздела [Обновление](#обновление) и первый блок. Если `novaminer063beta` уже установлен, выполните полный блок ниже **до** повторного использования установки и ещё раз после запуска. При первом переходе с 0.6.2 без установленной 0.6.3 полный блок нужен только после установки. Для отката сохраните прежний архив, его кэш, запись URL, лист и каталог установки. Не переносите калибровку и данные восстановления частот в новую версию.

### Immediately after installation · Сразу после установки

From the same directory run the full check immediately after installation, even if the cache was empty. If it fails, stop the miner. Confirm both the miner name and URL in the flight sheet independently.

Сразу после установки выполните полную проверку из того же каталога, даже если кэш был пуст. При ошибке остановите майнер. Отдельно сверьте имя майнера и URL в полётном листе.

```sh
(
  set -euo pipefail
  archive='novaminer063beta-0.6.3.tar.gz'
  test -f "$archive" && test -s "$archive" || exit 1
  test ! -L "$archive"
  printf '%s  %s\n' '984d74243bf304210953c6200be4b57696518fa84b94f62fc00c30deafb2da65' "$archive" | sha256sum -c -
  cache="/hive/miners/custom/downloads/$archive"
  if [ -e "$cache" ] || [ -L "$cache" ]; then
    test ! -L "$cache"
    test -f "$cache"
    cmp "$archive" "$cache"
  fi
  installed='/hive/miners/custom/novaminer063beta'
  test -d "$installed"
  test ! -L "$installed"
  test -f "$installed/SHA256SUMS"
  test ! -L "$installed/SHA256SUMS"
  tar -xOzf "$archive" 'novaminer063beta/SHA256SUMS' | cmp - "$installed/SHA256SUMS"
  cd "$installed"
  test ! -L notices
  while read -r hash file; do
    test -f "$file"
    test ! -L "$file"
  done < SHA256SUMS
  sha256sum -c SHA256SUMS
  grep -Fx 'CUSTOM_NAME=novaminer063beta' h-manifest.conf
  grep -Fx 'CUSTOM_VERSION=0.6.3' h-manifest.conf
)
```

After startup check `NovaMiner 0.6.3` and `developer fee 0%` in the current console. These lines can appear before mining starts. After calibration, confirm fresh HiveOS statistics for version `0.6.3`, the selected PCI buses, positive rates on each selected GPU and your active worker at the pool.

После запуска проверьте `NovaMiner 0.6.3` и `developer fee 0%` в текущей консоли. Эти строки могут появиться до начала добычи. После калибровки сверьте в свежей статистике HiveOS версию `0.6.3`, выбранные шины PCI и положительную скорость каждой выбранной карты. Убедитесь, что на пуле работает ваш воркер.

If HiveOS reapplies a saved flight sheet, it can replace the local configuration. After a restart or a sheet change, check the running version and developer fee in the miner console.

При повторном применении сохранённого полётного листа HiveOS может заменить локальную конфигурацию. После перезапуска или смены листа проверьте версию и комиссию разработчика в консоли запущенного майнера.

## Rollback · Откат

Stop the miner and wait for all clients to exit. Confirm original clocks and finish any pending recovery in the current version. Verify the saved installer against its original signed list. Restore its matching installation, cache and URL record, then the saved flight sheet. Confirm the running version, clocks, power limits and worker. Restoring [0.6.2 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/HIVEOS.md) restores its [1% developer fee](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md).

Остановите майнер и дождитесь завершения всех клиентов. Проверьте исходные частоты и завершите возможное восстановление в текущей версии. Сверьте сохранённый архив с его исходным подписанным списком. Верните соответствующие установку, кэш и запись URL, затем прежний полётник. Проверьте версию, частоты, лимиты мощности и воркер. При возврате на [0.6.2 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/HIVEOS.md) возвращается её [комиссия разработчика 1%](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md).

0.6.2 Beta · [License / Лицензия](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/BETA.md) · [Fee / Комиссия](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md). Links to `main` in old documents point to current terms. / Ссылки на `main` в старых документах ведут на текущие условия.
