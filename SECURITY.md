# Verify NovaMiner 0.6.1 Beta · Проверка NovaMiner 0.6.1 Beta

[English](README.md) · [На русском](README.ru.md) · [Release files / Файлы релиза](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.1-beta)

## Requirements · Требования

HiveOS x86-64, SSE4.1 CPU, CPython 3.8+, `libcrypto.so.1.1` or `libcrypto.so.3`, compatible NVIDIA driver, `nvidia-smi`, working Hive telemetry, Linux `memfd` with seals, `/proc/self/fd` and OFD locks. See [GPU compatibility and operating limits](COMPATIBILITY.md).

Требуются HiveOS x86-64, CPU с SSE4.1, CPython 3.8+, `libcrypto.so.1.1` или `libcrypto.so.3`, совместимый драйвер NVIDIA, `nvidia-smi`, датчики Hive, поддержка `memfd` с защитой от изменений, `/proc/self/fd` и блокировок OFD. См. [совместимость и ограничения](COMPATIBILITY.md).

## Signature · Подпись

Compare the SHA-256 fingerprint of `release-ed25519.pem` with a trusted copy. The same key signs the archive and the checksum list. A signature authenticates the file relative to this key. It gives no guarantee of performance or safety.

Сверьте отпечаток SHA-256 файла `release-ed25519.pem` с доверенной копией. Архив и список сумм подписаны одним ключом. Подпись позволяет проверить подлинность файла относительно этого ключа. Она не гарантирует безопасность программы или её производительность.

```text
8cc39bee587c956ddbabf42e28cb387a7b2162d6fa2f0de16c65c9aefbe01d65
```

Download the installer, its matching `.sig` and the public key from the release. Run the command on a computer with OpenSSL 3. Stop if verification fails.

Скачайте архив, соответствующую подпись `.sig` и открытый ключ из релиза. Выполните команду на компьютере с OpenSSL 3. При ошибке остановите установку.

```sh
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in novaminer061beta-0.6.1.tar.gz -sigfile novaminer061beta-0.6.1.tar.gz.sig
```

## Checksums · Контрольные суммы

The installer SHA-256 is also listed in the [signed release manifest](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.1-beta/SHA256SUMS).

SHA-256 установщика также указан в [подписанном списке файлов релиза](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/v0.6.1-beta/SHA256SUMS).

```text
966c02a5b9788ed9517e0c16ca8546abebd14cd250ac4eba826c3fc435f18b96
```

To verify a complete set, keep the files from the release and the Git checkout in separate directories. Each set has its own `SHA256SUMS` and signature. Run the following in the directory containing the complete set.

Для полной проверки держите файлы из релиза и копию репозитория в разных папках. У каждого комплекта свои `SHA256SUMS` и подпись. Выполните команду в каталоге с полным комплектом.

```sh
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig && sha256sum -c SHA256SUMS
```

[Check the installed files in HiveOS / Проверить файлы на риге](HIVEOS.md#installed-files)

## Support

For non-sensitive issues, use [GitHub Issues](https://github.com/PhaaNtazm/NovaMiner-Releases/issues) with the version, GPU model, driver and a redacted error message. Never post credentials, wallet details, rig identifiers, IP addresses, complete logs or vulnerability details.

Для обычной ошибки укажите в [GitHub Issues](https://github.com/PhaaNtazm/NovaMiner-Releases/issues) версию майнера, модель карты, драйвер и обезличенный текст ошибки. Не публикуйте пароли, адреса кошельков, идентификаторы рига, IP-адреса, полные журналы или подробности уязвимостей.
