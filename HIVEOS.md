# NovaMiner 0.5.7 · HiveOS

[Install in English](README.md#install-on-hiveos) · [Установка на русском](README.ru.md#установка-в-hiveos) · [Installer / Установщик](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/novaminer057-0.5.7.tar.gz)

**[Mandatory developer fee / Обязательная комиссия разработчика](BETA.md) · 1% GPU time / времени GPU**

[Кеш HiveOS](#кеш-hiveos) · [Имя воркера](#имя-воркера) · [HiveOS cache](#hiveos-cache) · [Worker name](#worker-name)

## Кеш HiveOS

**При первой установке 0.5.7 пропустите этот раздел.** Он нужен, если на риге уже была другая сборка с именем `novaminer057-0.5.7.tar.gz` или после обновления осталась старая копия. HiveOS может использовать прежний архив даже после смены URL. Номер версии в панели у обеих сборок одинаковый.

1. Сохраните прежний полётный лист и резервную копию прежней сборки. На нужном риге нажмите **Stop miner**, дождитесь остановки клиентов и возврата частот. Оставьте охлаждение и защиты включёнными.
2. В консоли **этого рига** выполните [проверку архива](#sha-256). Команда сама сравнит контрольные суммы.
3. **Сумма совпала** (`OK`) — оставьте файл на месте. **Файла нет** (`No such file or directory`) — пропустите перенос. **Сумма отличается** (`FAILED`, файл прочитан) — [переместите старый архив в резервную папку](#backup). При ошибке доступа остановитесь и обратитесь к администратору рига.
4. Примените [новый лист с прямой ссылкой на GitHub](README.ru.md#установка-в-hiveos). Если риг остался на паузе, запустите майнер. Дождитесь окончания загрузки, повторите проверку архива и [сверьте установленные файлы](#installed-files).
5. Если после установки проверка не прошла, остановите майнер. Проверьте URL и [подпись релиза](SECURITY.md). Для отката используйте сохранённый лист с проверенной сборкой. Не удаляйте каталог майнеров или весь кеш.

## Имя воркера

В обычном полётнике используйте [таблицу шаблонов](README.ru.md#2-выберите-шаблон-кошелька-и-воркера) и `hive`. Имя рига должно содержать от 1 до 48 символов. Допустимы латинские буквы, цифры, дефис и подчёркивание.

Если имя рига содержит пробелы или вы хотите другое имя на пуле, введите в **Доп. параметры конфигурации** вместо `hive` этот JSON. Замените `rig01` уникальным именем.

```json
{"profile":"hive","worker":"rig01"}
```

В поле **Кошелёк и воркер** оставьте `%WAL%`. Для LuckyPool с выплатами в NOCK, если в HiveOS сохранён только адрес PEARL, используйте `%WAL%+NOCK_ADDRESS` и замените `NOCK_ADDRESS` своим публичным адресом Nockchain. При уже сохранённом суффиксе достаточно `%WAL%`. Майнер сам добавит номер шины карты, например `rig01-b3`.

| Что видно | Что проверить |
|---|---|
| `Set the worker in only one place` | При наличии `worker` в JSON уберите точку и имя воркера из шаблона. |
| `Expected a Pearl payout address` | Проверьте адрес PEARL, пробелы, второй знак `+` и точку перед именем. |
| На пуле видны шары PEARL, но нет статистики NOCK | Сверьте полный адрес с [правилами LuckyPool](https://pearl.luckypool.io/how-to-mine). Проверьте статистику NOCK по адресу Nockchain. Приём шар PEARL сам по себе не подтверждает начисление NOCK. |

## HiveOS cache

**Skip this section on a first install of 0.5.7.** Use it if this rig previously had another build named `novaminer057-0.5.7.tar.gz` or still seems to run an older copy. Changing the URL may leave HiveOS using a cached archive. Both builds show the same version number.

1. Save your old flight sheet and a backup of the previous build. On the target rig, select **Stop miner**. Wait for the clients to exit and the previous clocks to return. Keep cooling and watchdogs enabled.
2. Run the [archive check](#sha-256) in the **target rig’s console**. The command compares the checksums for you.
3. **Match** (`OK`) — leave the archive in place. **Missing file** (`No such file or directory`) — skip the move. **Different hash** (`FAILED` on a readable file) — [move the old archive to a backup directory](#backup). For permission errors, stop and ask your rig administrator.
4. Apply the [new sheet with the direct GitHub URL](README.md#install-on-hiveos). Start the miner if the rig is still paused. Once the download finishes, repeat the archive check and [verify the installed files](#installed-files).
5. If verification fails after installation, stop the miner. Check the URL and [release signature](SECURITY.md). For rollback, use your saved sheet with a verified build. Keep the miners directory and the rest of the cache intact.

## Worker name

For ordinary setups, use the [template table](README.md#2-choose-the-wallet-and-worker-template) and `hive`. The rig name must be 1–48 characters long. Use letters A–Z or a–z, digits, hyphens and underscores.

If the rig name contains spaces or you prefer a different worker name on the pool, replace `hive` in **Extra config arguments** with this JSON. Change `rig01` to a unique worker name.

```json
{"profile":"hive","worker":"rig01"}
```

Use `%WAL%` in **Wallet and worker template**. For NOCK payouts on LuckyPool with only the PEARL address saved in HiveOS, use `%WAL%+NOCK_ADDRESS` and replace `NOCK_ADDRESS` with your own public Nockchain address. If the wallet already includes that suffix, use `%WAL%`. The miner appends the GPU bus number automatically, for example `rig01-b3`.

| Symptom | Check |
|---|---|
| `Set the worker in only one place` | If JSON sets `worker`, remove the dot and worker name from the template. |
| `Expected a Pearl payout address` | Check your PEARL address, spaces, a second `+` and the dot before the worker name. |
| PEARL shares appear but NOCK stats are missing | Check the full address against [LuckyPool instructions](https://pearl.luckypool.io/how-to-mine). Look up NOCK stats using the Nockchain address. Accepted PEARL shares alone do not confirm NOCK credit. |

## SHA-256

Run on the rig / Выполните на риге

```sh
printf '%s  %s\n' '0374380013b8d7d1262c031702fcc6e2007d96fb78cb0fa19fb10c58ff9c0349' /hive/miners/custom/downloads/novaminer057-0.5.7.tar.gz | sha256sum -c -
```

Expected for the [public TAR archive](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.5.7/SHA256SUMS) · Сумма публичного архива TAR

```text
0374380013b8d7d1262c031702fcc6e2007d96fb78cb0fa19fb10c58ff9c0349
```

## Backup

**Только при несовпадении суммы и после остановки майнера.** Команда переносит один старый архив в новую подпапку кеша и выводит его путь. Сохраните путь. Если сумма уже совпадает, увидите `OK` и файл останется на месте.

**Only after a hash mismatch with the miner stopped.** This moves one old archive into a new cache subdirectory and prints its path. Keep that path. If the hash already matches, it prints `OK` and leaves the archive in place.

```sh
(
  set -eu
  cd /hive/miners/custom/downloads
  file=novaminer057-0.5.7.tar.gz
  [ -f "$file" ] && [ ! -L "$file" ] || exit 1
  actual=$(sha256sum -- "$file")
  if [ "${actual%% *}" = '0374380013b8d7d1262c031702fcc6e2007d96fb78cb0fa19fb10c58ff9c0349' ]; then
    echo 'OK'
    exit 0
  fi
  backup=$(mktemp -d ./nova057-backup.XXXXXX)
  mv -- "$file" "$backup/"
  printf '%s/%s/%s\n' "$PWD" "$backup" "$file"
)
```

## Installed files

После установки первая проверка сверяет список файлов публичной 0.5.7, вторая проверяет каждый файл из списка. Ожидается `OK` в каждой строке.

After installation, the first check verifies the public 0.5.7 file list. The second verifies each listed file. Expect `OK` on every line.

```sh
(
  cd /hive/miners/custom/novaminer057 &&
  printf '%s  SHA256SUMS\n' '96c163fe3ad0767da68f8d603eb3874601d0e16d541e6064cf7ef59db3be73ac' |
    sha256sum -c - &&
  sha256sum -c SHA256SUMS
)
```
