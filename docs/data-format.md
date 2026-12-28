# Данные в репозитории

Какие файлы лежат в `calculations/B12/`, как устроены имена папок и что означает каждая колонка `summary.csv`. Нужен тому, кто хочет прочитать результаты или обработать их своим скриптом.

## Структура папок

```text
generate_inputs.py                 создаёт дерево расчётов
analyze_results.py                 разбирает выходные файлы ORCA
run_all.sh, run_all_timeout.sh,
run_planar_controls.sh,
run_final_refinement.sh            запуск ORCA
starter_xyz_examples/              13 стартовых геометрий при d = 2.0 Å
final_refinement_template.inp      шаблон входа для уточнения
final_refinement_template_from_calculations/input.inp    копия того же шаблона
calculations/B12/
  manifest.json                    список всех 273 расчётов
  summary.csv                      сводная таблица
  summary_template.csv             одна строка заголовков
  best_structure_B12.txt           лучший найденный минимум
  disk_usage_report.txt            размер папок расчётов
  report_B12_preliminary.md        отчёт по результатам
  report_template_B12.md           шаблон отчёта
  final_refinement/                вход для уточнения лучшей структуры
  final_refinement_template/input.inp    шаблон с незаполненной мультиплетностью
  <тип>/d_<d>/mult_<M>/            один расчёт
```

Имя папки расчёта складывается из трёх частей:

| Часть | Пример | Значение |
|---|---|---|
| `<тип>` | `bilayer_3d` | тип стартовой геометрии, один из 13 (перечень в [methodology.md](methodology.md)) |
| `d_<d>` | `d_3.5` | начальное расстояние в ангстремах с одним знаком после точки, от `d_2.0` до `d_5.0` |
| `mult_<M>` | `mult_1` | мультиплетность: `mult_1`, `mult_3` или `mult_5` |

## Файлы одного расчёта

| Файл | Кто создаёт | В скольких папках | Что внутри |
|---|---|---:|---|
| `start.xyz` | `generate_inputs.py` | 273 | стартовая геометрия; в строке комментария тип, заряд, мультиплетность и `d` |
| `input.inp` | `generate_inputs.py` | 273 | входной файл ORCA |
| `metadata.json` | `generate_inputs.py` | 273 | параметры расчёта |
| `output.out` | ORCA | 36 | полный вывод программы, от 0.4 до 14 МБ |
| `optimized.xyz` | `analyze_results.py` | 36 | последняя геометрия из `output.out` |
| `frequencies.txt` | `analyze_results.py` | 13 | 30 колебательных частот |
| `normal_modes_raw.txt` | `analyze_results.py` | 13 | задуман для смещений нормальных мод; в имеющихся файлах только четыре служебные строки |
| `input.bas0` … `input.bas5`, `input.carthess`, `input.hostnames` | ORCA | 9 | служебные файлы, оставшиеся от расчётов `compact_3d`, которые не завершились или не сошлись; для анализа не нужны |

Волновые функции, гессианы и траектории оптимизации в репозитории не хранятся: `.gitignore` исключает `*.gbw`, `*.hess`, `*.engrad`, `input.opt`, `input.xyz`, `input_trj.xyz`, `output.err` и журналы `*.log`.

### metadata.json

| Поле | Значение |
|---|---|
| `cluster` | всегда `B12` |
| `structure_name` | тип стартовой геометрии |
| `structure_family` | семейство: `3d`, `planar` или `quasi_planar` |
| `description` | описание типа на английском |
| `initial_distance_A` | `d`, Å |
| `charge`, `multiplicity` | заряд и мультиплетность |
| `method`, `dispersion`, `basis` | `PBE0`, `D3BJ`, `def2-SVP` |
| `nprocs` | число процессов |
| `maxcore_MB_per_process` | память на процесс, МБ |
| `run_type` | тип расчёта, заложенный генератором: `Opt Freq` или `Opt` |
| `min_distance_A`, `max_distance_A`, `mean_distance_A` | кратчайшее, наибольшее и среднее расстояние между атомами в стартовой геометрии, Å |

`run_type` показывает настройку генератора, а не то, с какими ключами расчёт шёл на самом деле. Настоящую строку ключевых слов нужно смотреть в `output.out`.

`manifest.json` содержит один ключ `calculations` со списком из 273 записей. Каждая запись повторяет `metadata.json` и добавляет поле `path` с путём к папке.

### optimized.xyz

Обычный XYZ: число атомов, строка комментария `Optimized coordinates extracted from <путь к output.out>`, 12 строк с координатами в ангстремах.

Координаты берутся из последнего блока `CARTESIAN COORDINATES (ANGSTROEM)` в `output.out`. Файл создаётся для любого расчёта, в выводе которого есть координаты, в том числе для оборванного. Оптимизация сошлась в 27 расчётах из 36, в остальных девяти `optimized.xyz` содержит геометрию последнего выполненного шага.

### frequencies.txt

```text
Source output: <путь к output.out>
All frequencies parsed: 36
Vibrational frequencies used for B12 check: 30
Expected nonlinear B12 vibrational modes: 30

# mode_number,frequency_cm-1,imaginary,ir_intensity,reduced_mass,force_constant
1,193.27000000,false,,,
```

| Колонка | Значение |
|---|---|
| `mode_number` | номер колебательной моды от 1 до 30 |
| `frequency_cm-1` | частота, см⁻¹ |
| `imaginary` | `true`, если частота ниже `-1.0 см⁻¹` |
| `ir_intensity`, `reduced_mass`, `force_constant` | ИК-интенсивность, приведённая масса, силовая постоянная; во всех имеющихся файлах пусто |

ORCA печатает 36 значений (`3N` для 12 атомов). Первые шесть отвечают сдвигам и вращениям кластера как целого и равны нулю. Скрипт берёт последние 30.

## summary.csv

Одна строка на папку расчёта, всего 273 строки и строка заголовков. Порядок строк алфавитный по пути. Таблицу пишет `analyze_results.py`.

| Колонка | Единицы | Откуда берётся |
|---|---|---|
| `cluster` | | всегда `B12` |
| `structure_name` | | тип стартовой геометрии |
| `structure_family` | | `3d`, `planar`, `quasi_planar` |
| `initial_distance_A` | Å | `d` |
| `charge` | | из строки `* xyzfile` в `input.inp` |
| `multiplicity` | | оттуда же |
| `method` | | первое из имён `PBE0`, `B3LYP`, `R2SCAN-3C`, `BP86`, `TPSS`, найденное в строке ключевых слов `input.inp` |
| `basis` | | первое слово той же строки, начинающееся с `def2-` |
| `total_energy_Eh` | Eh | последнее значение `FINAL SINGLE POINT ENERGY` в `output.out`; пусто, если значения нет |
| `relative_energy_eV` | эВ | `(E − E₀) × 27.211386245988`, где `E₀` равна наименьшей энергии среди истинных минимумов |
| `terminated_normally` | `True`/`False` | в `output.out` есть строка `ORCA TERMINATED NORMALLY` |
| `scf_converged` | `True`/`False` | `False`, если в выводе встречается `SCF NOT CONVERGED`; иначе `True`, если найдено `SCF CONVERGED AFTER`, `SCF CONVERGENCE HAS BEEN ACHIEVED` или `TOTAL SCF TIME` |
| `has_imaginary_frequencies` | `True`/`False` | среди 30 колебательных частот есть значение ниже `-1.0 см⁻¹` |
| `number_of_imaginary_frequencies` | | число таких частот |
| `min_real_frequency_cm-1` | см⁻¹ | наименьшая из колебательных частот выше `1.0 см⁻¹`; пусто, если частот нет |
| `number_of_vibrational_modes` | | число найденных колебательных мод: 30 или 0 |
| `optimized_xyz_path` | | путь к `optimized.xyz`; пусто, если координат в выводе нет |
| `output_path` | | путь к `output.out`; заполнен, даже если файла нет |

Колонки «истинный минимум» в таблице нет. Это строки, в которых одновременно `terminated_normally = True`, `scf_converged = True`, заполнена `total_energy_Eh`, `has_imaginary_frequencies = False` и `number_of_vibrational_modes = 30`. В текущей таблице их 13.

На что обратить внимание:

- `has_imaginary_frequencies = False` при `number_of_vibrational_modes = 0` означает, что частоты не считались. Отсутствие мнимых частот такая строка не подтверждает.
- Сходимость оптимизации геометрии в таблицу не попадает. У `compact_3d/d_3.5/mult_1` стоит `terminated_normally = True`, хотя оптимизация остановилась на пределе в 300 шагов.
- У строк с `terminated_normally = False` энергия взята с последнего выполненного шага. Таких строк две: `compact_3d/d_2.5/mult_3` и `compact_3d/d_4.0/mult_1`, обе с относительной энергией больше 55 эВ.
- `relative_energy_eV` бывает отрицательной: у `compact_3d/d_3.0/mult_1` стоит `-0.00004333`, потому что этот расчёт без частот не входит в число истинных минимумов и точкой отсчёта не служит.
- `method` и `basis` читаются из текущего `input.inp`. Ключ `NoRI`, с которым шли почти все расчёты, в таблице не виден (см. [methodology.md](methodology.md)).
- Пути записаны с обратной косой чертой: таблица собрана в Windows.

Итог по текущей таблице: энергия есть в 30 строках, нормальное завершение в 28, частоты в 13.

## best_structure_B12.txt

Текстовая карточка лучшего истинного минимума: правило отбора, путь к расчёту, `d`, заряд, мультиплетность, метод, базис, полная и относительная энергия, признаки завершения, размер папки, координаты в формате XYZ, список 30 частот и вывод на английском. Поля `IR`, `red_mass` и `force_const` в списке частот пустые.

## disk_usage_report.txt

Общий размер `calculations/B12/` на момент анализа и размер каждой папки расчёта в мегабайтах по убыванию. Размеры посчитаны на машине, где шёл счёт, вместе с файлами, которые в репозиторий не попали.

## final_refinement/

| Файл | Что внутри |
|---|---|
| `input.inp` | вход `PBE0 D3BJ def2-TZVP Opt Freq` с мультиплетностью лучшего минимума |
| `best_start.xyz` | копия `optimized.xyz` лучшего минимума |
| `metadata.json` | `purpose`, `source_calculation`, `source_optimized_xyz`, `charge`, `multiplicity`, `preliminary_total_energy_Eh` (Eh), `preliminary_relative_energy_eV` (эВ) |

## Что искать в output.out

| Строка или заголовок | Что там |
|---|---|
| `INPUT FILE` | входной файл, с которым шёл расчёт, строки вида `\|  5> ! PBE0 ...` |
| `GEOMETRY OPTIMIZATION CYCLE` | начало очередного шага оптимизации |
| `FINAL SINGLE POINT ENERGY` | энергия на каждом шаге, Eh; итоговая стоит последней |
| `*** OPTIMIZATION RUN DONE ***` | оптимизация сошлась |
| `The optimization did not converge but reached the maximum number` | исчерпан предел шагов |
| `VIBRATIONAL FREQUENCIES` | 36 частот в см⁻¹, первые шесть нулевые |
| `NORMAL MODES`, `IR SPECTRUM` | смещения нормальных мод и ИК-интенсивности |
| `THERMOCHEMISTRY AT 298.15K` | нулевая энергия, энтальпия, энергия Гиббса |
| `ORCA TERMINATED NORMALLY`, `TOTAL RUN TIME` | нормальное завершение и время счёта |
