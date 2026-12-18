# HiveOS · NovaMiner 0.5.1

[English overview](README.md) · [Обзор на русском](README.ru.md) · [Signatures / Подписи](SECURITY.md)

**Closed beta by invitation. No public install URL.**  
**Закрытая бета по приглашениям. Общедоступной ссылки для установки нет.**

## English

**Before installing, confirm the mandatory developer fee of 1% of active mining time per GPU.** It applies to every profile, including `hive`. The miner opens a separate LuckyPool connection under `NovaMiner-dev`. Pool traffic uses unencrypted TCP. Use a trusted network. Never enter private keys, recovery phrases or account passwords.

1. Read the [0.5.1 license](BETA-LICENSE.md). Check the public key fingerprint through an independent channel. Follow the signed kit instructions to verify the kit and match the archive hash to the invitation. The [repository manifest](SECURITY.md) covers the documentation and key only. Check both payout destinations, including the developer details in the kit’s `DEVFEE.md`. Obtain the equipment owner’s explicit permission and record acceptance of the license and fee before installation.
2. Save your current flight sheet, package and clocks. Follow the verified instructions for staging the archive in Hive’s cache. Open the kit’s offline `Hive-Setup.html` and compare the fee details with `DEVFEE.md`. Stop if anything differs.
3. Create a separate PEARL flight sheet. Choose your wallet, **Configure in miner → Custom**, and the settings below. Use the newly generated configuration. Version 0.5.1 rejects the old `fee_consent` field. Set the worker name in one place only. If Extra config defines `worker`, use `%WAL%` without a worker suffix in the template.
4. Apply to one test rig. Check the version, fee, destinations, selected cards, clocks, power, temperatures and accepted user shares. Developer jobs can briefly lower the displayed user hashrate. Keep watchdog and cooling protections enabled. Stop for unexpected connections, repeated errors or overheating.
5. To roll back, choose **Stop miner**, wait for the clients to exit, remove this build and restore your original package, settings and flight sheet. Check temperatures and accepted shares again.

## First flight sheet / Первый полётный лист

| Field / Поле | Initial value / Начальное значение |
|---|---|
| Miner name | `novaminer051` |
| Installation URL | From the verified 0.5.1 kit / Из проверенного комплекта 0.5.1 |
| Hash algorithm | `pearlhash` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `host:port` · TCP |
| Pass | `x` |
| Extra config arguments | `hive` |

## Русский

**Перед установкой подтвердите согласие с обязательной комиссией разработчика в размере 1% активного времени каждой карты.** Ставка действует для всех профилей, включая `hive`. Майнер открывает отдельное соединение с LuckyPool для воркера `NovaMiner-dev`. Данные передаются по TCP без шифрования. Используйте доверенную сеть. Не вводите приватные ключи, фразы восстановления и пароли от аккаунтов.

1. Прочитайте [лицензию 0.5.1](BETA-LICENSE.md). Сверьте отпечаток открытого ключа по независимому каналу. По инструкции из комплекта проверьте подписи и сравните хеш архива с приглашением. [Манифест репозитория](SECURITY.md) охватывает только документацию и ключ. Проверьте обоих получателей, включая реквизиты разработчика в файле `DEVFEE.md` из комплекта. До установки получите явное разрешение владельца оборудования и зафиксируйте согласие с лицензией и комиссией.
2. Сохраните текущий полётный лист, пакет и частоты. Разместите проверенный архив в кэше Hive по инструкции из комплекта. Откройте автономный конфигуратор `Hive-Setup.html` и сверьте условия комиссии с `DEVFEE.md`. При расхождениях остановитесь.
3. Создайте отдельный полётный лист PEARL. Выберите свой кошелёк, **Настроить в майнере → Custom** и заполните поля по таблице. Сформируйте настройки заново. Версия 0.5.1 отклоняет старое поле `fee_consent`. Задайте имя воркера в одном месте. Если в Extra config указано поле `worker`, используйте в шаблоне `%WAL%` без имени воркера.
4. Примените лист к одному тестовому ригу. Проверьте версию, ставку, получателей, выбранные карты, частоты, мощность, нагрев и принятые шары пользователя. Во время работы на разработчика отображаемый хешрейт пользователя может ненадолго снизиться. Оставьте включёнными watchdog и защиту от перегрева. При неожиданном подключении, повторных ошибках или перегреве остановите майнер.
5. Для отката нажмите **Остановить майнер**, дождитесь завершения клиентов, удалите эту сборку и верните прежний пакет, настройки и полётный лист. Снова проверьте температуры и приём шар на пуле.
