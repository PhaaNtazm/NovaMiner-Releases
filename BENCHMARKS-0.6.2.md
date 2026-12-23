# NovaMiner 0.6.2 Beta · Pearl (PearlHash) · HiveOS

**Earlier 0.6.2 Beta revision · Предыдущая ревизия 0.6.2 Beta**

With the `hive` profile, speed marks the highest TH/s and efficiency the highest GH/J among the available settings for each model in this series. The RTX 3060 has one profile.  
Для каждой модели с профилем `hive` в этой серии «Скорость» обозначает максимальный хешрейт, «Эффективность» — максимум GH/Дж. У RTX 3060 один профиль.

| GPU | Priority / Приоритет | Core / Ядро MHz | Memory / Память MHz | Core offset / Смещение ядра MHz | Memory offset / Смещение памяти MHz | PL W | TH/s | Board W / Вт платы | GH/J · GH/Дж |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RTX 3060 12 GB | Both / Оба | 1800 | 810 | +300 | 0 | 100 | 51.71 | 89.69 | 576.53 |
| RTX 3070 8 GB | Speed / Скорость | 1860 | 810 | +200 | 0 | 150 | 87.21 | 146.72 | 594.40 |
| RTX 3070 8 GB | Efficiency / Эффективность | 1695 | 810 | +200 | 0 | 140 | 79.75 | 120.00 | 664.57 |
| RTX 3070 Laptop 8 GB | Speed / Скорость | 1740 | 810 | +225 | 0 | Auto | 71.51 | 74.67 | 957.69 |
| RTX 3070 Laptop 8 GB | Efficiency / Эффективность | 1680 | 810 | +270 | 0 | Auto | 69.11 | 68.43 | 1009.91 |

**Auto** — no power limit override in HiveOS / лимит мощности в HiveOS не задан.

The mandatory developer fee uses a budget of 1% of each GPU’s active time, including switching. The developer worker uses your pool server and port.  
Бюджет обязательной комиссии разработчика составляет 1% активного времени каждой карты с учётом переключений. Воркер разработчика использует тот же сервер и порт пула. [Fee terms / Условия комиссии](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/main/DEVFEE.md)

[HiveOS](HIVEOS.md) · [Compatibility / Совместимость](COMPATIBILITY.md) · [All versions / Все версии](BENCHMARKS.md) · [0.6.1 Beta](BENCHMARKS-0.6.1.md) · [0.6.0](https://github.com/PhaaNtazm/NovaMiner-Releases/blob/v0.6.1-beta/BENCHMARKS.md)
