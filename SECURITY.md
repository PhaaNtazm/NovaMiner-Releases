# NovaMiner 0.7.1 Beta · Verification / Проверка

## Verification

**[0.7.1 Beta · Linux and HiveOS](PACKAGE.md#assets)** · [English](PACKAGE.md#english) · [Русский](PACKAGE.md#русский)

## Signature · Подпись

From [v0.7.1-beta → Assets](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.7.1-beta), save `release-ed25519.pem`, `SHA256SUMS`, `SHA256SUMS.sig`, your archive and its matching `.sig` in a new directory. Use the **release** list, not the repository list or the list inside the archive. For HiveOS you can use the identical [installer](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.1.tar.gz) and [signature](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.1.tar.gz.sig) under the `hiveos` tag.

В [v0.7.1-beta → Assets](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.7.1-beta) скачайте в новую папку `release-ed25519.pem`, `SHA256SUMS`, `SHA256SUMS.sig`, свой архив и его файл `.sig`. Нужен **список из выпуска**. У сайта и распакованных файлов свои списки. Для HiveOS под тегом `hiveos` доступны те же архив и подпись.

**HiveOS · Installation URL**

~~~text
https://github.com/PhaaNtazm/NovaMiner-Releases/releases/download/hiveos/novaminer-0.7.1.tar.gz
~~~

Compare the SHA-256 of the public PEM file with an independently trusted copy of the key used for 0.6.3. Stop if the key is untrusted, a file is missing or any check fails. Before extraction, run the block below in the download directory with Bash, OpenSSL 3 and GNU coreutils. For Linux, replace the filename on the first line with `NovaMiner-0.7.1-beta-linux-x86_64.tar.gz`.

Сверьте SHA-256 файла открытого ключа PEM с независимой доверенной копией ключа от 0.6.3. Без доверенного ключа, при нехватке файлов или любой ошибке остановитесь. До распаковки выполните блок в папке загрузки. Нужны Bash, OpenSSL 3 и GNU coreutils. Для Linux в первой строке замените имя архива на `NovaMiner-0.7.1-beta-linux-x86_64.tar.gz`.

## Checksums · Контрольные суммы

~~~bash
file=novaminer-0.7.1.tar.gz
(
  set -euo pipefail
  echo "8cc39bee587c956ddbabf42e28cb387a7b2162d6fa2f0de16c65c9aefbe01d65  release-ed25519.pem" | sha256sum --check -
  openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
  awk -v f="$file" '$2 == f && NF == 2 {print $0}' SHA256SUMS | sha256sum --check -
  openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in "$file" -sigfile "$file.sig"
  echo "Verified / Проверено: $file"
)
~~~

Proceed only after **Verified / Проверено** for your archive. The checks cover the key file, the signature on the release list, the archive checksum and its own signature, in that order. For another version, use its own signed list and filename.

Продолжайте только после **Verified / Проверено** с именем вашего архива. По порядку проверяются файл ключа, подпись списка выпуска, сумма архива и его отдельная подпись. Для другой версии нужны её подписанный список и имя файла.

**HiveOS.** An old installer may reuse an earlier directory even after the URL changes. Verify the [installed copy](HIVEOS.md#cache) against the archive and check [the running version](HIVEOS.md#startup). A matching URL alone cannot confirm the update.

**HiveOS.** Старый установщик может оставить прежний каталог после смены URL. Сверьте [установленные файлы](HIVEOS.md#cache) с архивом и проверьте [запущенную версию](HIVEOS.md#проверка-запуска). Одного совпадения ссылки недостаточно.

[0.7.0 Beta · verification / проверка](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.7.0-beta/SECURITY.md#verification) · [0.6.3 Beta · separate guide / прежняя инструкция](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/9423139dd9c85a41b260c16a17c7467e18d48861/SECURITY.md#verification) · [Previous installer / прежний установщик](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.6.3-beta)
