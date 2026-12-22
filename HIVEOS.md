# HiveOS · NovaMiner 0.6.0 Beta

[Quick install](README.md#install-on-hiveos) · [Установка](README.ru.md#установка-в-hiveos) · [Download / Скачать](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.0-beta/novaminer060beta-0.6.0.tar.gz) · [Fee 1% / Комиссия 1%](DEVFEE.md)

## Wallet and worker · Кошелёк и воркер

Use your public PEARL address. Keep seed phrases and private keys out of flight sheets. Use a single compatible Pearl Stratum TCP endpoint as `host:port` or `stratum+tcp://host:port`. Pass can be blank or `x`. TLS, account passwords and lists of fallback servers are unsupported.

Используйте публичный адрес PEARL. Не вводите в полётный лист фразу восстановления или приватные ключи. Для Pearl Stratum TCP укажите один адрес в виде `host:port` или `stratum+tcp://host:port`. Пароль можно оставить пустым или поставить `x`. TLS, пароли учётных записей и списки резервных серверов не поддерживаются.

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

## Mixed rigs · Смешанные риги

By default `hive` keeps existing clocks and selects all compatible cards, including experimental models. To select a subset, use decimal PCI buses. The example selects `03:00.0` and `0a:00.0`. Use the bus numbers on your rig.

По умолчанию `hive` сохраняет разгон и выбирает все совместимые карты, включая экспериментальные. Для выбора отдельных карт укажите номера шин PCI в десятичной системе. Пример соответствует `03:00.0` и `0a:00.0`. Подставьте номера своих карт.

```json
{"profile":"hive","gpu_buses":[3,10]}
```

## HiveOS cache · Кеш HiveOS

When updating, set both **Miner name** to `novaminer060beta` and **Installation URL** to the direct archive link. If the rig has already used this name and version, check the cached archive on the rig. The cache may be absent on a clean installation.

При обновлении укажите **Имя майнера** `novaminer060beta` и прямую ссылку в поле **Установочный URL**. Если риг уже использовал это имя и версию, проверьте архив на самом риге. При первой установке кеш может отсутствовать.

```sh
printf '%s  %s\n' '279743bbf4497b0760db342c6a477b212f3505620f592520432364553798cc08' /hive/miners/custom/downloads/novaminer060beta-0.6.0.tar.gz | sha256sum -c -
```

A mismatch means you should stop the miner, wait for the original clocks to return, keep the old archive as a backup and reinstall from the [official release](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.0-beta). Never overwrite a running installation.

При несовпадении суммы остановите майнер, дождитесь возврата частот, сохраните старый архив отдельно и повторите установку с [официальной страницы](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.0-beta). Не заменяйте файлы работающей версии.

## Installed files

**Проверка установленных файлов**

Run on the rig after installation. Each line should show `OK`. If verification fails, stop and check the package before restarting.

После установки выполните на риге. Ожидается `OK` в каждой строке. При ошибке остановите майнер и проверьте пакет перед повторным запуском.

```sh
(
  cd /hive/miners/custom/novaminer060beta &&
  printf '%s  SHA256SUMS\n' '2107567a13ebfb2e9e2acb3e162ae7aeffc26a9ece62f5176c00c62f433b19c7' |
    sha256sum -c - &&
  sha256sum -c SHA256SUMS
)
```

## Rollback · Откат

Choose **Stop miner**, wait for the clients to exit, then check for pending recovery in `/run/novaminer060beta/clock-undo.json`. If present, let this version complete recovery. Keep the journal intact. Restore your saved sheet after recovery.

Нажмите **Stop miner**, дождитесь остановки клиентов и проверьте наличие `/run/novaminer060beta/clock-undo.json`. Если файл существует, завершите восстановление в текущей версии. Сохраните журнал. После восстановления примените прежний лист.
