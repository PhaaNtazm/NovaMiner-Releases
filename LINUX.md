# NovaMiner 0.7.1 Beta · Linux x86-64

[Русский](#русский) · [English](#english) · [Первый запуск / First run](#first-run) · [Проверка канала / Pipe check](#pipe) · [HiveOS](HIVEOS.md)

## Русский

### Установка и обновление

В 0.7.1 клиент проверяет возможности ядра Linux для защиты канала восстановления. При отказе проверьте [системные требования](COMPATIBILITY.md#перед-первым-запуском) до запуска.

1. Сверьте [условия](LICENSE.md#русский), [оборудование и пределы](COMPATIBILITY.md#русский), затем [подпись и сумму архива Linux](PACKAGE.md#русский). При отсутствии выпуска или несовпадении реквизитов остановитесь. Для HiveOS нужен другой архив.
2. Сохраните прежний архив, подпись, настройки и каталог. От обычного пользователя распакуйте новый архив в отдельную пустую папку. Перейдите в распакованный каталог `NovaMiner-0.7.1-beta-linux-x86_64/`, где находится `client.py`. Выполните команду проверки из [таблицы команд](#commands). Сверьте версию `0.7.1-beta` и комиссию разработчика 0%. Эта проверка касается файлов и механизма восстановления. Карту и пул проверяют отдельно.
3. Остановите прежний клиент и дождитесь завершения всех его процессов и восстановления частот. Проверьте прежние настройки частот и лимит мощности. [Выберите карты по UUID](#gpu). Если `TMPDIR` не задана, клиент проверит и использует `/tmp`. Если переменная задана, нужен существующий локальный каталог пользователя с абсолютным путём без символических ссылок. При ошибке пути клиент остановится. Настройки храните вне установки. Задайте более строгие пределы владельца через [NOVA_OWNER_LIMITS](COMPATIBILITY.md#limits), если они требуются.
4. Команда совместимости опрашивает оборудование. Калибровка и работа с пулом нагружают видеокарты. Для них нужны разрешение и проверенные защиты. Частоты задаёте вы. Перед добычей майнер проверяет назначенное для каждой карты ядро. Старые записи подбора игнорируются. Не переносите их или файлы восстановления между установками.

Команда `--calibrate` сравнивает варианты ядер под нагрузкой без подключения к пулу и выводит результат. Она не подтверждает работу с пулом и не сохраняет выбор для следующего запуска добычи.

### Ввод для пула

`--run` принимает стандартный ввод **только через закрытый канал pipe или FIFO**. Ввод с терминала и перенаправление из обычного файла (`< file`) отклоняются. Для именованного канала ограничьте доступ своим пользователем и проверьте источник. Не используйте аргументы команд, переменные окружения, историю оболочки или журналы для самих данных.

Доверенный локальный источник должен передать четыре непустые строки в [указанном порядке](#input) и закрыть канал. Каждая строка содержит 1–512 байт до LF, без CR и управляющих символов. Пул должен поддерживать Pearl V3 и обычный TCP. Передача на пул не шифруется. Используйте доверенную сеть. Никогда не передавайте пароль аккаунта, сид-фразу или приватный ключ.

**[Первый запуск в терминале](#first-run)** работает без своей программы. Для автоматизации можно использовать [свой источник](#source). Не передавайте лишних строк. [Проба канала](#pipe) использует только фиктивные данные.

### Проверка и откат

Сверьте полную версию, выбранные карты, действующие частоты и лимиты, свежую скорость каждой карты и воркера у пула. Текущие цифры не подтверждают штатное завершение. При выходе проверьте причину остановки каждой карты и код завершения программы.

После переподключения дождитесь свежей работы. Подтверждение прежнего задания не доказывает, что новый сеанс работает. Если карта остановилась, сначала проверьте причину.

**Отправка без подтверждения.** Если исход отправки неизвестен, не повторяйте её. Проверьте журнал и состояние пула.

**`nonce_namespace` означает, что для карты исчерпан диапазон работы.** Остановите автоматические повторы. Не повторяйте работу на том же входе и не сбрасывайте счётчик. Не переносите остаток работы на другую карту. Перезапуск, откат, смена ядра, цели или ID задания не доказывают, что вход новый. Переходите к работе только после подтверждения независимого входа. При сомнении оставьте карту остановленной.

При защитной остановке сначала установите причину и восстановите безопасные условия. Для отката штатно остановите новый клиент, дождитесь выхода дочерних процессов и восстановления профиля. Повторно проверьте прежний архив и его установку. Верните прежний каталог с его настройками и ограничениями. Исключите одновременную работу двух версий на одной карте. [Инструкция для 0.7.0](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/LINUX.md#проверка-и-откат).

## English

### Install and upgrade

In 0.7.1 the client checks whether the Linux kernel can protect the recovery channel. If the check fails, review the [system requirements](COMPATIBILITY.md#before-first-use) before starting.

1. Check the [terms](LICENSE.md#english), [hardware and operating limits](COMPATIBILITY.md#english), then the [signature and digest of the Linux archive](PACKAGE.md#english). Stop if the release is unavailable or the details differ. HiveOS uses a separate archive.
2. Keep the previous archive, signature, settings and installation directory. As a regular user, extract the new archive into a separate empty directory. Enter the extracted `NovaMiner-0.7.1-beta-linux-x86_64/` directory containing `client.py`. Run the file check from the [command table](#commands). Check for `0.7.1-beta` and a 0% developer fee. This tests file integrity and recovery features. The GPU and pool need separate checks.
3. Stop the previous client and wait for all processes to exit and clocks to recover. Check your existing clock settings and power limit. [Select GPUs by UUID](#gpu). If `TMPDIR` is unset, the client checks and uses `/tmp`. If set, it must be an absolute path to an existing local directory you own, without symlinks. An invalid path stops startup. Keep settings outside the installation. Set stricter owner limits through [NOVA_OWNER_LIMITS](COMPATIBILITY.md#operating-limits) if required.
4. The compatibility command queries hardware. Calibration and pool operation put GPUs under load and require permission and verified safeguards. You control the clocks. Before mining, NovaMiner checks the kernel assigned to each GPU and ignores previous tuning records. Do not copy those records or recovery files between installations.

The `--calibrate` command compares kernels under load without connecting to a pool and reports the result. It does not confirm pool operation or save a selection for the next mining run.

### Pool input

`--run` accepts standard input **only through a private pipe or FIFO**. Direct terminal input and redirection from a regular file (`< file`) are rejected. For a named pipe, restrict access to your user and check who supplies the data. Keep the values themselves out of arguments, environment variables, shell history and logs.

A trusted local source must write four nonempty lines in the [specified order](#input), then close the pipe. Each line contains 1–512 bytes before LF, with no CR or control characters. Use a Pearl V3 pool that supports plain TCP. The connection to the pool is unencrypted. Use a trusted network. Never supply an account password, seed phrase or private key.

**[First run in a terminal](#first-run)** needs no custom program. For automation, you can use [your own source](#source). Do not send extra lines. The [pipe check](#pipe) uses dummy values only.

### Check and roll back

Check the full version, selected GPUs, actual clocks and limits, current rate for each card and the worker at the pool. Live readings do not confirm a clean shutdown. At exit, check each GPU’s stop reason and the program exit code.

After reconnecting, wait for fresh work. A reply to an earlier job cannot establish that the new session is running. If a GPU stopped, first check its stop reason.

**Unconfirmed submission.** Never resend a submission with an unknown outcome. Check the log and pool status.

**`nonce_namespace` means the GPU has exhausted its work range.** Prevent automatic retries. Never retry the same input or reset the counter. Do not move remaining work to another GPU. A restart, rollback, kernel change, target change or new job ID cannot establish that the input is new. Resume only on confirmed independent input. If unsure, keep the card stopped.

After a protective stop, identify the cause and restore safe conditions first. To roll back, stop the new client normally and wait for child processes to exit and the profile to recover. Verify the previous archive and installation again. Restore the earlier directory with its own settings and limits. Keep each GPU under the control of just one version. [0.7.0 instructions](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/LINUX.md#check-and-roll-back).

## Commands

| Действие / Action | Bash |
|---|---|
| Проверка файлов / File check | `python3 -IBS client.py --verify` |
| Совместимость / Compatibility | `python3 -IBS client.py --compatibility` |
| Калибровка без пула, с нагрузкой / Optional offline calibration under load | `python3 -IBS client.py --calibrate` |

## GPU

В терминале Bash из папки с `client.py` выведите модели и полные UUID. Остановите прежний клиент и дождитесь восстановления частот до проверки совместимости.

In Bash, run this from the directory containing `client.py` to list models and full UUIDs. Stop the old client and wait for clock recovery before checking compatibility.

~~~bash
nvidia-smi --query-gpu=name,uuid --format=csv,noheader
~~~

Скопируйте полное значение от `GPU-` до конца строки. Для нескольких карт соедините UUID запятыми без пробелов в нужном порядке. В том же терминале выполните блок и вставьте свой список по запросу. Сверьте выбранные карты и защиты. При ошибке или несовпадении остановитесь.

Copy each full UUID starting with `GPU-`. For multiple GPUs, use commas without spaces in the order you want. Run this block in the same terminal and paste your list at the prompt. Check the selected cards and safeguards. Stop on any error or mismatch.

~~~bash
read -r -p 'GPU UUID(s): ' CUDA_VISIBLE_DEVICES &&
  [[ "$CUDA_VISIBLE_DEVICES" == GPU-?* ]] &&
  export CUDA_VISIBLE_DEVICES &&
  python3 -IBS client.py --compatibility
~~~

## First run

**Запуск на пуле с нагрузкой.** После успешной проверки в том же терминале вставьте блок целиком. Вводите по одному значению после запроса и нажимайте Enter. Все четыре ответа скрыты. После четвёртого начнётся работа. Для отмены до запуска нажмите Ctrl+C. В Linux введите `stratum+tcp://HOST:PORT`, в HiveOS в поле Pool URL укажите только `HOST:PORT`. Замените HOST и PORT данными пула. [Порядок ввода](#input). Калибровка не нужна.

**This starts mining under load.** After a successful check, paste the whole block into the same terminal. Wait for each prompt and press Enter after each value. All four entries are hidden. Mining starts after the fourth. Press Ctrl+C to cancel before startup. Linux needs `stratum+tcp://HOST:PORT`. HiveOS uses just `HOST:PORT` in Pool URL. Replace HOST and PORT with your pool’s values. [Input order](#input). Calibration is optional.

~~~bash
python3 -IBS -c '
import getpass, os, sys, warnings
if not os.isatty(0) or not os.environ.get("CUDA_VISIBLE_DEVICES"):
    sys.exit("Use a terminal and select GPUs first")
warnings.simplefilter("error", getpass.GetPassWarning)
rows = []
for prompt in ("Pool URL / Пул", "Payout address / Адрес выплаты",
               "Worker / Воркер", "Mining password / Пароль для майнинга"):
    value = getpass.getpass(prompt + "> ").encode("utf-8")
    if not 1 <= len(value) <= 512 or any(b < 32 or b == 127 for b in value):
        sys.exit("Invalid input")
    rows.append(value)
if not rows[0].startswith(b"stratum+tcp://"):
    sys.exit("Use stratum+tcp://HOST:PORT")
data = b"\n".join(rows) + b"\n"
reader, writer = os.pipe()
if os.write(writer, data) != len(data):
    sys.exit("Incomplete input")
os.close(writer)
os.dup2(reader, 0)
os.close(reader)
os.execv(sys.executable, [sys.executable, "-IBS", "client.py", "--run"])
'
~~~

[Проверка и откат](#проверка-и-откат) · [Check and roll back](#check-and-roll-back)

## Source

Если у вас уже есть доверенная программа, используйте её вместо блока выше. `SOURCE` содержит только путь к ней. Она выводит четыре строки в канал и завершает работу.

If you already have a trusted program, use it instead of the interactive block. Set `SOURCE` to its path only. It must write the four lines into the pipe and exit.

~~~bash
"${SOURCE:?Set the trusted program path first}" | python3 -IBS client.py --run
~~~

## Input

1. `stratum+tcp://HOST:PORT` · Сервер пула / Pool endpoint
2. Публичный адрес выплаты / Public payout address
3. Имя воркера / Worker name
4. Пароль для майнинга по правилам пула / Mining password required by the pool

## Pipe

**Bash · Проверка без майнера, сети и настоящих данных. Не заменяйте примеры своими значениями.**  
**Bash · No miner, network or real data. Leave the dummy values unchanged.**

~~~bash
(
  set -euo pipefail
  demo_source() {
    printf '%s\n' 'stratum+tcp://pool.invalid:1234' 'DEMO' 'worker_1' 'x'
  }
  demo_source | python3 -IBS -c '
import os, stat, sys
if not stat.S_ISFIFO(os.fstat(0).st_mode):
    sys.exit("pipe/FIFO required")
rows = [sys.stdin.buffer.readline(514) for _ in range(4)]
if any(not r.endswith(b"\n") or not 1 <= len(r)-1 <= 512 or
       any(c < 32 or c == 127 for c in r[:-1]) for r in rows):
    sys.exit("invalid input")
if not rows[0].startswith(b"stratum+tcp://") or sys.stdin.buffer.read(1):
    sys.exit("check endpoint and line count")
print("OK: pipe/FIFO, 4 LF")
'
)
~~~

`OK: pipe/FIFO, 4 LF` подтверждает формат примера. При ошибке не переходите к запуску.  
`OK: pipe/FIFO, 4 LF` confirms the example’s format. Stop on any error.
