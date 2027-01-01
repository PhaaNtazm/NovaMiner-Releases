# Сторонние компоненты / Third-party notices

Пакет Linux содержит исполняемые файлы. Установщик HiveOS включает пакет Linux и дополнительные компоненты для HiveOS. Каждый сторонний компонент сохраняет собственную лицензию и уведомления. Сохраняйте их при установке и обновлении. Условия NovaMiner распространяются на собственные материалы разработчика. Упоминание поставщика не означает, что он рекомендует продукт.

The Linux package includes executables. The HiveOS installer contains the Linux package and additional integration files. Each third-party component retains its own license and notices. Preserve them during installation and upgrades. NovaMiner terms apply to the developer's original materials. Naming a vendor does not imply endorsement.

## NovaMiner 0.7.0 Beta · Linux x86-64 и HiveOS

Оригинальные тексты и указания авторства собраны в `THIRD_PARTY_LICENSES.zip`. Пути в таблице относятся к этому архиву. В архиве Linux он лежит в каталоге клиента, в HiveOS — в подкаталоге `miner/`. Файл `SHA256SUMS` внутри ZIP позволяет сверить извлечённые файлы. Подлинность самой поставки проверяется отдельно.

Original terms and credits are in `THIRD_PARTY_LICENSES.zip`. Paths below refer to that archive. Find it in the Linux client directory or under `miner/` in the HiveOS package. The enclosed `SHA256SUMS` checks the extracted files. Authenticate the distribution separately.

**SHA-256 · THIRD_PARTY_LICENSES.zip**  
`81b25b17abf112553cafb65d7e780986ac67e3738f14cd5b4206ac94bc61e14e`

### Компоненты программы / Application components

| Компонент / Component | Происхождение и условия / Origin and terms | Файлы в components/ / Files in components/ |
|---|---|---|
| [CPPminer](https://github.com/1640675651/CPPminer/tree/69fdb9f643ef6030ba13b020d48f97d2094db579) | Адаптированы транспорт пула и интерфейсы доказательств / Modified pool transport and proof interfaces · MIT | `CPPminer-MIT.txt` |
| [Pearl](https://github.com/pearl-research-labs/pearl) · zk-pow, pearl-blake3, layout-macro 0.1.0 | ISC и MIT для изменений CPPminer / ISC and MIT for CPPminer contributions | `Pearl-ISC.txt`, `CPPminer-MIT.txt` |
| [Plonky2](https://github.com/pearl-research-labs/pearl/tree/10a0ee1851dd32328bc35c89d1e285090e5d5be9/plonky2) · plonky2, starky 1.1.0 · field, maybe_rayon, util 1.0.0 | MIT, включая исходные уведомления [Winterfell](https://github.com/meta/winterfell) и [hash-constants](https://github.com/0xPolygonZero/hash-constants) / MIT option including upstream credits | `Plonky2-MIT.txt`, `Plonky2-util-MIT.txt`, `Winterfell-MIT.txt`, `hash-constants-MIT.txt` |
| [BLAKE3 C 1.8.5](https://github.com/BLAKE3-team/BLAKE3/tree/1.8.5) | CC0 1.0 | `BLAKE3-CC0.txt` |
| [Rust 1.100.1](https://github.com/rust-lang/rust/tree/20ddd01716a87c0fcf06ae4752d85a4abc15bcdf) · cp-proof-ffi 0.1.0 | Стандартная библиотека и встроенные компоненты / Standard library and runtime · MIT, Apache-2.0, индивидуальные условия и исключения / individual terms and exceptions | `Rust-COPYRIGHT-library.html`, `Rust-COPYRIGHT.txt` и все файлы / and all files `Rust-*` |
| [NVIDIA CUDA 12.8](https://docs.nvidia.com/cuda/archive/12.8.1/eula/index.html) | Статическая библиотека CUDA Runtime 12.8.90 для NVIDIA GPU, компилятор 12.8.93 / Static CUDA Runtime 12.8.90 for NVIDIA GPUs, compiler 12.8.93 | `NVIDIA-CUDA-12.8.txt` · CUDA Supplement, Attachment A |

Вложенный текст `components/NVIDIA-CUDA-12.8.txt` из пакета CUDA датирован 12 января 2024 года. В архивной документации NVIDIA для CUDA 12.8.1 по ссылке выше указана дата 7 января 2025 года. Обе даты относятся к редакциям документов.

The copy supplied with the CUDA package, `components/NVIDIA-CUDA-12.8.txt`, is dated January 12, 2024. The archived NVIDIA documentation for CUDA 12.8.1 linked above is dated January 7, 2025. These dates identify the respective documents.

### Библиотеки Cargo / Cargo packages

Каталог `registry/` содержит версии и суммы пакетов из реестра в `LOCKED.csv`. Распакуйте `rust-crate-notices.zip` и откройте `INDEX.csv` для поиска текстов и выбранных условий по имени и версии. Сохраните также `NOTICE.txt`, `SOURCE-ATTRIBUTIONS.txt` и `GRABBAG-LICENSE.txt`. Они содержат дополнительные уведомления, включая CC0 для части uint 0.9.5. В перечень входят зависимости сборки и других платформ. Наличие записи само по себе не подтверждает включение кода в конкретный исполняемый файл.

In `registry/`, `LOCKED.csv` lists registry package versions and archive hashes. Extract `rust-crate-notices.zip` and consult `INDEX.csv` for texts and license choices by package and version. Keep `NOTICE.txt`, `SOURCE-ATTRIBUTIONS.txt` and `GRABBAG-LICENSE.txt` with these files. They include additional credits and the CC0 dedication for part of uint 0.9.5. The inventory also covers build tools and other platforms. An entry alone does not establish that its code is linked into a particular executable.

### Среда и инструменты / Environment and tools

| Компонент / Component | Назначение / Role | Файлы в components/ / Files in components/ |
|---|---|---|
| [Cython 3.1.6](https://cython.org/) | Генерация расширений Python / Python extension generation · Pyrex and Apache-2.0 | `Cython-COPYING.txt`, `Cython-LICENSE.txt` |
| [CPython](https://www.python.org/) | Системный интерпретатор, ограниченный API, заголовки 3.8.10 / Host interpreter, limited API, headers 3.8.10 | `CPython-3.8.10.txt` |
| [GNU GCC](https://gcc.gnu.org/onlinedocs/libstdc++/manual/license.html) | Инструменты сборки, среда выполнения C/C++ / Compiler and runtime · GPLv3, GCC Runtime Library Exception 3.1 where applicable | `GPL-3`, `GCC-exception-3.1.txt` |
| GNU C Library | Системная библиотека / Host library · LGPL-2.1 or later and applicable exceptions | `LGPL-2.1`, `glibc-local.txt` |
| OpenSSL | gate и rank-gpu открывают системную libcrypto.so.3 или libcrypto.so.1.1 / gate and rank-gpu load the host's libcrypto.so.3 or libcrypto.so.1.1 | `OpenSSL-system.txt` · среда сборки / build host 1.1.1f |

Системные библиотеки, интерпретатор Python и драйвер NVIDIA с NVML предоставляет хост. Их версии зависят от системы. Сводные сведения об исходных компонентах и применимых исключениях перечислены в `components/NOTICE-components.md`.

The host provides system shared libraries, the Python interpreter and NVIDIA driver including NVML. Their versions vary by system. See `components/NOTICE-components.md` for additional credits and applicable exceptions. NVIDIA and CUDA are trademarks of NVIDIA Corporation.

## CPPminer

MIT License

Copyright (c) 2026 foolzhz

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
