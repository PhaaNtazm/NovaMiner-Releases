# Release verification / Проверка подлинности

The current manifest covers documentation and a public key. It is independent of every software kit. An Ed25519 signature confirms integrity and origin relative to a trusted key. It does not establish safety, legal rights or performance.

Текущий манифест охватывает документацию и открытый ключ. Для каждого комплекта программы предусмотрена отдельная проверка. Подпись Ed25519 подтверждает целостность и происхождение при доверенном ключе. Она не доказывает безопасность кода, юридические права или производительность.

## Key / Ключ

SHA-256 of the public PEM file / SHA-256 файла открытого ключа

```text
8cc39bee587c956ddbabf42e28cb387a7b2162d6fa2f0de16c65c9aefbe01d65
```

Confirm this fingerprint with the developer through an independent channel. From an unmodified checkout with original line endings, use OpenSSL 3 and sha256sum. Stop on any error.

Сверьте отпечаток с разработчиком по независимому каналу. Из неизменённой копии с исходными переводами строк выполните проверку с OpenSSL 3 и sha256sum. При любой ошибке остановитесь.

```sh
sha256sum release-ed25519.pem
openssl pkeyutl -verify -pubin -inkey release-ed25519.pem -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig && sha256sum -c SHA256SUMS
```

## Reporting / Сообщения о проблемах

Use the private contact from your beta invitation to report security incidents. Include the build version, operating system and a minimal description. Remove payout addresses, credentials, worker names, IP addresses, identifiers and private logs. Do not post private details in public issues.

По вопросам безопасности пишите на приватный контакт из приглашения в бету. Укажите версию, операционную систему и краткое описание. Удалите платёжные данные, имена воркеров, IP-адреса, идентификаторы, реквизиты доступа и закрытые журналы. Не публикуйте приватные данные в открытых обсуждениях.
