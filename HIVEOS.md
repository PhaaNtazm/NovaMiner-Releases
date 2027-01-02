# NovaMiner 0.7.1 Beta · HiveOS Custom Miner

[Русский](#русский) · [English](#english) · [Поля / Fields](#fields) · [Проверка / Verification](#installed-files) · [Linux](LINUX.md)

## Русский

### Установка

Уже есть рабочий лист? Начните с [обновления](#обновление). Для первой установки подготовьте свой кошелёк PEARL и адрес пула Pearl V3 с обычным TCP.

1. Скопируйте **Installation URL** из [полей Custom](#fields). Скачайте [архив HiveOS](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.1.tar.gz) отдельно от кэша и [проверьте подписи и SHA-256](SECURITY.md#verification). Если выпуск нельзя проверить или HiveOS не может скачать файл, остановитесь.
2. Создайте полётный лист. Выберите **PEARL** и свой кошелёк. Откройте **Пул → Настроить майнер**, затем **Майнер → Custom → Настроить**. Введите **Miner name** `novaminer` и вставьте ссылку на архив в **Installation URL**. Заполните [остальные поля](#fields). Верхнее поле «Пул» может быть пустым. Сервер `host:port` проверяйте в **Custom → Настроить → Адрес пула**.
3. **Разгон задайте в HiveOS.** Не вставляйте в Extra команды разгона других майнеров. Для одной карты укажите её десятичный номер шины в [gpu_buses](#gpu_buses). Без списка могут запуститься все видимые NVIDIA.
4. Сохраните лист, откройте его заново и проверьте поля и порядок карт. [Проверки перед запуском](#перед-запуском).

### Обновление

1. Сохраните старый лист и настройки разгона. Сверьте действующую установку с её собственным проверенным архивом. Сохраните отдельно каталог, архив, подпись, сумму, кэш и запись URL из `downloads/`.
2. **С 0.7.0 Beta** сохраните исходный лист. В его копии оставьте `novaminer` и в **Installation URL** с тегом `hiveos` замените только `0.7.0` на `0.7.1`. Если в адресе другой тег, скопируйте [полный URL](#fields). Сначала проверьте [подписи и сумму нового архива](SECURITY.md#verification).

   **С 0.6.3 Beta** в копии листа поменяйте и **Miner name** с `novaminer063beta` на `novaminer`, и **Installation URL** на [полный адрес](#fields).
3. Сохраните оба адреса, если указаны два, пул, имя воркера, разгон и весь `gpu_buses` в прежнем порядке. Пустое поле Extra может задействовать все видимые карты NVIDIA. При переходе с 0.6.3 уберите из Extra только прежние режимы разгона и `overrides`. Для `profile` оставьте `hive` или опустите ключ. Все выбранные карты используют одно имя воркера. Сохраните и заново откройте копию листа для проверки.

### Перед запуском

- С разрешения владельца проверьте [условия](LICENSE.md#русский), [оборудование, датчики и пределы](COMPATIBILITY.md#русский). Запишите частоты, смещения и PL. При необходимости задайте [более строгие пределы](COMPATIBILITY.md#limits). Убедитесь, что watchdog учитывает только выбранные карты и проверку ядра до первой скорости. Сохраните защиты.
- [Сверьте распакованный архив](#installed-files) и [кэш](#cache). Для чистой установки используйте `before`. При смене сборки проверяйте каждый каталог по его архиву, новую версию сначала проверьте на чистой установке.
- Штатно остановите старый клиент. Дождитесь завершения процессов и восстановления частот. При `pending clock recovery` завершите восстановление прежней версией. Не удаляйте записи восстановления и не переносите их или прежние результаты подбора в новую установку.
- Примените лист. Сразу выполните `after` по новому архиву. При ошибке остановите майнер. Сверьте фактические частоты и лимиты.

### Проверка запуска

`CUSTOM_VERSION` обозначает версию пакета. Ожидайте `0.7.1` у пакета и `0.7.1-beta` у клиента. Сверьте полное обозначение клиента в текущей консоли и поле `ver` в свежей статистике с карточкой выпуска. Проверьте 0% разработчику, шины `bus_numbers`, соответствующие им скорости `hs` в kH/s, действующие частоты и PL, своего воркера у пула. После начала добычи проверьте работу каждой выбранной карты и убедитесь, что остальные не затронуты. Повторите после перезапуска, синхронизации листа или срабатывания watchdog.

**Если версия не сменилась.** Старый `custom-get` может оставить прежний каталог при наличии архива в кэше или убрать каталог до завершения загрузки. Если номер в ссылке и установка различаются, `Installation URL mismatch` блокирует старт. Если загрузка оборвалась, скрипта запуска может уже не быть. Проверьте доступность файла, установленную версию и кэш. Для чистого извлечения после остановки перенесите прежний каталог `/hive/miners/custom/novaminer` за пределы дерева custom, сохранив его для отката. Повреждённую копию архива также отложите отдельно. Не удаляйте чужие файлы и данные восстановления. Примените лист с проверенным архивом и выполните `after`. При неудаче верните прежние каталог, кэш, запись URL и лист, затем проверьте прежнюю установку перед запуском.

В 0.7.1 HiveOS сохраняет сведения о последнем сбое каждой карты. При разборе ошибки сопоставьте её с шиной и текущим запуском.

### Итог сеанса

**После остановки до следующего запуска** проверьте локально `/run/novaminer/last.json`. Следующий запуск удалит предыдущий итог. Сверьте версию и шины. Для каждой записи `d` из `devices` найдите шину `buses[d.slot]`. Нумерация с нуля, поэтому при `[11,1]` слоту 0 соответствует шина 11.

Проверьте общий `code`, полноту событий `complete` и поля карты `code`, `reason`, `incomplete` и `unanswered`. Положительное значение `devices[].unanswered` означает, что на отправку нет ответа. Если итог неполный, недоступен или значение равно `null`, результат не установлен. Нулевое значение само по себе не подтверждает успех сеанса. При неизвестном исходе не повторяйте отправку. Сверьте состояние карты и пула.

### Откат

Если соединение восстановилось, дождитесь свежего задания и проверьте состояние каждой карты. Ответ на прежнее задание не подтверждает работу нового сеанса. Если карта остановилась, проверьте причину до возобновления.

**`nonce_namespace` означает исчерпание диапазона работы карты.** Исключите автоматические повторы, в том числе через watchdog. Не повторяйте работу на том же входе и не сбрасывайте счётчик. Не переносите остаток работы на другую карту. Перезапуск, откат, смена ядра, цели или ID задания не доказывают, что вход новый. Продолжайте только на подтверждённом независимом входе. При сомнении оставьте карту остановленной.

При защитной остановке сначала установите причину и восстановите безопасные условия. Остановите клиент штатно, дождитесь выхода процессов и восстановления профиля. Проверьте прежний архив, кэш и установку по инструкции той версии. Верните её лист, имя, URL и настройки. Повторно проверьте активную версию, карты, ограничения и воркера. Для [0.6.3 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/HIVEOS.md#rollback--откат) нужны `novaminer063beta` и её собственный архив. В 0.6.3 комиссия разработчика 0%, в 0.6.2 остаётся 1%. Для возврата на [0.7.0](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/HIVEOS.md#откат) восстановите проверенную копию 0.7.0 вместе с её кэшем и записью URL. Простая смена номера в листе не восстанавливает файлы.

## English

### Install

Already have a working sheet? Start with [Upgrade](#upgrade). For a fresh install, have your own PEARL wallet and a Pearl V3 pool address ready. The pool must support plain TCP.

1. Copy the **Installation URL** from the [Custom fields](#fields). Save the [HiveOS archive](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.1.tar.gz) outside the cache and [verify both signatures and the SHA-256 checksum](SECURITY.md#verification). Stop if you can’t verify the release or HiveOS can’t fetch the file.
2. Create a flight sheet. Select **PEARL** and your wallet. Under **Pool**, choose **Configure in miner**. Open **Miner → Custom → Setup Miner Config**. Set **Miner name** to `novaminer` and paste the link into **Installation URL**. Fill in the [remaining fields](#fields). The top-level Pool field may be blank. Check `host:port` in **Pool URL** inside Custom.
3. **Set your clocks in HiveOS.** Keep overclocking flags from other miners out of Extra. For one GPU, specify its decimal bus number in [gpu_buses](#gpu_buses). Omitting the list can start all visible NVIDIA GPUs.
4. Save the sheet, reopen it and check the fields and GPU order. Follow the [pre-start checks](#before-starting).

### Upgrade

1. Back up your sheet and clocks. Verify the running installation against its own trusted archive. Keep the directory, archive, signature, digest, cache and URL record from `downloads/` separately.
2. **From 0.7.0 Beta**, keep the original flight sheet. In a copy, leave `novaminer` in place. If **Installation URL** uses the `hiveos` tag, change only `0.7.0` to `0.7.1` in the filename. For any other tag, paste the [full URL](#fields). First [verify the new archive](SECURITY.md#verification).

   **From 0.6.3 Beta**, change both fields in the copy. Replace `novaminer063beta` with `novaminer` in **Miner name** and paste the [full Installation URL](#fields).
3. Keep your wallet addresses, pool, worker, clocks and the full `gpu_buses` list in the same order. An empty Extra field may enable all visible NVIDIA GPUs. When moving from 0.6.3, remove only the old clock modes and `overrides` from Extra. Set `profile` to `hive` or omit it. All selected cards share a worker name. Save and reopen the copy to check it.

### Before starting

- With the owner’s permission, check the [terms](LICENSE.md#english), [hardware, sensors and limits](COMPATIBILITY.md#english). Record clocks, offsets and PL. Set [stricter owner limits](COMPATIBILITY.md#operating-limits) if needed. Allow for the kernel check before the first hashrate reading and make sure the watchdog expects only the selected GPUs. Keep safeguards enabled.
- [Verify the extracted archive](#installed-files) and [check the cache](#cache). Use `before` for a clean install. When switching builds, check each directory against its own archive and test the new build on a clean installation first.
- Shut down the old client normally. Wait for processes to exit and clocks to recover. If you see `pending clock recovery`, finish recovery with the previous version. Never delete recovery records or copy them or old tuning results into the new installation.
- Activate the sheet. Run `after` immediately against the new archive. Stop the miner if verification fails. Check actual clocks and limits.

### Startup

Expect package version `0.7.1` and client version `0.7.1-beta`.

`CUSTOM_VERSION` identifies the package version. Match the full client version in the current console and `ver` in fresh statistics against the release details. Check the 0% developer fee, `bus_numbers`, corresponding `hs` rates in kH/s, actual clocks, power limits and your worker at the pool. Once mining starts, check each selected GPU and confirm that the others are unaffected. Repeat after a restart, sheet sync or watchdog event.

**If the version did not change.** Older `custom-get` versions may keep the existing directory on a cache hit or remove it before a download completes. The adapter blocks a different installed version with `Installation URL mismatch`. After an interrupted download the launcher itself may be missing. Check the source, installation and cache. For clean extraction after shutdown, move `/hive/miners/custom/novaminer` outside the custom tree and keep it for rollback. Set any broken cached archive aside too. Keep unrelated files and recovery records intact. Reapply the sheet with the verified installer and run `after`. If this fails, restore the previous directory, cache, URL record and sheet, then verify the restored version before starting.

The 0.7.1 HiveOS adapter keeps the last error for each GPU. Check the bus number and whether the error belongs to the current run.

### Session result

**After shutdown and before restarting**, check `/run/novaminer/last.json` locally. The next start removes the previous result. Check the version and buses. For each entry `d` in `devices`, identify the bus using `buses[d.slot]`. Slots start at zero, so slot 0 maps to bus 11 for `[11,1]`.

Check the overall `code` and event coverage `complete`, then each GPU’s `code`, `reason`, `incomplete` and `unanswered`. A positive `devices[].unanswered` count indicates missing replies. An incomplete or missing result or a `null` value leaves the outcome unconfirmed. Zero alone cannot establish that the session succeeded. Never resend a submission with an unknown outcome. Check the GPU and pool status.

### Rollback

After a reconnect, wait for fresh work and check each GPU. A reply to an earlier job does not confirm that the new session is running. If a GPU stopped, check why before resuming.

**`nonce_namespace` means the GPU has exhausted its work range.** Prevent automatic retries, including watchdog loops. Never retry the same input or reset the counter. Do not move remaining work to another GPU. A restart, rollback, kernel change, target change or new job ID cannot establish that the input is new. Resume only on confirmed independent input. If unsure, keep the GPU stopped.

After a protective stop, identify the cause and restore safe conditions first. Shut down the client normally and wait for processes to exit and the profile to recover. Verify the previous archive, cache and installation using that release’s instructions. Restore its sheet, name, URL and settings. Recheck the running version, GPUs, limits and worker. [0.6.3 Beta](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/HIVEOS.md#rollback--откат) uses `novaminer063beta` and its own archive. The developer fee is 0% in 0.6.3 and remains 1% in 0.6.2. To return to [0.7.0](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/HIVEOS.md#rollback), restore the verified 0.7.0 installation, cache and URL record together. Editing the URL alone won’t restore the files.

## Rollback · Откат

[Возврат к прежней версии](#откат) · [Restore the previous version](#rollback)

## Fields

**Installation URL** · Скопируйте всю строку / Copy the entire line

~~~text
https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.1.tar.gz
~~~

**Один адрес PEARL.** Выберите свой кошелёк. В Wallet and worker вставьте `%WAL%.%WORKER_NAME%`. В Pool URL укажите свой сервер и порт без префикса протокола. Для одной карты укажите её шину в Extra. Номера ниже даны для примера.

**One PEARL address.** Select your wallet. Paste `%WAL%.%WORKER_NAME%` into Wallet and worker. Enter your host and port in Pool URL without a protocol prefix. For one GPU, specify its bus in Extra. Replace the example bus numbers below.

| Поле / Field | Значение / Value |
|---|---|
| Coin · Miner | `PEARL` · `Custom` |
| Miner name | `novaminer` |
| Installation URL | `https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.1.tar.gz` |
| Версия пакета / Package version | `0.7.1` |
| Hash algorithm | `pearlhash` |
| Wallet and worker | Шаблон из таблицы ниже / Choose a template below |
| Pool URL | Один сервер Pearl V3 / One Pearl V3 endpoint · `host:port` |
| Pass · TLS | `x` · Выкл. / Off |
| Extra · одна карта / one GPU | `{"gpu_buses":[10]}` |
| Extra · две карты, имя в шаблоне / two GPUs, worker in template | `{"gpu_buses":[11,1]}` |
| Extra · две карты, имя в Extra / two GPUs, worker in Extra | `{"gpu_buses":[11,1],"worker":"rig01"}` |

| Где хранится адрес / Where the address is stored | Воркер в шаблоне / Worker in template | Воркер в Extra / Worker in Extra |
|---|---|---|
| Только PEARL / PEARL only | `%WAL%.%WORKER_NAME%` | `%WAL%` |
| Второй адрес в шаблоне / Second address in template | `%WAL%+NOCK_ADDRESS.%WORKER_NAME%` | `%WAL%+NOCK_ADDRESS` |
| Оба адреса уже в кошельке / Both addresses already in the wallet | `%WAL%.%WORKER_NAME%` | `%WAL%` |

Для одного адреса PEARL знак `+` не нужен. Используйте второй адрес только по инструкции пула. Только при двух адресах соедините их одним знаком `+` без пробелов. Замените `NOCK_ADDRESS` своим публичным адресом Nockchain. Не оставляйте слово `NOCK_ADDRESS` и не дублируйте второй адрес из кошелька. Если в имени воркера есть пробелы, замените только `%WORKER_NAME%` допустимым именем, например `rig01`. После сохранения сверьте адресную часть с прежним листом.

For PEARL alone, omit `+`. Use a second address only if your pool supports it. Only when using two addresses, join them with a single `+` and no spaces. Replace `NOCK_ADDRESS` with your public Nockchain address. Never leave the literal `NOCK_ADDRESS` in place or repeat a second address already in your wallet. If the worker name contains spaces, replace only `%WORKER_NAME%` with a valid name such as `rig01`. After saving, compare the payout portion with the previous sheet.

### gpu_buses

В `00000000:0A:00.0` шина `0A` соответствует числу `10`. Даже для одинаковых карт указывайте нужную шину. Если номер совпадает у нескольких карт, однозначный выбор по нему невозможен. Для `[11,1]` первая строка статистики относится к шине 11. Проще указать воркера один раз. В шаблоне и Extra допускается одно и то же имя, разные имена конфликтуют.

In `00000000:0A:00.0`, bus `0A` is decimal `10`. Specify the bus even for identical models. Duplicate bus numbers cannot identify a unique GPU. With `[11,1]`, the first statistics row belongs to bus 11. Set the worker once for simplicity. The template and Extra can contain the same name. Different names conflict.

Используйте 1–16 разных доступных шин в десятичной записи, 0–255. Числа и `rig01` выше приведены для примера. Для всех видимых NVIDIA можно оставить Extra пустым, если имя воркера уже задано в шаблоне. В имени допустимы 1–48 латинских букв, цифр, `-` и `_`. Подключение к пулу без шифрования. Используйте доверенную сеть. Не указывайте пароли аккаунтов, сид-фразы или приватные ключи.

Use 1–16 distinct available decimal buses, 0–255. The values above and `rig01` are examples. For all visible NVIDIA GPUs, Extra can be blank if the template already supplies the worker. Use 1–48 ASCII letters, digits, `-` or `_`. The pool connection is unencrypted. Use a trusted network. Never enter account passwords, seed phrases or private keys.

## Package

[Пакеты 0.7.1 / 0.7.1 packages](PACKAGE.md#assets) · [Отдельный лист 0.6.3 / Separate 0.6.3 flight sheet](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/HIVEOS.md#package)

## Installed files

**До применения листа.** Для Custom Miner укажите имя `novaminer`. В блоке сверки кэша введите версию пакета `0.7.1`. Полная версия клиента в консоли и `ver` — `0.7.1-beta`. Прямой Installation URL берите из карточки того же выпуска. Распакуйте проверенный архив в отдельную пустую папку. Выполните блок из этой папки.

**Before applying the sheet.** Use `novaminer` as the Custom Miner name. Enter package version `0.7.1` in the cache comparison block. The console and `ver` show client version `0.7.1-beta`. Get the direct Installation URL from the same release. Extract the verified archive into a separate empty directory. From that directory run this block.

~~~bash
(
  cd -- novaminer &&
  /usr/bin/python3 -IBS adapter.py verify
)
~~~

Ожидается `novaminer 0.7.1-beta 0% verified` и код 0. Это проверка файлов и механизма восстановления. При ошибке не применяйте лист. Совместимость карты и работу пула проверяйте отдельно. Вернитесь в каталог с исходным архивом вне кэша для следующей проверки.

Expect `novaminer 0.7.1-beta 0% verified` and exit code 0. This checks files and recovery support. If it fails, do not apply the sheet. GPU compatibility and pool service need separate checks. Return to the directory containing the original archive outside the cache.

### Cache

Этот блок проверяет файлы установки `novaminer`. Для [прежней 0.6.3](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/HIVEOS.md#installed-files) используйте её собственную инструкцию. Старый `custom-get` может оставить прежние файлы даже при новой записи URL. Сверка обнаруживает расхождение, но не распаковывает архив и не восстанавливает каталог автоматически.

This block checks installations named `novaminer`. For [0.6.3](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/HIVEOS.md#installed-files), follow that release’s own instructions. Older versions of `custom-get` can leave the old files in place even when the recorded URL changes. The check detects a mismatch. It cannot extract the archive or restore the directory for you.

**Переход между версиями с одним именем.** Запускайте `before` с целевым архивом только для чистой установки или той же самой сборки. Если в каталоге или кэше осталась другая сборка, проверка с целевым архивом выдаст `STOP`. Сверьте прежнюю установку с её собственным проверенным архивом. Сохраните её отдельно вместе с архивом, прежним кэшем и записью URL. Новую сборку проверьте на отдельной чистой установке. При откате сверьте восстановленные копии с прежним архивом.

**Switching builds with the same miner name.** Use `before` with the target archive only for a clean install or the identical build. Another build in the installation directory or cache will trigger `STOP` against the target archive. Check the old installation against its own verified archive. Keep it separately with that archive, its cache and the recorded URL. Test the new build on a separate clean installation. On rollback check the restored copies against the old archive.

**До применения и после установки.** В Bash перейдите в каталог с проверенным по подписи архивом вне кэша. Запустите блок ниже. Введите `before` до применения или `after` сразу после установки, затем имя `novaminer`, версию пакета `0.7.1` и SHA-256 архива из проверенного списка. Не берите сумму из установленного каталога. Отдельно сверьте URL листа и копии в кэше. При первом запуске до установки кэш и каталог могут отсутствовать. Любая найденная копия проверяется. При ошибке не используйте её и сохраните рабочую версию. Для существующей установки дождитесь строки `OK: installed files`. Подтверждения одного архива недостаточно.

**Before applying and after installing.** In Bash, open the directory holding the signature-verified archive outside the cache. Run the block below. Enter `before` prior to applying the sheet or `after` immediately after installation, then the Custom Miner name `novaminer`, package version `0.7.1` and archive SHA-256 from the verified list. Never take the digest from the installation directory. Separately check the sheet URL and the URL recorded for the cache. Both cache and directory can be absent before first use. Every existing copy is checked. On failure stop using that copy and keep the working version. For an existing installation, require the final line `OK: installed files`. An archive check alone is insufficient.

~~~bash
(
  set -euo pipefail
  trap 'echo "STOP: проверка не пройдена / check failed" >&2' ERR
  read -r -p 'before / after > ' phase
  read -r -p 'Custom name > ' name
  read -r -p 'Package version > ' version
  read -r -p 'Archive SHA-256 > ' expected
  [[ $phase == before || $phase == after ]]
  [[ $name =~ ^novaminer$ && $version =~ ^[0-9]+[.][0-9]+[.][0-9]+$ ]]
  [[ $expected =~ ^[a-f0-9]{64}$ ]]
  root=/hive/miners/custom
  file="$name-$version.tar.gz"
  cache="$root/downloads/$file"
  installed="$root/$name"
  [[ -f $file && ! -L $file && -s $file ]]
  printf '%s  %s\n' "$expected" "$file" | sha256sum --strict -c -
  if [[ -e $cache || -L $cache ]]; then
    [[ -f $cache && ! -L $cache && ! $cache -ef $file ]]
    cmp "$file" "$cache"
  fi
  if [[ -e $installed || -L $installed ]]; then
    [[ -d $installed && ! -L $installed ]]
    sums="$installed/SHA256SUMS"
    [[ -f $sums && ! -L $sums ]]
    tar -xOzf "$file" "$name/SHA256SUMS" | cmp - "$sums"
    cd "$installed"
    while read -r hash path; do
      [[ $hash =~ ^[a-f0-9]{64}$ && $path != /* && $path != *..* ]]
      [[ -f $path && ! -L $path && $(realpath -e -- "$path") == "$PWD/$path" ]]
    done < SHA256SUMS
    sha256sum --strict -c SHA256SUMS
    grep -Fx "CUSTOM_NAME=$name" h-manifest.conf
    grep -Fx "CUSTOM_VERSION=$version" h-manifest.conf
    printf '%s\n' 'OK: installed files'
  elif [[ $phase == after ]]; then
    printf '%s\n' 'Missing installation' >&2
    exit 1
  else
    printf '%s\n' 'OK: archive checked, no installation yet'
  fi
)
~~~
