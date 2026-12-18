# NovaMiner 0.5.0 · Closed beta license / Лицензия закрытой беты

**Candidate terms · Условия для кандидата.** A public copy of these terms does not open enrollment or authorize distribution of the software. Публикация текста не открывает набор и не разрешает распространение программы.

## English

### 1. Who may use this build

The licensor is the holder of rights in the original NovaMiner materials identified in the written invitation. The licensee is the invited tester. The invitation must identify both parties, a private contact, the approved archive by version and SHA-256, the permitted rigs and the trial period. If any of these are missing, request a complete invitation before testing. The license starts only after the tester expressly accepts these terms in writing or electronically. Accepting the license and opting into the developer fee are separate decisions.

### 2. Permission and limits

For the trial period, the licensor gives the tester a non-exclusive, non-transferable right to install and run the verified build on those rigs, make a private backup and mine for the tester's designated payout address during evaluation. Obtain the equipment owner's explicit permission for mining, any clock changes and any developer fee. Run only where lawful. Follow applicable export controls and restrictions on destinations, users and use.

Keep the non-public software and confidential invitation material private. Do not resell, publish, sublicense, share the package or offer it as a hosted service. Preserve notices. No title, source code access or trademark rights are granted. These restrictions cover the licensor's own materials only. Public documentation remains subject to its own terms.

### 3. Optional developer fee

- The default is **0%**. To opt in, review the exact developer payout address and pool endpoint supplied with the verified build, then set the JSON field `"fee_consent":"1%"` in the HiveOS custom configuration. Without a configured developer address, or if both Pearl payout addresses match, the fee is 0%. Never enable a fee if either destination is unclear.
- The limit is **1% of active mining time on each GPU**. At most one second may be allocated to the developer per 99 seconds of user work already completed on that GPU. Thirty-six seconds is the upper limit in a fully utilized hour starting with zero credit. No part of an existing balance is withdrawn. Share counts and coin amounts can vary. Electricity and pool charges are separate.
- Developer work uses a separate LuckyPool connection with developer credentials. It must not send your payout address, worker name or password as developer credentials. Your chosen pool receives your public payout address, worker information, configured pool password and shares. Pools can observe connection metadata, including the network address. TCP mining traffic is unencrypted. Never enter private keys, seed phrases or account passwords.
- To withdraw consent, stop mining through HiveOS, remove `fee_consent`, reapply the configuration and verify the new fee status before continuing. A changed fee rate or destination requires fresh disclosure and consent. Stop if the observed destination or behavior differs from the disclosure.

### 4. Third-party rights

[Third-party notices](THIRD_PARTY_NOTICES.md) and the original terms in the package govern third-party components. Those rights and mandatory rights under applicable law prevail over inconsistent restrictions here. You may modify LGPL-covered libraries for your own use and reverse engineer the linked work for debugging such changes to the extent required by the LGPL.

Use embedded NVIDIA components only through this application on systems with NVIDIA GPUs. Respect [NVIDIA's applicable CUDA terms](https://docs.nvidia.com/cuda/archive/12.8.1/eula/index.html). Do not extract, redistribute separately, modify or reverse engineer those components, bypass their protections, remove notices or translate SDK output by reverse engineering to target a non-NVIDIA platform, except as expressly permitted by the applicable terms or mandatory law. No vendor endorsement is implied.

### 5. Risk, reports and end of trial

Mining consumes electricity, generates heat and can interrupt service or damage equipment. Keep cooling, limits and safeguards enabled. Preserve a working rollback configuration. Stop on abnormal temperatures, repeated errors or unexpected connections. To the extent allowed by law, the beta is provided as available without warranties of operation, performance, fitness, safety or earnings. Mandatory protections remain in force.

Reports are voluntary. Use the private channel in the invitation. Remove credentials, addresses, identifiers and personal data. Obtain separate permission before publishing another person's details or results. The trial ends on expiry, on the tester's withdrawal or on written termination for material breach. Stop the software, remove the private copies and restore the previous settings. Third-party rights and confidentiality of non-public materials survive as applicable.

## Русский

### 1. Участники и сборка

Лицензиар — указанный в письменном приглашении правообладатель оригинальных материалов NovaMiner. Лицензиат — приглашённый участник. Приглашение должно определять обе стороны, закрытый канал связи, версию и SHA-256 разрешённого архива, перечень ригов и срок испытаний. Если этих сведений нет, до начала теста запросите полное приглашение. Лицензия начинает действовать после явного письменного или электронного согласия участника с условиями. Комиссию разработчика участник принимает отдельно.

### 2. Права и ограничения

На срок испытаний участник получает неисключительное непередаваемое право устанавливать и запускать проверенную сборку на согласованных ригах, хранить личную резервную копию и во время теста майнить на указанный участником адрес выплат. На майнинг, изменение частот и комиссию разработчика требуется явное разрешение владельца оборудования. Соблюдайте применимое законодательство, включая экспортные ограничения по странам, получателям и целям использования.

Храните непубличную программу и конфиденциальную часть приглашения в закрытом доступе. Не продавайте, не публикуйте, не передавайте и не сублицензируйте пакет. Не предоставляйте программу как размещённый у вас сервис. Сохраняйте уведомления об авторских правах. Лицензия не передаёт исключительных прав, доступа к исходному коду или прав на товарные знаки. Эти ограничения касаются собственных материалов лицензиара. Для открытой документации действуют её условия.

### 3. Добровольная комиссия разработчика

- По умолчанию действует **0%**. Для подключения ознакомьтесь с точным адресом выплат разработчика и адресом пула из проверенной сборки. Затем добавьте поле JSON `"fee_consent":"1%"` в дополнительные настройки майнера в HiveOS. При отсутствии адреса разработчика или совпадении обоих адресов выплат Pearl комиссия равна 0%. Если назначение подключения неясно, оставьте комиссию выключенной.
- Предел — **1% активного времени майнинга каждой карты**. За каждые уже отработанные на пользователя 99 секунд на той же карте разработчику можно выделить до одной секунды. За час непрерывной работы при нулевом начальном остатке это максимум 36 секунд. Средства с баланса не списываются. Число шар и количество монет могут отличаться от доли времени. Электроэнергия и комиссии пула учитываются отдельно.
- Для работы на разработчика используется отдельное подключение к LuckyPool с реквизитами разработчика. Ваш адрес выплат, имя воркера и пароль не должны использоваться как реквизиты разработчика. Выбранный вами пул получает ваш публичный адрес выплат, сведения о воркере, настроенный пароль пула и шары. Пулы видят параметры соединения, включая сетевой адрес. Трафик майнинга по TCP не шифруется. Не вводите приватные ключи, фразы восстановления или пароли от аккаунтов.
- Для отзыва согласия остановите майнер через HiveOS, удалите поле `fee_consent`, примените конфигурацию заново и проверьте статус комиссии перед продолжением работы. Изменение ставки или назначения требует повторного раскрытия условий и согласия. Если соединения или поведение отличаются от заявленных, остановите майнер.

### 4. Права третьих лиц

Для сторонних компонентов действуют [уведомления](THIRD_PARTY_NOTICES.md) и оригинальные условия из пакета. При противоречии сохраняются предоставленные ими и обязательные по закону права. В объёме, предусмотренном LGPL, допускаются изменение библиотек под LGPL для собственного использования и обратный анализ связанной программы для отладки этих изменений.

Используйте встроенные компоненты NVIDIA только через это приложение на системах с GPU NVIDIA. Соблюдайте [применимые условия NVIDIA CUDA](https://docs.nvidia.com/cuda/archive/12.8.1/eula/index.html). Не извлекайте, не распространяйте отдельно, не изменяйте и не подвергайте обратному анализу эти компоненты. Не обходите их защиту, не удаляйте уведомления и не переносите результаты SDK методом обратного анализа на платформы без NVIDIA. Исключения определяют применимые условия и обязательные нормы закона. Упоминание производителей не означает их одобрения.

### 5. Риски, отчёты и завершение

Майнинг расходует электроэнергию и выделяет тепло. Возможны простои и повреждение оборудования. Оставляйте включёнными охлаждение, лимиты и защиту. Сохраните рабочую конфигурацию для отката. При перегреве, повторных ошибках или неожиданных подключениях остановите майнер. В допустимых законом пределах бета предоставляется без гарантий работоспособности, производительности, пригодности, безопасности и дохода. Обязательные гарантии сохраняются.

Отчёты добровольны. Используйте закрытый канал из приглашения. Удалите реквизиты доступа, адреса, идентификаторы и персональные данные. Для публикации чужих данных или результатов получите отдельное согласие. Испытания завершаются по истечении срока, при выходе участника или после письменного уведомления о прекращении лицензии за существенное нарушение. Остановите программу, удалите закрытые копии и восстановите прежние настройки. Права третьих лиц и применимые обязательства по сохранению конфиденциальности остаются в силе.
