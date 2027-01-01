# NovaMiner 0.7.0 Beta для Pearl V3 на NVIDIA

[English](README.md) · [Видеокарты](COMPATIBILITY.md#русский) · [Замеры](BENCHMARKS.md#русский) · [Условия](LICENSE.md#русский)

Теперь NovaMiner можно запустить [напрямую в Linux x86-64](LINUX.md#русский) или [через Custom Miner в HiveOS](HIVEOS.md#установка). **Комиссия разработчика 0%**, у пула своя.

Разгон задаёте вы. NovaMiner сам выбирает ядро по модели карты и проверяет его до начала добычи. Отдельная калибровка для запуска не нужна.

На пуле сравнили сборки **0.7.0** при одинаковом разгоне каждой карты. На RTX 3070 получили **87,04 → 88,12 TH/s**, на 4070 Ti — **144,83 → 148,13**, на 5070 Ti — **216,79 → 217,75**. [Сборки, настройки и потребление девяти карт](BENCHMARKS.md#русский) · [Что изменилось](DEVLOG.md#русский) · [Комиссия по версиям](DEVFEE.md#русский).

## Как начать

[Выбрать архив в GitHub Releases](PACKAGE.md#assets) · [Проверить подпись](SECURITY.md#verification)

До установки сверьте SHA-256 архива с подписанным списком и проверьте [требования к карте](COMPATIBILITY.md#русский). Если подписанного выпуска нет, сохраните текущую версию.

- **[HiveOS Custom Miner](HIVEOS.md#установка).** Скопируйте **Miner name** и **Installation URL** из [полей HiveOS для выбранного выпуска](HIVEOS.md#fields). Выберите свой кошелёк PEARL. В Custom укажите сервер пула в формате `host:port`. [Installation URL](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.0.tar.gz) · При следующих обновлениях в этой ссылке меняйте только `0.7.0` в имени файла.
- **[Linux x86-64](LINUX.md#установка-и-обновление).** Распакуйте `NovaMiner-0.7.0-beta-linux-x86_64.tar.gz` в отдельную пустую папку. [Выберите карты по UUID](LINUX.md#gpu) и [введите четыре параметра](LINUX.md#first-run) в терминале. В Linux адрес имеет вид `stratum+tcp://host:port`.

Нужен пул Pearl V3 с обычным TCP. Данные передаются без шифрования. Используйте доверенную сеть.

## Если у вас 0.6.3 Beta

Сохраните старый лист и проверенную установку для [отката](HIVEOS.md#откат). При [переходе с 0.6.3](HIVEOS.md#обновление) замените в копии листа оба поля — **Miner name** и **Installation URL**. Проверьте разгон в HiveOS. Сохраните пул, имя воркера и порядок всех шин. Пустое поле Extra может подключить все видимые NVIDIA.

## Результаты вашей карты

Если вашей карты ещё нет в [таблице](BENCHMARKS.md#русский), буду особенно благодарен за замер. Укажите модель, версию NovaMiner, TH/s и потребление платы в ваттах. Если помните частоты, смещения и лимит мощности, добавьте их.

Можно **[поделиться замером на GitHub](https://github.com/PhaaNtazm/NovaMiner-Releases/discussions/categories/show-and-tell)** или ответить в теме на [Bitcointalk](https://bitcointalk.org/index.php?topic=5603960.0) либо [форуме HiveOS](https://hiveon.com/forum/t/novaminer-for-mining-pearl-on-nvidia-gpus-in-hiveos/89949). Достаточно одного сообщения.

[Сообщить об ошибке](https://github.com/PhaaNtazm/NovaMiner-Releases/issues). Не публикуйте кошельки, имена воркеров, пароли, файлы настроек и полные логи.

[Сторонние компоненты](THIRD_PARTY_NOTICES.md)
