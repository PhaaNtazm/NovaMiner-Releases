# NovaMiner 0.6.2 · Developer fee / Комиссия разработчика

**The developer fee budget is 1% of each GPU’s active time, including switching.** It is mandatory from the first run. Before installation, verify the archive signature and SHA-256, read the [beta license](BETA.md) and check the destination below. Run this version only if you and the equipment owner accept these terms. This build has no fee switch, checkbox or activation flag.

**Бюджет комиссии составляет 1% активного времени каждой карты с учётом переключений.** Комиссия обязательна с первого запуска. До установки проверьте подпись архива и его SHA-256, прочитайте [лицензию беты](BETA.md) и сверьте реквизиты ниже. Запускайте эту версию только с вашего согласия и согласия владельца оборудования. В этой сборке нет переключателя комиссии, галочки или флага активации.

## Developer payout address · Адрес выплат разработчику

This release changes the PEARL address for `NovaMiner-dev`. Compare the full address below with the one shown at startup. Keep your own payout address in your flight sheet. Your pool, port and the 1% budget stay the same.

В этой сборке изменён адрес PEARL для `NovaMiner-dev`. Сверьте полный адрес в таблице с адресом при запуске. В полётном листе оставьте свой адрес выплат. Пул, порт и бюджет 1% остаются прежними.

| Setting / Параметр | Value / Значение |
|---|---|
| Developer / Получатель | NovaMiner |
| Active time per GPU / Активное время каждой карты | **1%** |
| Pool / Пул | Your Pearl host and port / Ваш сервер и порт Pearl |
| Public Pearl payout address / Публичный адрес выплат PEARL | `prl1pth52wf3sqtk7gzuuxlkw0yp9waf3ljhz26afr5d04ctd4f2jdavs7ufpen` |
| Worker / Воркер | `NovaMiner-dev` |
| Developer mining / Работа разработчика | PEARL only, no NOCK / Только PEARL без NOCK |

## HiveOS · GPU and user rates / Скорость GPU и работа пользователя

Hive shows total completed GPU work over the last four reports (normally 60 seconds), including work for the developer. The console and `rates_v1` split it into user and developer TH/s. Share counters in Hive refer to the user only. Rates are local measurements, not estimated payouts. A lost connection resets the window. A pool that requires account credentials instead of a payout address may refuse the separate developer worker. There is no fallback pool.

Hive показывает всю выполненную работу GPU за четыре последних интервала (обычно 60 секунд), включая комиссию. Лог и `rates_v1` отдельно показывают TH/s пользователя и разработчика. Счётчики шар Hive относятся только к пользователю. Потеря связи сбрасывает окно. Если пул требует аккаунт вместо платёжного адреса, он может отклонить воркер разработчика. Резервный пул не используется.

## English

### What the fee covers

The developer worker uses the address above even if your PEARL address matches it. In that case the same address receives credit under separate workers. Your optional NOCK merge-mining suffix never goes to the developer connection. No funds are transferred out of your wallet. Pool fees and electricity costs are separate. The time budget gives no guarantee of a particular percentage of shares, coins, revenue or total elapsed time.

### How each GPU schedules work

1. **User work comes first.** Each GPU starts a fresh counter. Credit comes from completed main CUDA events, capped at the elapsed time of the corresponding step. Setup, self-tests and idle time earn no credit. The first attempt needs `1782 + 23 × slot` credited seconds. Slot numbers start at zero. Slot 0 needs 29 min 42 s, slot 1 needs 30 min 5 s and slot 15 needs 35 min 27 s. These are minimum amounts of work. The actual start may be later.
2. **One group on this rig.** A single Hive supervisor coordinates 1–16 clients. Only one can start a developer session at a time. The client requests a turn before it connects. A waiting client keeps mining for you and checks again at most once a second. Waiting consumes no attempt and creates no extra pool login. There is no guaranteed order. Independent supervisors do not share the group.
3. **Per-GPU budget.** Once an attempt starts, that GPU must earn another 1,782 credited seconds before its next attempt. The planned window is up to 18 seconds including both switches. The planned fraction is `18 / (1782 + 18) = 1%`. Missed intervals do not accumulate. A restarted client earns fresh credit. Only the restarting slot resets its credit.
4. **Connection.** More than 28 seconds must remain in the client session before an attempt. User work continues while the client waits for a usable developer job, with a connection timeout of 8 seconds. Switching requires a live connection, a drained GPU queue and more than 19 seconds remaining. If the connection or job fails before the switch, the attempt is spent. The group waits 1 second before another client may try.
5. **Return.** Both switches count toward the developer budget only. The scheduler reserves the last second for returning to user work. An outdated job, disconnect, developer rejection, more than 16 submissions awaiting acceptance or a failed submission can end the window early. The client checks the time before each handoff and skips the rest of the batch once the window expires or a handoff fails. A known rejection clears unsent data. An earlier handoff may still complete after user work resumes. The client checks for late replies during a planned 3-second grace period. A delayed poll can finish later. Outstanding replies never count as accepted shares.
6. **Spacing and recovery.** After a normal return, the next group attempt must wait 60 seconds. If the holder dies before recording its return, the group retains a provisional deadline of 86 seconds from the original request (`8 + 18 + 60 = 86`). This does not guarantee a full minute after a crash. A stalled holder can delay attempts until it exits. A full supervisor restart creates a new group and fresh per-client counters.
7. **Overrun.** A GPU operation, driver or OS can stall beyond the planned window. After returning, the client records actual time including both switches. If the window exceeds 18 seconds or cumulative cost exceeds one second per 99 credited user seconds, this client suspends further developer work for the rest of its session. A forced exit can interrupt the final report.

### Monitoring and stopping

The user pool session normally stays open. A separate process uses the developer settings without copying the user login, password or additional payout suffix. Pool traffic uses unencrypted TCP. The pool can observe the connection IP. User-only hashrate may dip temporarily during developer work, especially on one GPU. Check Hive watchdog thresholds before use and keep protections enabled. Hardware or driver faults may still interrupt mining.

Check the destination at startup. Compare worker records on your selected pool. The Hive log reports user shares separately. Inspect the per-slot `fee_v1` array in `/run/novaminer062beta/status.json` using the field guide below. Counters are sampled during the current supervisor run and can span several GPU client sessions. They do not establish that a payment was made.

The per-slot `admission_v1` entries describe the current GPU client session and can be empty before a report arrives. A rising `deferred` count means the client waited its turn. A true `fault` means the group mechanism failed for this client. It may keep mining for you but will not attempt another developer window in this session. Stop in Hive and verify the matching package, `memfd`, `/proc/self/fd` and `OFD` lock support. Group setup failure blocks startup before any new profile is applied. A client join failure can happen later, after clocks were applied.

In `recovery.jsonl`, exit code `55` means the internal compute guard refused startup (`force_reject`). Exit code `56` means the GPU client failed to join the group. Use the complete matching 0.6.2 Hive kit. If the error repeats, stop and follow the recovery instructions in README.txt.

Confirm actual credit in the selected pool’s dashboard. A sent share, an accepted share and a payout are different events. Stop immediately for an unexpected destination, repeated errors or overheating.

An error in the 181–184 range immediately stops the affected calculation. A diagnostic entry is separate from the share counters. It cannot confirm acceptance or payment. Client recovery keeps the same fee rules.

To end participation, stop mining in HiveOS and wait for all clients to exit. Before removing 0.6.2 or switching back, confirm the original clocks are back and `/run/novaminer062beta/clock-undo.json` is absent. Complete pending recovery in 0.6.2. Before upgrading, restore clocks using the version that set them. Never delete the journal manually. Follow the rollback instructions in the kit’s README.txt and check the previous version’s fee before applying its saved sheet.

## Русский

### Что оплачивается

Воркер разработчика использует адрес из таблицы и при совпадении с вашим адресом PEARL. Тогда пул учитывает работу разных воркеров на одном адресе. Дополнительный суффикс совместного майнинга NOCK в соединение разработчика не передаётся. Деньги из вашего кошелька не переводятся. Комиссии пула и электричество учитываются отдельно. Бюджет времени не гарантирует определённую долю шар, монет, дохода или общего времени работы.

### Как карта распределяет работу

1. **Сначала пользователь.** Каждый клиент GPU начинает с нулевого счётчика. В зачёт идёт длительность завершённых основных вычислений по событиям CUDA в пределах времени соответствующего шага. Подготовка, самопроверка и простой не учитываются. Для первой попытки требуется `1782 + 23 × номер слота` зачтённых секунд. Нумерация начинается с нуля. Для слота 0 порог равен 29 мин 42 с, для слота 1 — 30 мин 5 с, для слота 15 — 35 мин 27 с. Фактическое начало может быть позже.
2. **Общая очередь.** Один управляющий процесс Hive координирует 1–16 клиентов. Только один из них может начать комиссионную сессию в данный момент. Клиент запрашивает очередь до подключения. В ожидании он продолжает майнить для вас и проверяет доступ не чаще раза в секунду. Попытка не расходуется, отдельное подключение к пулу не открывается. Строгий порядок карт не гарантирован. Независимые управляющие процессы работают с разными группами.
3. **Бюджет каждой карты.** После начала попытки до следующей нужно зачесть ещё 1782 секунды работы пользователя на этой карте. На окно планируется до 18 секунд вместе с обоими переходами. Расчётная доля равна `18 / (1782 + 18) = 1%`. Пропущенные интервалы не накапливаются. При перезапуске отдельного клиента заново накапливает время только его карта.
4. **Подключение.** До конца сессии клиента должно оставаться более 28 секунд. Пока карта работает на пользователя, планировщик ждёт подходящее задание разработчика. На подключение отведено 8 секунд. Для перехода нужны действующее соединение, завершение очереди GPU и более 19 секунд до конца сессии. Если подключение или получение задания сорвалось до переключения, попытка израсходована. Другому клиенту разрешено пробовать через 1 секунду.
5. **Возврат.** Оба перехода учитываются только в затратах разработчика. Последнюю секунду окна планировщик оставляет для возврата к заданиям пользователя. Досрочный возврат возможен при устаревшем задании, обрыве связи, отклонённой шаре разработчика, более чем 16 отправках без подтверждения приёма или неудачной отправке. Клиент проверяет время перед передачей каждого результата. Если срок истёк или передача не удалась, оставшиеся результаты пакета пропускаются. Получив отказ пула, клиент очищает неотправленную часть очереди. Передача ранее поставленного в очередь результата может завершиться уже после возврата. На сбор задержанных ответов отводится 3 секунды. При задержке опроса проверка может закончиться позже. В счёт принятых шар идут только подтверждённые результаты.
6. **Пауза и восстановление.** После штатного возврата группа ждёт 60 секунд до следующей попытки. Если клиент завершился до записи времени возврата, в группе остаётся резервный срок в 86 секунд от начала запроса (`8 + 18 + 60 = 86`). Полная минута после аварии не гарантирована. Зависший клиент может задержать попытки до своего завершения. При полном перезапуске управляющего процесса создаётся новая группа, клиенты начинают отсчёт заново.
7. **Перерасход.** Долгая операция GPU, зависание драйвера или ОС могут задержать возврат. При завершении перехода клиент учитывает фактическое время с переключениями. Если окно превысило 18 секунд или суммарные затраты превысили одну секунду на 99 зачтённых секунд пользователя, дальнейшая работа на разработчика приостанавливается до конца сессии этого клиента. Принудительное завершение может прервать запись итоговой статистики.

### Проверка и остановка

Обычно соединение с пользовательским пулом сохраняется. Отдельный процесс использует настройки разработчика без копирования логина, пароля и дополнительного суффикса выплат пользователя. Трафик пула идёт по TCP без шифрования. Пул видит IP подключения. Во время комиссионного задания показания пользовательского хешрейта могут временно снижаться, особенно на одной карте. Перед запуском проверьте пороги watchdog Hive и оставьте защиту включённой. Сбои карты или драйвера могут прервать майнинг.

При запуске сверьте получателя. Проверьте обоих воркеров на выбранном пуле. В журнале Hive шары пользователя выводятся отдельно. В файле `/run/novaminer062beta/status.json` массив `fee_v1` содержит данные по слотам. Счётчики обновляются периодически в рамках текущего запуска управляющего процесса и могут охватывать несколько сессий клиента GPU. Сами по себе они не подтверждают выплату.

Записи массива `admission_v1` относятся к текущей сессии клиента каждой карты. До первого отчёта запись может быть пустой. Рост `deferred` означает, что клиент ждал своей очереди. Значение true в поле `fault` означает сбой координации. Клиент может продолжать майнить для вас, но больше не запрашивает комиссионные окна в этой сессии. Остановите майнер в Hive. Проверьте комплект, поддержку `memfd`, доступ к `/proc/self/fd` и блокировки `OFD`. Если создать группу не удалось, запуск останавливается до применения нового профиля. При присоединении отдельного клиента ошибка может возникнуть позже, когда частоты уже изменены.

В журнале `recovery.jsonl` код выхода `55` означает запрет старта встроенной проверкой вычислительного ядра (`force_reject`). Код выхода `56` означает, что клиент GPU не смог войти в группу. Используйте единый комплект Hive версии 0.6.2. Если ошибка повторяется, остановите майнер и выполните восстановление по README.txt.

Фактические начисления проверяйте на выбранном пуле. Отправка шары, её приём и выплата — три разных события. При неожиданном адресе, повторных ошибках или перегреве немедленно остановите майнер.

При ошибке 181–184 клиент сразу прекращает затронутый расчёт. Диагностическая запись хранится отдельно от счётчиков шар и не подтверждает приём шары или выплату. При восстановлении клиента правила комиссии сохраняются.

Чтобы прекратить участие, остановите майнер в HiveOS и дождитесь выхода всех клиентов. До удаления 0.6.2 или отката проверьте возврат исходных частот и отсутствие файла `/run/novaminer062beta/clock-undo.json`. Завершите восстановление в 0.6.2. Перед обновлением верните частоты в той версии, которая их изменила. Не удаляйте журнал вручную. Следуйте инструкции по откату из файла README.txt в комплекте и проверьте комиссию прежней версии перед применением её сохранённого листа.

## Local counters / Локальные счётчики

| Field / Поле | Meaning / Значение |
|---|---|
| `user_ns` | Credited user work in nanoseconds / Зачтённое время пользователя в наносекундах |
| `cost_ns` | Developer window cost including transitions / Длительность интервалов с переходами в наносекундах |
| `compute_ns` | Time inside developer execution steps, included in cost / Время шагов вычислений разработчика в составе затрат |
| `percent` | `100 × cost_ns / (user_ns + cost_ns)`, rounded to five decimals / Доля учтённых затрат с округлением до пяти знаков |
| `attempts`, `windows` | Connection attempts and windows entered / Попытки подключения и начавшиеся интервалы |
| `blocks` | Logical work blocks, not network rewards / Логические блоки вычислений, без привязки к наградам сети |
| `submitted`, `accepted`, `rejected`, `stale` | Developer share counters / Счётчики шар разработчика |
| `phase`, `reason` | Current phase and recorded reason, including `suspended` and `budget_exceeded` / Текущая фаза и записанная причина, в том числе приостановка и превышение бюджета |

A `rejected` reason may also indicate more than 16 pending submissions. Check the separate `rejected` share counter for actual pool refusals.

Причина `rejected` возможна и при наличии более 16 отправок без подтверждения. Число фактических отказов пула смотрите в отдельном счётчике шар `rejected`.

## Time counters / Учёт времени

In `fee_v1`, both percentages use `user_ns + cost_ns` as their denominator. `percent` shows total time charged to the fee budget, including transitions. `compute_percent` covers the portion timed in the developer job execution calls, including any waits inside them. `other_cost_ns` is the difference in nanoseconds. `above_budget` flags a measured cost above 1% even when the rounded display shows 1.00%. See item 7 for suspension. No deficit is collected after a missed window.

В массиве `fee_v1` оба процента рассчитаны от суммы `user_ns + cost_ns`. Поле `percent` показывает долю затрат вместе с переключениями, а `compute_percent` — время внутри вызовов обработки задания разработчика, включая ожидание. Разница в наносекундах записана в `other_cost_ns`. Поле `above_budget` показывает превышение 1% до округления. Приостановка описана в пункте 7. За пропущенные окна доплаты нет.
