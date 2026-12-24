# NovaMiner 0.6.3 · Third-party notices / Сторонние компоненты

The HiveOS archive carries the original license texts, copyright lines and attribution files in `notices/` under its top-level miner directory. Keep that directory intact. This index supplements the original notices. Each third-party license governs its own material. NovaMiner's [beta license](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.6.3-beta/BETA.md) applies to the licensor's original work and preserves all mandatory and third-party rights.

Оригиналы лицензий, сведения об авторстве и уведомления находятся в каталоге `notices/` внутри основной папки майнера в архиве HiveOS. Сохраняйте каталог целиком. Этот указатель дополняет оригиналы. Каждый сторонний компонент сохраняет свою лицензию. [Лицензия беты](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.6.3-beta/BETA.md) касается собственных материалов лицензиара и сохраняет обязательные права и права по сторонним лицензиям.

## Component index / Указатель компонентов

Paths below are relative to `notices/`. Пути приведены относительно `notices/`.

| Origin / Источник | License / Условия | Included files / Файлы |
|---|---|---|
| [CPPminer](https://github.com/1640675651/CPPminer), modified pool transport and proof interfaces / адаптированный транспорт пула и интерфейсы доказательств | [MIT](https://github.com/1640675651/CPPminer/blob/69fdb9f643ef6030ba13b020d48f97d2094db579/LICENSE) | `components/CPPminer-MIT.txt` |
| [Pearl](https://github.com/pearl-research-labs/pearl), zk-pow, layout-macro, pearl-blake3 | ISC, plus MIT for CPPminer contributions / также MIT для изменений CPPminer | `components/Pearl-ISC.txt`, `components/CPPminer-MIT.txt` |
| [Plonky2](https://github.com/pearl-research-labs/pearl/tree/10a0ee1851dd32328bc35c89d1e285090e5d5be9/plonky2), field, maybe_rayon, starky, util | MIT option / выбран MIT | `components/Plonky2-MIT.txt`, `components/Plonky2-util-MIT.txt` |
| [Winterfell](https://github.com/meta/winterfell), [hash-constants](https://github.com/0xPolygonZero/hash-constants) | MIT | `components/Winterfell-MIT.txt`, `components/hash-constants-MIT.txt` |
| [BLAKE3 C](https://github.com/BLAKE3-team/BLAKE3/tree/1.8.5) | CC0 1.0 option / выбран CC0 1.0 | `components/BLAKE3-CC0.txt` |
| [Rust](https://github.com/rust-lang/rust/tree/20ddd01716a87c0fcf06ae4752d85a4abc15bcdf) and embedded runtime / стандартная библиотека и встроенные компоненты | MIT, Apache-2.0, applicable exceptions and individual notices / применимые исключения и отдельные условия | All `components/Rust-*` files, including `Rust-COPYRIGHT-library.html` / все файлы `components/Rust-*` |
| Cargo registry packages / библиотеки из реестра Cargo | Individual licenses, including Unicode terms and the supplementary CC0 notice for part of uint / отдельные лицензии, включая Unicode и дополнительное уведомление CC0 для части uint | `registry/NOTICE.txt`, `registry/rust-crate-notices.zip` |
| [GNU C++ runtime](https://gcc.gnu.org/onlinedocs/libstdc++/manual/license.html) | GPLv3 with GCC Runtime Library Exception 3.1 where applicable / GPLv3 с применимым исключением GCC 3.1 | `components/GPL-3`, `components/GCC-exception-3.1.txt` |
| GNU C Library, supplied by the system / системная библиотека glibc | [LGPL-2.1](https://opensource.org/license/lgpl-2-1) or later, applicable exceptions / версия 2.1 или новее с применимыми исключениями | `components/LGPL-2.1`, `components/glibc-local.txt` |
| NVIDIA CUDA Runtime for Linux, statically linked / статическая компоновка | [CUDA Toolkit 12.8.1 license and supplement](https://docs.nvidia.com/cuda/archive/12.8.1/eula/index.html) | `components/NOTICE-components.md`, CUDA Runtime, Attachment A |

## Reading the notices / Как проверить уведомления

Open `components/NOTICE-components.md` and `registry/NOTICE.txt`. Extract `registry/rust-crate-notices.zip` locally. Its `INDEX.csv` lists package versions, license choices and paths to the full texts. It includes build-time and platform-specific packages. Inclusion in that list alone does not establish that the package is linked. The included checksums help detect changes after unpacking. Verify the signed release independently before use.

Откройте `components/NOTICE-components.md` и `registry/NOTICE.txt`. Распакуйте `registry/rust-crate-notices.zip` локально. Файл `INDEX.csv` содержит версии, варианты лицензий и пути к полным текстам. Перечень включает средства сборки и компоненты других платформ. Наличие записи само по себе не подтверждает компоновку компонента. Контрольные суммы помогают обнаружить изменения после распаковки. Перед использованием отдельно проверьте подпись выпуска.

The application uses system shared libraries. You retain the rights to modify LGPL-covered libraries for your own use and to reverse engineer the linked work for debugging those changes to the extent required by the LGPL. Use NVIDIA components solely through this application on systems with NVIDIA GPUs. Trademarks belong to their respective owners. No affiliation, endorsement or certification is implied.

Программа использует системные разделяемые библиотеки. В предусмотренных LGPL пределах сохраняются права изменять библиотеки под LGPL для собственного использования и выполнять обратный анализ связанной программы для отладки этих изменений. Компоненты NVIDIA предназначены для использования только через это приложение на системах с GPU NVIDIA. Товарные знаки принадлежат правообладателям. Упоминание продукта не означает партнёрства, одобрения или сертификации.


## Runtime requirements · Системные зависимости

The device checker loads the system's libcrypto.so.1.1 or libcrypto.so.3. See [OpenSSL terms](https://openssl-library.org/source/license/). The library is not bundled. To the extent required by LGPL, users may modify the linked work for their own use and reverse engineer it to debug changes. Compatible replacement libraries can be used.

Проверка карты использует системную libcrypto.so.1.1 или libcrypto.so.3. Библиотека не входит в архив. В пределах требований LGPL допускаются изменение скомпонованного произведения для собственных нужд и обратный анализ для отладки этих изменений. Можно использовать совместимые системные библиотеки.

Additional notices · Дополнительные уведомления
* registry/SOURCE-ATTRIBUTIONS.txt
* registry/GRABBAG-LICENSE.txt

## HiveOS 0.6.3

The HiveOS package includes two native modules for CPython 3.8+ built with Cython 3.1.6. See [Cython](https://github.com/cython/cython/tree/3.1.6) and the Cython files under notices/components. The pool client reports NovaMiner/0.6.3. The HiveOS package version is 0.6.3.

В пакете для HiveOS два модуля для CPython 3.8+ собраны с помощью Cython 3.1.6. Сведения о Cython есть в каталоге notices/components. Клиент сообщает пулу идентификатор NovaMiner/0.6.3. Версия пакета HiveOS — 0.6.3.
