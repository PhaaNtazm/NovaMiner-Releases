# Verify NovaMiner 0.5.7 · Проверка NovaMiner 0.5.7

[Home](README.md) · [На русском](README.ru.md) · [Release files / Файлы релиза](https://github.com/PhaaNtazm/NovaMiner-Releases/releases/tag/v0.5.7)

## System requirements · Требования

HiveOS x86-64, CPU with SSE4.1, NVIDIA SM 8.6, Python 3.8+, `nvidia-smi`, working Hive temperature and power telemetry. The device checker needs system `libcrypto.so.1.1` or `libcrypto.so.3`. Linux must support `memfd` with seals, `/proc/self/fd` and OFD locks. Keep the matching client and adapter together.

Для проверки оборудования нужны системная библиотека `libcrypto.so.1.1` или `libcrypto.so.3` и рабочие датчики температуры и мощности Hive. Используйте клиент и адаптер одной сборки.

## Public key · Открытый ключ

The SHA-256 fingerprint of `release-ed25519.pem` is below. Compare it with a copy obtained independently. A signature verifies file integrity relative to that key. It cannot certify performance or software safety.

Сверьте отпечаток ключа по независимому каналу. Подпись подтверждает целостность файлов относительно этого ключа. Она не гарантирует безопасность программы или её производительность.

```text
8cc39bee587c956ddbabf42e28cb387a7b2162d6fa2f0de16c65c9aefbe01d65
```

With OpenSSL 3, verify the file you chose and its matching .sig from the release. Use the first command for the Hive installer or the second for the ZIP. Stop on failure.

Скачайте файл, соответствующую подпись .sig и открытый ключ. В OpenSSL 3 выполните первую команду для архива Hive или вторую для ZIP. При ошибке остановитесь.

```sh
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in novaminer057-0.5.7.tar.gz -sigfile novaminer057-0.5.7.tar.gz.sig
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in NovaMiner-0.5.7-HiveOS.zip -sigfile NovaMiner-0.5.7-HiveOS.zip.sig
```

To verify a complete set, use its own `SHA256SUMS` and signature. Keep the Git checkout, release assets and extracted ZIP in separate directories. Do not mix their manifests.

Для проверки полного набора используйте его собственные суммы и подпись. У файлов репозитория, файлов релиза и распакованного ZIP разные манифесты. Храните их в отдельных папках.

```sh
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig && sha256sum -c SHA256SUMS
```

Optional from the verified ZIP on Linux · Дополнительно из проверенного ZIP в Linux

```sh
python3 -IB preflight.py
python3 -IB gpu_check.py
```

If you tested a private build named 0.5.7, check the hash of the cached archive. HiveOS may reuse an earlier file with the same name. The public installer contains updated terms and notices. Keep your rollback copy. Never replace a running installation in place.

Если раньше использовалась закрытая 0.5.7, сверьте хеш архива в кеше HiveOS. При одинаковом имени может использоваться старая копия. Публичный архив содержит обновлённые условия и уведомления. Сохраните копию для отката и не заменяйте файлы работающей версии.

## Support · Поддержка

For non-sensitive issues, use [GitHub Issues](https://github.com/PhaaNtazm/NovaMiner-Releases/issues) with the version, GPU model, driver and a redacted error message. Never post credentials, wallet details, rig identifiers, IP addresses, complete logs or vulnerability details.

Для обычной ошибки укажите в GitHub Issues версию майнера, модель карты, драйвер и обезличенный текст ошибки. Не публикуйте пароли, адреса кошельков, идентификаторы рига, IP-адреса, полные журналы или подробности уязвимостей.
