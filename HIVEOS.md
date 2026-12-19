# HiveOS · NovaMiner 0.5.7

[English](README.md) · [Русский](README.ru.md) · [Verification / Подписи](SECURITY.md) · [Terms / Лицензия](BETA-LICENSE.md)

> **Closed beta by invitation · Mandatory 1% GPU time fee**
>
> **Закрытая бета по приглашениям · Обязательная комиссия 1% времени каждой карты**

## Before you start

The repository has no downloadable miner. Use the private kit that matches your invitation. Obtain written or electronic acceptance of the terms and fee, plus the equipment owner's explicit permission. Check your public payout address and the developer destination in `DEVFEE.md`. The separate worker `NovaMiner-dev` uses LuckyPool. Pool traffic uses unencrypted TCP. Never enter private keys or seed phrases.

1. Save your existing flight sheet, package and clocks. Verify the private kit with its independently confirmed public key. The repository signature covers only the repository files.
2. On the rig, use the commands below from the extracted kit. Confirm the archive hash matches your invitation and the selected GPUs pass preflight. Stage the archive only after those checks.
3. Open the signed kit’s `Hive-Setup.html` locally. Compare the fee and destinations. In Hive create a separate PEARL flight sheet. Choose your wallet, **Configure in miner → Custom**. Use the form or copy the table below. Set the worker once and omit the obsolete `fee_consent` field.
4. Start on one approved rig with working cooling and watchdogs. Check the version, GPUs, clocks, power, temperatures, progress and accepted user shares. A five-minute check covers startup only. Fee activity normally starts later. Stop on repeated faults, overheating or an unexpected connection.

## Перед началом

В репозитории нет программы для скачивания. Нужен закрытый комплект из приглашения. Зафиксируйте согласие с лицензией и комиссией, получите явное разрешение владельца оборудования. Проверьте свой публичный адрес выплат и реквизиты разработчика в `DEVFEE.md`. Отдельный воркер `NovaMiner-dev` работает через LuckyPool. TCP без шифрования. Не вводите приватные ключи и фразы восстановления.

1. Сохраните прежний полётник, пакет и частоты. Проверьте закрытый комплект по ключу, отпечаток которого сверен независимо. Подпись репозитория распространяется только на его файлы.
2. На риге выполните команды ниже из распакованного комплекта. Проверьте соответствие хеша приглашению и пригодность выбранных карт. Только после этого подготовьте кеш.
3. Откройте на компьютере `Hive-Setup.html` из подписанного комплекта. Сверьте комиссию и получателей. В Hive создайте отдельный полётный лист PEARL. Выберите кошелёк, **Настроить в майнере → Custom**. Перенесите поля из формы или таблицы. Имя воркера укажите один раз. Не копируйте старое поле `fee_consent`.
4. Сначала примените лист к одному согласованному ригу с рабочим охлаждением и защитами. Проверьте версию, карты, частоты, мощность, температуру, выполнение работы и приём шар. Пяти минут хватает только для проверки запуска. Комиссия обычно начнётся позже. При перегреве, повторных сбоях или неожиданном подключении остановите майнер.

## Private kit · Закрытый комплект

HiveOS x86-64, SSE4.1, Python 3.8+, NVIDIA SM 8.6, `nvidia-smi`, OpenSSL 3 for verification, Linux `memfd` with seals, `/proc/self/fd` and OFD locks. Keep the matching client and adapter together. Используйте клиент и адаптер одной сборки.

```sh
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -sigfile SHA256SUMS.sig -rawin -in SHA256SUMS &&
sha256sum -c SHA256SUMS &&
sha256sum novaminer057-0.5.7.tar.gz &&
python3 -IB preflight.py &&
python3 -IB gpu_check.py
```

Only after successful verification and device review · Только после успешной проверки комплекта и карт

```sh
python3 -IB verify.py --stage-cache /hive/miners/custom/downloads
```

**Cache required.** The installer must find the verified archive in the cache on each rig. The local URL in the form cannot download a missing file. If Hive tries to download from localhost, stop and check the cache and installer. Do not overwrite an existing archive. Verify its digest before reuse.

**Кеш обязателен.** На каждом риге установщик должен найти проверенный архив в кеше. Локальный адрес из формы не скачает отсутствующий файл. Если Hive пытается скачать его с localhost, остановитесь и проверьте кеш и установщик. Существующий архив не перезаписывайте, перед повторным использованием сверьте хеш.

## First flight sheet · Первый полётный лист

| Field / Поле | Value / Значение |
|---|---|
| Miner name | `novaminer057` |
| Installation URL | From the verified offline form / Из проверенной автономной формы |
| Hash algorithm | `pearlhash` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `host:port` · TCP |
| Pass | `x` |
| Extra config arguments | `hive` |

## Rollback

**Stop miner** in Hive. Wait for all clients to exit. Confirm original clocks are restored and no pending clock recovery remains. Follow the signed kit's rollback instructions. Apply your saved sheet with its matching verified package. Verify fresh accepted shares.

Остановите майнер через **Stop miner** в Hive. Подождите выхода всех клиентов. Убедитесь, что исходные частоты восстановлены и нет незавершённого возврата настроек. Следуйте инструкции отката из подписанного комплекта. Примените сохранённый полётник с соответствующим проверенным пакетом. Убедитесь, что пул снова принимает шары.
