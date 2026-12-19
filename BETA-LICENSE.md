# NovaMiner 0.5.7 · Closed beta license / Лицензия закрытой беты

**Candidate terms · Условия для кандидата.** A public copy of these terms does not open enrollment or authorize distribution of the software. Публикация текста не открывает набор и не разрешает распространение программы.

**0.5.7 requires a 1% developer fee budget per GPU. There is no built-in off switch.** Review the developer payout address in `DEVFEE.md` and the LuckyPool endpoint below before accepting this version. You may decline installation or stop and remove the miner at any time.

**В 0.5.7 обязателен бюджет комиссии разработчика 1% на каждую карту. Встроенного выключателя нет.** До принятия этих условий проверьте адрес выплат разработчика в `DEVFEE.md` и адрес LuckyPool ниже. Вы можете отказаться от установки или в любое время остановить и удалить майнер.

## English

### 1. Who may use this build

The licensor is the holder of rights in the original NovaMiner materials identified in the written invitation. The licensee is the invited tester. The invitation must identify both parties, a private contact, the approved archive by version and SHA-256, the permitted rigs and the trial period. If any of these are missing, request a complete invitation before testing. The license starts only after the tester expressly accepts these terms in writing or electronically. Before installation, the tester must knowingly choose 0.5.7 and expressly accept the mandatory fee described in section 3.

### 2. Permission and limits

For the trial period, the licensor gives the tester a non-exclusive, non-transferable right to install and run the verified build on those rigs, make a private backup and mine for the tester's designated payout address during evaluation. Obtain the equipment owner's explicit permission for mining, any clock changes and the mandatory developer fee. Run only where lawful. Follow applicable export controls and restrictions on destinations, users and use.

Keep the non-public software and confidential invitation material private. Do not resell, publish, sublicense, share the package or offer it as a hosted service. Preserve notices. No title, source code access or trademark rights are granted. These restrictions cover the licensor's own materials only. Public documentation remains subject to its own terms.

### 3. Mandatory developer fee budget

- **Rate and recipient.** This build allocates **1% of active mining time per GPU** to the NovaMiner developer. The exact public Pearl payout address in `DEVFEE.md` in the verified 0.5.7 kit forms part of these terms. The developer connection uses LuckyPool at `stratum+tcp://pearl-ru.luckypool.io:3361` with the separate worker `NovaMiner-dev`. Review both addresses in the signed kit before installation. If the details are missing, ambiguous or inconsistent, do not install.
- **Accounting.** The miner may schedule up to one second of developer work and switching costs per 99 seconds of user work already completed on that GPU. A fully active hour starting with zero credit therefore budgets up to 36 seconds. The budget applies even when the user and developer payout addresses match. The developer worker remains separate in that case. No existing balance is debited. Failed or unavailable windows can be skipped without a later surcharge. This time budget does not guarantee a precise share count, percentage of rewards or wall-clock duration. Electricity and pool charges are separate.
- **Connections.** The separate session uses the developer settings supplied with this build. It must not copy credentials from your mining profile. The user pool receives your public payout address, worker information, configured pool password and shares. Pools can observe connection metadata including the network address. Mining traffic uses unencrypted TCP. Never enter private keys, seed phrases or account passwords.
- **Choice and termination.** The fee is part of 0.5.7 and cannot be disabled in its configuration. Acceptance of an earlier version does not authorize this build. If you decline these terms, do not install or run it. You may end the trial at any time by stopping the miner through HiveOS, removing this build and restoring your previous configuration. A change to the rate or destination requires fresh disclosure and explicit consent. Stop on any unexpected connection or fee behavior.

### 4. Third-party rights

[Third-party notices](THIRD_PARTY_NOTICES.md) and the original terms in the package govern third-party components. Those rights and mandatory rights under applicable law prevail over inconsistent restrictions here. You may modify LGPL-covered libraries for your own use and reverse engineer the linked work for debugging such changes to the extent required by the LGPL.

Use embedded NVIDIA components only through this application on systems with NVIDIA GPUs. Respect [NVIDIA's applicable CUDA terms](https://docs.nvidia.com/cuda/archive/12.8.1/eula/index.html). Do not extract, redistribute separately, modify or reverse engineer those components, bypass their protections, remove notices or translate SDK output by reverse engineering to target a non-NVIDIA platform, except as expressly permitted by the applicable terms or mandatory law. No vendor endorsement is implied.

### 5. Risk, reports and end of trial

Mining consumes electricity, generates heat and can interrupt service or damage equipment. Keep cooling, limits and safeguards enabled. Preserve a working rollback configuration. Stop on abnormal temperatures, repeated errors or unexpected connections. To the extent allowed by law, the beta is provided as available without warranties of operation, performance, fitness, safety or earnings. Mandatory protections remain in force.

Reports are voluntary. Use the private channel in the invitation. Remove credentials, addresses, identifiers and personal data. Obtain separate permission before publishing another person's details or results. The trial ends on expiry, on the tester's withdrawal or on written termination for material breach. Stop the software, remove the private copies and restore the previous settings. Third-party rights and confidentiality of non-public materials survive as applicable.

## Русский

### 1. Участники и сборка

Лицензиар — указанный в письменном приглашении правообладатель оригинальных материалов NovaMiner. Лицензиат — приглашённый участник. Приглашение должно определять обе стороны, закрытый канал связи, версию и SHA-256 разрешённого архива, перечень ригов и срок испытаний. Если этих сведений нет, до начала теста запросите полное приглашение. Лицензия начинает действовать после явного письменного или электронного согласия участника с условиями. До установки участник должен осознанно выбрать версию 0.5.7 и явно согласиться с обязательной комиссией, указанной в разделе 3.

### 2. Права и ограничения

На срок испытаний участник получает неисключительное непередаваемое право устанавливать и запускать проверенную сборку на согласованных ригах, хранить личную резервную копию и во время теста майнить на указанный участником адрес выплат. На майнинг, изменение частот и комиссию разработчика требуется явное разрешение владельца оборудования. Соблюдайте применимое законодательство, включая экспортные ограничения по странам, получателям и целям использования.

Храните непубличную программу и конфиденциальную часть приглашения в закрытом доступе. Не продавайте, не публикуйте, не передавайте и не сублицензируйте пакет. Не предоставляйте программу как размещённый у вас сервис. Сохраняйте уведомления об авторских правах. Лицензия не передаёт исключительных прав, доступа к исходному коду или прав на товарные знаки. Эти ограничения касаются собственных материалов лицензиара. Для открытой документации действуют её условия.

### 3. Обязательный бюджет комиссии разработчика

- **Ставка и получатель.** Эта версия предусматривает **1% активного времени майнинга каждой карты** для разработчика NovaMiner. Точный публичный адрес выплат Pearl в файле `DEVFEE.md` проверенного комплекта 0.5.7 является частью этих условий. Подключение разработчика идёт к LuckyPool по адресу `stratum+tcp://pearl-ru.luckypool.io:3361` с отдельным воркером `NovaMiner-dev`. До установки проверьте оба адреса в подписанном комплекте. Если данные отсутствуют, неясны или расходятся, не устанавливайте сборку.
- **Учёт.** На каждые уже отработанные на пользователя 99 секунд той же карты майнер может запланировать до одной секунды на работу разработчика и переключение. При непрерывной работе в течение часа с нулевым начальным остатком бюджет составляет до 36 секунд. Он применяется и при совпадении адресов выплат пользователя и разработчика. В этом случае отдельный воркер разработчика сохраняется. Средства с баланса не списываются. При ошибках или недоступности пула интервалы могут пропускаться без последующей доплаты. Бюджет времени не гарантирует точное число шар, долю дохода или длительность по часам. Электроэнергия и комиссии пула учитываются отдельно.
- **Соединения.** Отдельное подключение использует заданные в сборке реквизиты разработчика. Копировать реквизиты из пользовательского профиля в это соединение нельзя. Выбранный пользователем пул получает публичный адрес выплат, имя воркера, настроенный пароль пула и шары. Пулы видят параметры соединения, включая сетевой адрес. Трафик майнинга по TCP не шифруется. Не вводите приватные ключи, фразы восстановления или пароли от аккаунтов.
- **Выбор и прекращение использования.** В версии 0.5.7 отключение комиссии через настройки не предусмотрено. Согласие с условиями предыдущей версии не распространяется на 0.5.7. При несогласии не устанавливайте и не запускайте сборку. В любое время можно прекратить испытания, остановить майнер через HiveOS, удалить эту сборку и восстановить прежние настройки. Изменение ставки или назначения требует повторного раскрытия условий и явного согласия. При неожиданном подключении или отклонении в расчёте комиссии остановите программу.

### 4. Права третьих лиц

Для сторонних компонентов действуют [уведомления](THIRD_PARTY_NOTICES.md) и оригинальные условия из пакета. При противоречии сохраняются предоставленные ими и обязательные по закону права. В объёме, предусмотренном LGPL, допускаются изменение библиотек под LGPL для собственного использования и обратный анализ связанной программы для отладки этих изменений.

Используйте встроенные компоненты NVIDIA только через это приложение на системах с GPU NVIDIA. Соблюдайте [применимые условия NVIDIA CUDA](https://docs.nvidia.com/cuda/archive/12.8.1/eula/index.html). Не извлекайте, не распространяйте отдельно, не изменяйте и не подвергайте обратному анализу эти компоненты. Не обходите их защиту, не удаляйте уведомления и не переносите результаты SDK методом обратного анализа на платформы без NVIDIA. Исключения определяют применимые условия и обязательные нормы закона. Упоминание производителей не означает их одобрения.

### 5. Риски, отчёты и завершение

Майнинг расходует электроэнергию и выделяет тепло. Возможны простои и повреждение оборудования. Оставляйте включёнными охлаждение, лимиты и защиту. Сохраните рабочую конфигурацию для отката. При перегреве, повторных ошибках или неожиданных подключениях остановите майнер. В допустимых законом пределах бета предоставляется без гарантий работоспособности, производительности, пригодности, безопасности и дохода. Обязательные гарантии сохраняются.

Отчёты добровольны. Используйте закрытый канал из приглашения. Удалите реквизиты доступа, адреса, идентификаторы и персональные данные. Для публикации чужих данных или результатов получите отдельное согласие. Испытания завершаются по истечении срока, при выходе участника или после письменного уведомления о прекращении лицензии за существенное нарушение. Остановите программу, удалите закрытые копии и восстановите прежние настройки. Права третьих лиц и применимые обязательства по сохранению конфиденциальности остаются в силе.
