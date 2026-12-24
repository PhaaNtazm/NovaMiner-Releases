# NovaMiner 0.6.3 Beta · Verification / Проверка

[0.6.2 Beta · previous verification guide / проверка прежнего выпуска](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/SECURITY.md) · [0.6.2 fee / комиссия](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/ef7df4f12b7c0b1acfc20c9875765ea6162d481c/DEVFEE.md)

[README EN](README.md) · [README RU](README.ru.md) · [v0.6.3-beta](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.3-beta) · [Developer fee 0% / Комиссия разработчика 0%](DEVFEE.md)

## Requirements · Требования

HiveOS x86-64, SSE4.1 CPU, CPython 3.8+, `libcrypto.so.1.1` or `libcrypto.so.3`, compatible NVIDIA driver, `nvidia-smi`, working Hive telemetry, readable Linux `/proc` and `flock` support. See [GPU compatibility and operating limits](COMPATIBILITY.md).

Требуются HiveOS x86-64, CPU с SSE4.1, CPython 3.8+, `libcrypto.so.1.1` или `libcrypto.so.3`, совместимый драйвер NVIDIA, `nvidia-smi`, датчики Hive, доступ к Linux `/proc` и поддержка блокировок `flock`. См. [совместимость и ограничения](COMPATIBILITY.md).

[Supported cards and protection limits / Карты и пороги защиты](COMPATIBILITY.md)

## Verification

**novaminer063beta-0.6.3.tar.gz · 4362235 bytes / байт · SHA-256**

```text
984d74243bf304210953c6200be4b57696518fa84b94f62fc00c30deafb2da65
```

Use the files for **v0.6.3-beta** together. Do not mix the installer with signatures from an earlier release.

Используйте файлы одного выпуска **v0.6.3-beta**. Подписи предыдущих версий для проверки нового установщика не подходят.

## Signature · Подпись

Ed25519 · SHA-256 (`release-ed25519.pem`) · `8cc39bee587c956ddbabf42e28cb387a7b2162d6fa2f0de16c65c9aefbe01d65`

Compare the SHA-256 fingerprint of `release-ed25519.pem` with a trusted copy. The same key signs the archive and the checksum list. A signature authenticates the file relative to this key. It gives no guarantee of performance or safety.

Сверьте отпечаток SHA-256 файла `release-ed25519.pem` с доверенной копией. Архив и список сумм подписаны одним ключом. Подпись позволяет проверить подлинность файла относительно этого ключа. Она не гарантирует безопасность программы или её производительность.

Download the matching archive, archive signature, release checksum list, list signature and public key. From their directory, use OpenSSL 3 and `sha256sum`. Compare the first command’s output to the independently trusted fingerprint before proceeding. Both signature checks must succeed. Stop on any mismatch.

Скачайте архив, подпись архива, список сумм выпуска, подпись списка и открытый ключ. Выполняйте команды из этой папки с OpenSSL 3 и `sha256sum`. Сначала сравните вывод первой команды с независимо подтверждённым отпечатком. Продолжайте только при совпадении. Обе проверки подписей должны пройти успешно. При ошибке остановитесь.

```sh
sha256sum release-ed25519.pem
```

```sh
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in novaminer063beta-0.6.3.tar.gz -sigfile novaminer063beta-0.6.3.tar.gz.sig
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
```

## Checksums · Контрольные суммы

The installer SHA-256 is also listed in the [signed release manifest](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.3-beta/SHA256SUMS).

SHA-256 установщика также указан в [подписанном списке файлов релиза](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.3-beta/SHA256SUMS).

To check only the installer after verifying both signatures, compare the complete digest below with the archive entry in the signed list for this release.  
Если из файлов списка нужен только установщик, после проверки обеих подписей сравните вывод команды со строкой архива в подписанном списке этого выпуска.

```sh
sha256sum novaminer063beta-0.6.3.tar.gz
```

Release files · Файлы выпуска — [`novaminer063beta-0.6.3.tar.gz`](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.3-beta/novaminer063beta-0.6.3.tar.gz) · [Archive signature / Подпись архива](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.3-beta/novaminer063beta-0.6.3.tar.gz.sig) · [Manifest signature / Подпись списка](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.3-beta/SHA256SUMS.sig) · [Public key / Открытый ключ](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.3-beta/release-ed25519.pem)

To verify a complete set, keep the files from the release and the Git checkout in separate directories. Each set has its own `SHA256SUMS` and signature. Run the following in the directory containing the complete set.

Для полной проверки держите файлы из релиза и копию репозитория в разных папках. У каждого комплекта свои `SHA256SUMS` и подпись. Выполните команду в каталоге с полным комплектом.

```sh
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig && sha256sum -c SHA256SUMS
```

[Check the installed files in HiveOS / Проверить файлы на риге](HIVEOS.md#installed-files)

## Support

For non-sensitive issues, use [GitHub Issues](https://github.com/PhaaNtazm/NovaMiner-Releases/issues) with the version, GPU model, driver and a redacted error message. Never post credentials, wallet details, rig identifiers, IP addresses, complete logs or vulnerability details.

Для обычной ошибки укажите в [GitHub Issues](https://github.com/PhaaNtazm/NovaMiner-Releases/issues) версию майнера, модель карты, драйвер и обезличенный текст ошибки. Не публикуйте пароли, адреса кошельков, идентификаторы рига, IP-адреса, полные журналы или подробности уязвимостей.
