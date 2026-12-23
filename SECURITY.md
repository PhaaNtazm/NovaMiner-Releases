# Verify NovaMiner 0.6.2 Beta · Проверка NovaMiner 0.6.2 Beta

[English](README.md) · [На русском](README.ru.md) · [Release / Страница выпуска](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.2-beta)

The mandatory developer fee uses a budget of 1% of each GPU’s active time, including switching. The developer worker uses your pool server and port.  
Бюджет обязательной комиссии разработчика составляет 1% активного времени каждой карты с учётом переключений. Воркер разработчика использует тот же сервер и порт пула. [Fee terms / Условия комиссии](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/main/DEVFEE.md)

## Requirements · Требования

HiveOS x86-64, SSE4.1 CPU, CPython 3.8+, `libcrypto.so.1.1` or `libcrypto.so.3`, compatible NVIDIA driver, `nvidia-smi`, working Hive telemetry, Linux `memfd` with seals, `/proc/self/fd` and OFD locks. See [GPU compatibility and operating limits](COMPATIBILITY.md).

Требуются HiveOS x86-64, CPU с SSE4.1, CPython 3.8+, `libcrypto.so.1.1` или `libcrypto.so.3`, совместимый драйвер NVIDIA, `nvidia-smi`, датчики Hive, поддержка `memfd` с защитой от изменений, `/proc/self/fd` и блокировок OFD. См. [совместимость и ограничения](COMPATIBILITY.md).

## Verification

**novaminer062beta-0.6.2.tar.gz · 4 392 892 bytes / байт · SHA-256**

```text
cee194e6a3f63838f9b4d33e10bce3588180566ac328dfd51dd118477bb5be8d
```

A local 0.6.2 Beta copy may have the same version and filename. Verify the exact archive against the signed list for the revised package. [Check the HiveOS cache](HIVEOS.md#upgrade).

У локальной 0.6.2 Beta могут совпадать номер версии и имя файла. Сверьте сам архив с подписанным списком обновлённого пакета. [Проверьте кэш HiveOS](HIVEOS.md#upgrade).

## Signature · Подпись

Compare the SHA-256 fingerprint of `release-ed25519.pem` with a trusted copy. The same key signs the archive and the checksum list. A signature authenticates the file relative to this key. It gives no guarantee of performance or safety.

Сверьте отпечаток SHA-256 файла `release-ed25519.pem` с доверенной копией. Архив и список сумм подписаны одним ключом. Подпись позволяет проверить подлинность файла относительно этого ключа. Она не гарантирует безопасность программы или её производительность.

Download the matching archive, archive signature, release checksum list, list signature and public key. From their directory, use OpenSSL 3 and `sha256sum`. Compare the first command’s output to the independently trusted fingerprint before proceeding. Both signature checks must succeed. Stop on any mismatch.

Скачайте архив, подпись архива, список сумм выпуска, подпись списка и открытый ключ. Выполняйте команды из этой папки с OpenSSL 3 и `sha256sum`. Сначала сравните вывод первой команды с независимо подтверждённым отпечатком. Продолжайте только при совпадении. Обе проверки подписей должны пройти успешно. При ошибке остановитесь.

```sh
sha256sum release-ed25519.pem
```

```sh
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in novaminer062beta-0.6.2.tar.gz -sigfile novaminer062beta-0.6.2.tar.gz.sig
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
```

## Checksums · Контрольные суммы

The installer SHA-256 is also listed in the [signed release manifest](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.2-beta/SHA256SUMS).

SHA-256 установщика также указан в [подписанном списке файлов релиза](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.2-beta/SHA256SUMS).

To check only the installer after verifying both signatures, compare the complete digest below with the archive entry in the signed list for this release.  
Если из файлов списка нужен только установщик, после проверки обеих подписей сравните вывод команды со строкой архива в подписанном списке этого выпуска.

```sh
sha256sum novaminer062beta-0.6.2.tar.gz
```

Release files · Файлы выпуска — [`novaminer062beta-0.6.2.tar.gz`](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.2-beta/novaminer062beta-0.6.2.tar.gz) · [Archive signature / Подпись архива](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.2-beta/novaminer062beta-0.6.2.tar.gz.sig) · [Manifest signature / Подпись списка](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.2-beta/SHA256SUMS.sig) · [Public key / Открытый ключ](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.2-beta/release-ed25519.pem)

To verify a complete set, keep the files from the release and the Git checkout in separate directories. Each set has its own `SHA256SUMS` and signature. Run the following in the directory containing the complete set.

Для полной проверки держите файлы из релиза и копию репозитория в разных папках. У каждого комплекта свои `SHA256SUMS` и подпись. Выполните команду в каталоге с полным комплектом.

```sh
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig && sha256sum -c SHA256SUMS
```

[Check the installed files in HiveOS / Проверить файлы на риге](HIVEOS.md#installed-files)

## Support

For non-sensitive issues, use [GitHub Issues](https://github.com/PhaaNtazm/NovaMiner-Releases/issues) with the version, GPU model, driver and a redacted error message. Never post credentials, wallet details, rig identifiers, IP addresses, complete logs or vulnerability details.

Для обычной ошибки укажите в [GitHub Issues](https://github.com/PhaaNtazm/NovaMiner-Releases/issues) версию майнера, модель карты, драйвер и обезличенный текст ошибки. Не публикуйте пароли, адреса кошельков, идентификаторы рига, IP-адреса, полные журналы или подробности уязвимостей.
