**[Скачать NovaMiner 0.7.1 Beta · комиссия 0%](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.7.1-beta)**

Метка **Latest** на GitHub осталась у 0.5.7 с комиссией 1%. Более новые беты выходят как Pre-release.

# NovaMiner 0.7.1 Beta · Pearl V3 · NVIDIA

[English](README.md) · [Видеокарты](COMPATIBILITY.md#русский) · [Замеры](BENCHMARKS.md#русский) · [Условия](LICENSE.md#русский)

[Linux x86-64](LINUX.md#русский) · [HiveOS Custom Miner](HIVEOS.md#установка) · **0% разработчику**. У пула своя комиссия.

**Что меняется при обновлении.** Ядро выбирается автоматически. Разгон, пул и список карт менять не нужно.

На **RTX 3060 12 ГБ и RTX 3070 Laptop 8 ГБ** изменилась подготовка данных. На **RTX 5090 32 ГБ** майнер начинает готовить следующую работу раньше. Остальные карты, в том числе настольная 3070, 4070, 4090 и 5070 Ti, используют прежний вариант 0.7.0.

[Результаты по моделям](BENCHMARKS.md#русский) относятся к опытным сборкам. [Что изменилось](DEVLOG.md#русский) · [Комиссия по версиям](DEVFEE.md#русский).

**HiveOS с 0.7.0.** Сохраните рабочую установку и полётный лист. В копии листа с адресом `/download/hiveos/` замените в имени архива `0.7.0` на `0.7.1`. Имя `novaminer` и настройки оставьте прежними. [Проверка кэша, версии и возврат](HIVEOS.md#обновление).

## Как начать

[Выбрать архив в GitHub Releases](PACKAGE.md#assets) · [Проверить подпись](SECURITY.md#verification)

До установки сверьте SHA-256 архива с подписанным списком и проверьте [требования к карте](COMPATIBILITY.md#русский). Если подписанного выпуска нет, сохраните текущую версию.

- **[HiveOS Custom Miner](HIVEOS.md#установка).** Скопируйте **Miner name** и **Installation URL** из [полей HiveOS для выбранного выпуска](HIVEOS.md#fields). Выберите свой кошелёк PEARL. В Custom укажите сервер пула в формате `host:port`. [Installation URL](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.1.tar.gz).
- **[Linux x86-64](LINUX.md#установка-и-обновление).** Распакуйте `NovaMiner-0.7.1-beta-linux-x86_64.tar.gz` в отдельную пустую папку. [Выберите карты по UUID](LINUX.md#gpu) и [введите четыре параметра](LINUX.md#first-run) в терминале. В Linux адрес имеет вид `stratum+tcp://host:port`.

Нужен пул Pearl V3 с обычным TCP. Данные передаются без шифрования. Используйте доверенную сеть.

## Если у вас 0.6.3 Beta

Сохраните старый лист и проверенную установку для [отката](HIVEOS.md#откат). При [переходе с 0.6.3](HIVEOS.md#обновление) замените в копии листа оба поля — **Miner name** и **Installation URL**. Проверьте разгон в HiveOS. Сохраните пул, имя воркера и порядок всех шин. Пустое поле Extra может подключить все видимые NVIDIA.

## Результаты вашей карты

Если вашей карты ещё нет в [таблице](BENCHMARKS.md#русский), буду особенно благодарен за замер. Укажите модель, версию NovaMiner, TH/s и потребление платы в ваттах. Если помните частоты, смещения и лимит мощности, добавьте их.

Можно **[поделиться замером на GitHub](https://github.com/PhaaNtazm/NovaMiner-Releases/discussions/categories/show-and-tell)** или ответить в теме на [Bitcointalk](https://bitcointalk.org/index.php?topic=5603960.0) либо [форуме HiveOS](https://hiveon.com/forum/t/novaminer-for-mining-pearl-on-nvidia-gpus-in-hiveos/89949). Достаточно одного сообщения.

[Сообщить об ошибке](https://github.com/PhaaNtazm/NovaMiner-Releases/issues). Не публикуйте кошельки, имена воркеров, пароли, файлы настроек и полные логи.

[Сторонние компоненты](THIRD_PARTY_NOTICES.md)
