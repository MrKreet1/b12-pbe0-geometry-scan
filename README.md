<div align="center">

# Кластер B12 в ORCA 6.1: перебор стартовых геометрий на PBE0-D3BJ/def2-SVP

![ORCA 6.1](https://img.shields.io/badge/ORCA-6.1-1f6feb?style=flat-square) ![PBE0-D3BJ/def2-SVP](https://img.shields.io/badge/PBE0--D3BJ%2Fdef2--SVP-8250df?style=flat-square) ![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![статус: предварительный результат](https://img.shields.io/badge/%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81-%D0%BF%D1%80%D0%B5%D0%B4%D0%B2%D0%B0%D1%80%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9_%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82-bf8700?style=flat-square)

[Документация](#документация) · [Результаты](#результаты) · [Что в репозитории](#что-в-репозитории) · [Как повторить](#как-повторить) · [Ограничения](#ограничения)

</div>

Скрипты и результаты поиска устойчивых структур нейтрального кластера B12. Стартовые геометрии 13 типов (объёмные, планарные и квазипланарная) оптимизируются в ORCA 6.1 на уровне `PBE0-D3BJ/def2-SVP` с расчётом частот. Для каждой геометрии перебираются начальные расстояния `d = 2.0, 2.5, 3.0, 3.5, 4.0, 4.5, 5.0 A` и мультиплетности `M = 1, 3, 5`.

Лучший подтверждённый минимум: синглет `bilayer_3d/d_3.5/mult_1` с полной энергией `-297.373546508462 Eh`. У него 30 колебательных мод в диапазоне 193.27-1358.99 cm^-1, мнимых частот нет.

Результат предварительный. Планарные и квазипланарные структуры ещё не посчитаны, уточнение на `PBE0-D3BJ/def2-TZVP` не запускалось, поэтому называть эту структуру глобальным минимумом B12 рано.

## Документация

| Документ | О чём |
|---|---|
| [Методика расчёта](docs/methodology.md) | Уровень теории, стартовые геометрии, входные файлы ORCA, отбор минимума |
| [Данные в репозитории](docs/data-format.md) | Структура папок, файлы одного расчёта и колонки summary.csv |
| [Как повторить расчёт](docs/reproduce.md) | Порядок запуска скриптов, переменные run_all.sh, время счёта, сверка результата |
| [Computational Methods](METHODS.md) | Краткая методика на английском |
| [Preliminary B12 Results](RESULTS.md) | Лучший найденный минимум, кратко (на английском) |
| [Квантово-химический поиск устойчивых структур нейтрального кластера B12 методом ORCA](calculations/B12/report_B12_preliminary.md) | Предварительный отчёт с координатами и частотами лучшей структуры |

## Результаты

В `calculations/B12/summary.csv` 273 записи: 210 для объёмных структур, 42 для планарных и 21 для квазипланарной. Энергия получена для 30 записей, все они относятся к `bilayer_3d` и `compact_3d`.

Истинным минимумом считается расчёт, который завершился с `ORCA TERMINATED NORMALLY`, сошёлся по SCF, не имеет мнимых частот и даёт 30 колебательных мод (`3N - 6` для 12 атомов). Таких расчётов 13, все из семейства `bilayer_3d`. Шесть нижних по энергии:

| Структура | Семейство | d, A | M | Энергия, Eh | Отн. энергия, eV | Мин. частота, cm^-1 |
|---|---:|---:|---:|---:|---:|---:|
| `bilayer_3d` | 3D | 3.5 | 1 | -297.373546508462 | 0.00000000 | 193.2700 |
| `bilayer_3d` | 3D | 2.5 | 1 | -297.318957367448 | 1.48544620 | 255.0200 |
| `bilayer_3d` | 3D | 2.0 | 1 | -297.318956959703 | 1.48545730 | 254.8000 |
| `bilayer_3d` | 3D | 2.0 | 3 | -297.264893675698 | 2.95659420 | 79.6500 |
| `bilayer_3d` | 3D | 2.5 | 3 | -297.264683288679 | 2.96231912 | 81.6300 |
| `bilayer_3d` | 3D | 3.0 | 3 | -297.264588000992 | 2.96491203 | 83.7000 |

У расчёта `compact_3d/d_3.0/mult_1` энергия чуть ниже (`-297.373548100735 Eh`), но 30 колебательных мод для него не получено, поэтому в отбор он не попал. Его нужно пересчитать с частотами.

Подробности:

- [RESULTS.md](RESULTS.md): краткий итог (на английском).
- [METHODS.md](METHODS.md): методика (на английском).
- [calculations/B12/report_B12_preliminary.md](calculations/B12/report_B12_preliminary.md): отчёт с координатами лучшей структуры и списком 30 частот.
- [calculations/B12/best_structure_B12.txt](calculations/B12/best_structure_B12.txt): лучшая структура, её координаты и частоты.
- [calculations/B12/summary.csv](calculations/B12/summary.csv): все 273 записи.

## Что в репозитории

| Путь | Что внутри |
|---|---|
| `generate_inputs.py` | Создаёт дерево `calculations/B12/<структура>/d_<расстояние>/mult_<M>/` с файлами `start.xyz`, `input.inp`, `metadata.json` |
| `run_all.sh` | Запускает расчёты ORCA по одному, уже завершённые пропускает |
| `run_all_timeout.sh` | Вариант запуска с путём `/opt/orca/orca` и лимитом 4 часа, прописанными в самом скрипте |
| `run_planar_controls.sh` | Запускает только `planar_double_ring` и `quasi_planar_buckled_double_ring` |
| `run_final_refinement.sh` | Запускает уточнение из `calculations/B12/final_refinement/` |
| `analyze_results.py` | Разбирает выходные файлы ORCA, пишет `summary.csv`, `best_structure_B12.txt`, `disk_usage_report.txt` и вход для уточнения |
| `calculations/B12/` | Входные и выходные файлы расчётов, сводная таблица, отчёты |
| `starter_xyz_examples/` | Стартовые геометрии всех 13 типов при `d = 2.0 A` |
| `final_refinement_template.inp` | Шаблон входа `PBE0-D3BJ/def2-TZVP Opt Freq` |
| `README_B12_ORCA_workflow.md` | Краткое описание на английском, его создаёт `generate_inputs.py` |

Стартовые геометрии: `icosahedron`, `compact_3d`, `bilayer_3d`, `cuboctahedral_fragment`, `distorted_cage`, `distorted_icosahedron_01`, `distorted_icosahedron_02`, `random_3d_01`, `random_3d_02`, `random_3d_03`, `planar_double_ring`, `planar_triangular_patch`, `quasi_planar_buckled_double_ring`.

## Как повторить

Нужны Linux, ORCA 6.1, Python 3 и bash. Входные файлы рассчитаны на 8 ядер и 24 GB памяти: `%pal nprocs 8`, `%maxcore 2500`.

```bash
python3 generate_inputs.py
chmod +x run_all.sh run_planar_controls.sh run_final_refinement.sh
TIME_LIMIT=4h ./run_all.sh
python3 analyze_results.py
./run_final_refinement.sh
```

`run_all.sh` ищет `orca` в `PATH`. Другой путь задаётся переменной `ORCA_BIN`:

```bash
ORCA_BIN=/opt/orca/orca TIME_LIMIT=6h ./run_all.sh
```

`TIME_LIMIT` ограничивает время одного расчёта, по умолчанию `4h`. Ход работы пишется в `run_all.log`. Расчёты идут строго по одному, потому что каждый уже занимает все 8 ядер.

Чтобы на первом этапе считать только оптимизацию без частот:

```bash
B12_PRELIMINARY_RUN_TYPE=Opt python3 generate_inputs.py
```

Допустимые значения переменной: `Opt` и `Opt Freq` (по умолчанию).

Отдельно запустить две контрольные структуры, `planar_double_ring` и `quasi_planar_buckled_double_ring`:

```bash
./run_planar_controls.sh
python3 analyze_results.py
```

`analyze_results.py` сам создаёт `calculations/B12/final_refinement/input.inp` для лучшего найденного минимума. `run_final_refinement.sh` не запустит расчёт, если во входном файле есть ключ `Grid5` или нет `Freq`.

## Ограничения

- Сравнивать структуры можно только на одном уровне теории и только среди истинных минимумов.
- Для планарных и квазипланарных структур входные файлы созданы, результатов нет. У малых кластеров бора плоские и почти плоские формы часто оказываются ниже по энергии, поэтому без этих расчётов вывод по объёмной структуре неокончательный.
- Уточнение лучшего кандидата на `PBE0-D3BJ/def2-TZVP Opt Freq` подготовлено, но не посчитано.
- Файлы `input.inp` в репозитории созданы генератором уже после счёта и отличаются от строки ключевых слов, с которой шли расчёты: у 23 расчётов из 36 выполнена только оптимизация без частот. Подробности в [методике](docs/methodology.md#с-какими-ключами-шли-расчёты).
