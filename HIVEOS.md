# HiveOS · NovaMiner 0.5.0

[English overview](README.md) · [Обзор на русском](README.ru.md)

**Closed beta / Закрытая бета.** No public install URL is active. Общедоступной ссылки для установки пока нет.

## English

1. Obtain the signed kit and a personal invitation. Check [signatures and file integrity](SECURITY.md) before opening the configurator. Read the license. Save the original flight sheet and clocks.
2. Open `Hive-Setup.html` locally. Keep `hive` for existing clock settings. If using the package cache, stage the verified archive on the rig using the signed instructions first. For a hosted release use only its confirmed direct HTTPS archive URL. A remote file can change after verification.
3. In a separate flight sheet choose **Configure in miner → Custom**. Use the values below and the setup tool. Use one compatible TCP pool. Mining traffic is unencrypted. Never enter private keys.
4. Apply to one test worker. Confirm device checks, clocks, power, temperatures, developer fee and accepted user shares. Stop if checks fail or behavior differs from the signed documentation.
5. To roll back, use **Stop miner**, wait for the clients to exit, then restore the old clocks and flight sheet. Confirm shares at the pool.

| Field / Поле | Initial value / Начальное значение |
|---|---|
| Miner name | `novaminer050` |
| Installation URL | From the verified kit / Из проверенного комплекта |
| Hash algorithm | `pearlhash` |
| Wallet template | `%WAL%` |
| Pool URL | `host:port` |
| Pass | `x` |
| Extra config | `hive` |

## Русский

1. Получите персональное приглашение и подписанную сборку. [Проверьте подписи и контрольные суммы](SECURITY.md) до открытия конфигуратора. Прочитайте лицензию. Сохраните исходный полётный лист и разгон.
2. Откройте `Hive-Setup.html` локально. Для первого запуска оставьте профиль `hive`. При установке из кэша сначала разместите проверенный архив на риге по инструкции из комплекта. Для размещённого выпуска используйте только подтверждённую прямую HTTPS-ссылку на архив. Удалённый файл может измениться после проверки.
3. Создайте отдельный полётный лист. Выберите **Настроить в майнере → Custom** и заполните поля из таблицы и конфигуратора. Поддерживается один TCP-пул без шифрования трафика. Не вводите приватные ключи.
4. Примените лист к одному тестовому воркеру. Проверьте самопроверку карт, частоты, мощность, нагрев, комиссию и принятые шары пользователя. При ошибках или расхождении с инструкциями остановите майнер.
5. Для отката нажмите **Остановить майнер**, дождитесь завершения клиентов, верните исходные настройки и полётный лист. Проверьте поступление шар на пуле.

[HiveOS custom miner guide](https://hiveon.com/knowledge-base/ASIC-Hub/start_custom_miner/)
