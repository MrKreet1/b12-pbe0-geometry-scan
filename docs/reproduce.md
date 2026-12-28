# Как повторить расчёт

Порядок запуска скриптов от генерации входных файлов до сводной таблицы: что нужно установить, что появляется после каждого шага, сколько это занимает и как сверить результат. Методика описана в [methodology.md](methodology.md), формат файлов в [data-format.md](data-format.md).

## Что нужно

| Что | Зачем |
|---|---|
| Linux, `bash`, утилита `timeout` | скрипты запуска `run_*.sh` |
| ORCA 6.1 с настроенным параллельным запуском | сами расчёты; выходные файлы в репозитории получены на версии 6.1.1 |
| Python 3 | `generate_inputs.py` и `analyze_results.py`, только стандартная библиотека |
| 8 ядер и 24 ГБ памяти | входные файлы просят 8 процессов по 2500 МБ |

ORCA в репозиторий не входит. Все команды запускаются из корня репозитория: пути в скриптах заданы относительно него.

## Порядок запуска

```bash
python3 generate_inputs.py
chmod +x run_all.sh run_planar_controls.sh run_final_refinement.sh
./run_all.sh
python3 analyze_results.py
./run_final_refinement.sh
```

| Шаг | Что появляется |
|---|---|
| `python3 generate_inputs.py` | 273 папки `calculations/B12/<тип>/d_<d>/mult_<M>/` с `start.xyz`, `input.inp`, `metadata.json`; `manifest.json`, `summary_template.csv`, `report_template_B12.md`, шаблоны уточнения, папка `starter_xyz_examples/`, файл `README_B12_ORCA_workflow.md` |
| `./run_all.sh` | в каждой папке расчёта `output.out` и `output.err`; журнал `run_all.log` |
| `python3 analyze_results.py` | `summary.csv`, `best_structure_B12.txt`, `disk_usage_report.txt`; в папках расчётов `optimized.xyz`, `frequencies.txt`, `normal_modes_raw.txt`; папка `final_refinement/` с входом для лучшего минимума |
| `./run_final_refinement.sh` | `calculations/B12/final_refinement/output.out`, журнал `final_refinement.log` |

Генератор работает секунды и печатает `Created 273 ORCA input folders under calculations/B12`. Он перезаписывает `input.inp`, `start.xyz` и `metadata.json` в уже существующих папках. Выходные файлы он не трогает.

`analyze_results.py` можно запускать в любой момент, в том числе на частично посчитанном наборе. Он печатает `Parsed 273 calculation folders.` и путь к лучшему минимуму, если такой найден.

## Настройки run_all.sh

Скрипт запускает расчёты строго по одному, в алфавитном порядке путей, и пропускает папки `final_refinement` и `final_refinement_template`. Настраивается переменными окружения:

| Переменная | По умолчанию | Что делает |
|---|---|---|
| `ORCA_BIN` | результат `command -v orca` | полный путь к исполняемому файлу ORCA |
| `ROOT_DIR` | `calculations/B12` | где искать файлы `input.inp` |
| `TIME_LIMIT` | `4h` | предел времени на один расчёт, передаётся в `timeout` |
| `RESUME_MODE` | `1` | при `1` пропускать папки, где в `output.out` уже есть `ORCA TERMINATED NORMALLY` |
| `SLEEP_BETWEEN_JOBS` | `2` | пауза между расчётами, секунды |
| `LOG_FILE` | `run_all.log` | имя журнала |

```bash
ORCA_BIN=/opt/orca/orca TIME_LIMIT=6h ./run_all.sh
```

В журнале пропущенный расчёт отмечен строкой `SKIP`, запущенный строкой `START` и затем `OK` или `FAIL`. Причина неудачи записана рядом как `TIMEOUT` или `FAILED rc=...` с хвостом вывода ORCA. Код возврата скрипта равен 1, если хотя бы один расчёт не удался.

Счёт долгий, поэтому запускать его стоит в `tmux`. Прерванный запуск продолжается той же командой.

### Только часть набора

`ROOT_DIR` может указывать на любую подпапку:

```bash
ROOT_DIR=calculations/B12/bilayer_3d ./run_all.sh
```

Две контрольные плоские структуры, `planar_double_ring` и `quasi_planar_buckled_double_ring` (42 расчёта), запускает отдельный скрипт:

```bash
./run_planar_controls.sh
```

Он вызывает `run_all.sh` для каждой из двух папок и пишет в `planar_controls.log`. При полном запуске `run_all.sh` эти же папки считаются в общей очереди, во второй её половине.

### run_all_timeout.sh

Упрощённый вариант того же цикла. Путь `/opt/orca/orca`, предел 4 часа и журнал `run_all_timeout.log` записаны в самом скрипте, переменные окружения он не читает, поток ошибок ORCA в файл не сохраняет.

## Этап без частот

Чтобы сначала только оптимизировать геометрии, а частоты считать потом для лучших:

```bash
B12_PRELIMINARY_RUN_TYPE=Opt python3 generate_inputs.py
```

Допустимые значения: `Opt` и `Opt Freq`. Расчёты без `Freq` скрипт анализа истинными минимумами не признаёт, готового шага «досчитать частоты для выбранных» в репозитории нет.

## Уточнение лучшей структуры

`analyze_results.py` копирует геометрию лучшего минимума в `calculations/B12/final_refinement/best_start.xyz` и пишет рядом `input.inp` на уровне `PBE0 D3BJ def2-TZVP Opt Freq`. `run_final_refinement.sh` запускает этот расчёт без ограничения по времени. Он откажется работать, если во входном файле есть слово `Grid5` или нет `Freq`.

| Переменная | По умолчанию |
|---|---|
| `ORCA_BIN` | результат `command -v orca` |
| `FINAL_DIR` | `calculations/B12/final_refinement` |
| `LOG_FILE` | `final_refinement.log` |

Результат уточнения в `summary.csv` не попадает: `analyze_results.py` пропускает папку `final_refinement`. Энергию и частоты нужно смотреть в выходном файле:

```bash
grep "FINAL SINGLE POINT ENERGY" calculations/B12/final_refinement/output.out | tail -n 1
grep -c "imaginary mode" calculations/B12/final_refinement/output.out
```

## Сколько это занимает

По строкам `TOTAL RUN TIME` в выходных файлах репозитория, на 8 ядрах:

| Расчёты | Время одного расчёта |
|---|---|
| `bilayer_3d` с частотами, 13 расчётов | от 12 минут до 1 часа 32 минут |
| все 28 завершённых | от 12 минут до 4 часов 2 минут, в сумме около 39.5 часа |

При пределе 4 часа полный перебор 273 папок занимает до 273 × 4 часов. Уточнение на def2-TZVP не запускалось, времени для него нет.

## Чтобы получить те же числа

Опубликованные энергии получены не с теми входными файлами, которые создаёт генератор (см. раздел «С какими ключами шли расчёты» в [methodology.md](methodology.md)). Для сопоставимого результата:

- в строку ключевых слов `input.inp` после `def2-SVP` нужно вручную добавить `NoRI`. Генератор этот ключ не пишет;
- 15 расчётов, которые завершились нормально, но шли без `Freq`, `run_all.sh` пропустит. Чтобы пересчитать такой расчёт с частотами, укажите его папку и отключите пропуск:

```bash
ROOT_DIR=calculations/B12/compact_3d/d_3.0/mult_1 RESUME_MODE=0 ./run_all.sh
```

## Как проверить результат

Число нормально завершённых расчётов:

```bash
grep -l "ORCA TERMINATED NORMALLY" calculations/B12/*/*/*/output.out | wc -l
```

Опорные значения из репозитория для расчёта `bilayer_3d/d_3.5/mult_1`:

| Величина | Значение |
|---|---|
| Полная энергия | `-297.373546508462 Eh` |
| Колебательных мод | 30 |
| Наименьшая частота | 193.27 см⁻¹ |
| Наибольшая частота | 1358.99 см⁻¹ |
| Мнимых частот | 0 |

В `summary.csv` должно быть 273 строки данных. Если планарные и квазипланарная структуры досчитаны, раздел `Best preliminary B12 true minimum` в `best_structure_B12.txt` может указать уже на другую структуру: отбор идёт по всем истинным минимумам сразу.
