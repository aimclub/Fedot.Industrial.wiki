# Пререлиз прогнозирования 27.04.2026

> Эта страница перенесена из документации репозитория, чтобы справочные материалы по методам, экспериментам и бенчмаркам жили в wiki, а не в кодовой ветке.

---

## Источник: `docs/release_summary/forecasting_prerelease_270426/0.Хронология изменения в кодовой базе.md`

# История разработки forecasting-ветки

## Назначение

Этот документ объясняет, почему forecasting-ветка пришла к текущей архитектуре. Reference-документы отвечают на вопрос “как пользоваться”, а эта история отвечает на вопрос “почему так сделано”.

## 1. Отказ от legacy FEDOT `lagged`

Изначально forecasting path пытался встроить FEDOT `lagged` operation напрямую. На практике это дало слишком много ошибок на стыке Industrial runtime и ядра FEDOT.

Решение ветки:

- добавить Industrial operation `hankelisation`;
- сделать её pipeline-compatible;
- вынести `window_size` и `stride` в явный contract;
- использовать `hankelisation -> ridge` как проверенный baseline.

Итог: Industrial получил собственный управляемый trajectory-transform вместо хрупкого внешнего fallback.

## 2. Stage-first forecasting runtime

Следующий шаг был архитектурным: перестать воспринимать forecasting-модель как монолит.

Целевая схема:

```text
trajectory_transform -> decomposition -> rank_truncation -> forecast_head
```

Эта схема стала общей для:

- lagged models;
- low-rank models;
- HAVOK/OKHS;
- neural heads;
- hybrid ensembles.

## 3. Named composite models

Ветка добавила stage-aware модели:

- `lagged_ridge_forecaster`
- `low_rank_lagged_ridge_forecaster`
- `hybrid_ensemble_forecaster`
- `okhs_fdmd_forecaster`

Главная цель была не заменить все старые entrypoints сразу, а дать новые обертки, которые модули бенчмаркинга и
модуль тюнинга могут понимать одинаково.

## 4. Explicit stage tuning

Stage tuning был вынесен в отдельный слой:

- stage plan;
- stage search spaces;
- sequential stage tuning execution;
- runtime bridge на реальных временных рядах;
- multi-fold temporal split.

Важное решение: stage tuning больше не оценивается на одной "хвостовой отложенной выборке" по умолчанию. Runtime
поддерживает temporal CV через `time_series_split`, `expanding_window`, `rolling_window` и compatibility `holdout`.

## 5. Benchmark/v2 как runtime-facing слой

`benchmark/industrial` был усилен как основной слой вычислений:

- `ForecastingSuiteRunner`;
- item-level persistence;
- resume mode;
- post-fit tuning comparison;
- progress/verbosity policy;
- stage diagnostics artifacts;
- family-level summaries.

Это решает практическую боль длинных benchmark-запусков: если процесс падает, уже посчитанные результаты не теряются.

## 6. Result visualization

Для анализа `progress/items/*.json` добавлен отдельный слой визуализации.

Он строит:

- history + forecast-zone zoom;
- fold diagnostics;
- per-series relative gain;
- aggregate baseline vs tuned scatter;
- regime diagnostics summary;
- HTML summary с gallery history-графиков.

Этот модуль специально работает от инкрементальный чекпоинт, чтобы его можно было запускать даже на частично завершённых
benchmark-прогонах.

## 7. Neural head bridge и neural runtime cleanup

Neural forecasting был приведён к общей спецификации.

Сделано:

- `patch_tst_model`, `tst_model`, `tcn_model`, `deepar_model`, `nbeats_model` подключены как `neural_forecaster`;
- defaults вынесены в общий neural runtime layer;
- `epochs`, `batch_size`, `learning_rate`, `device` исключены из search space;
- scheduler и early stopping отвечают за обучение;
- diagnostics стали частью stage-aware contract.

## 8. Реорганизация `ts_forecasting`

Пакет был разложен по тематическим подпакетам:

- `lagged_model`
- `dmd_models`
- `ensemble_models`
- `neural_models`
- `forecast_tuning`
- `regime_utils`

Legacy paths оставлены только как compatibility shims там, где это нужно для старых импортов.

## 9. Текущие ограничения

На момент подготовки ветки к публикации сознательно остаются следующие ограничения:

- не весь старый OKHS backend превращён в полностью graph-native primitive runtime;
- часть legacy examples и локальных результатов остаётся вне PR;
- neural models подключены к stage vocabulary, но не все они одинаково глубоко оптимизированы по качеству;
- full benchmark cohorts требуют отдельного runtime окружения и не должны блокировать merge небольших API/docs/test changes.

## 10. Что переносится на следующий цикл

Следующий цикл стоит вести не как “ещё один большой рефакторинг”, а как серию точечных PR:

- довести OKHS до более полного primitive graph;
- расширить quality gates на реальные M4 cohorts;
- усилить model-specific diagnostics;
- добавить retry-failed-only режим для benchmark resume;
- постепенно сокращать compatibility shims, когда downstream imports стабилизируются.

---

## Источник: `docs/release_summary/forecasting_prerelease_270426/1.Онбординг для разработчиков новых релизов.md`

# Onboarding Guide Для Forecasting-Разработчиков В `Fedot.Industrial`

## Оглавление

- [1. Назначение документа](#1-назначение-документа)
- [2. Архитектурный снимок forecasting stack](#2-архитектурный-снимок-forecasting-stack)
- [3. Карта forecasting-пакетов](#3-карта-forecasting-пакетов)
- [4. Схема model families](#4-схема-model-families)
- [5. Базовые runtime contracts](#5-базовые-runtime-contracts)
- [6. Stage-tuning contracts](#6-stage-tuning-contracts)
- [7. Benchmark и evaluation contracts](#7-benchmark-и-evaluation-contracts)
- [8. Как проходит один forecasting run](#8-как-проходит-один-forecasting-run)
- [9. Как читать код по семействам моделей](#9-как-читать-код-по-семействам-моделей)
- [10. Как добавить новую forecasting-модель](#10-как-добавить-новую-forecasting-модель)
- [11. Как дебажить forecasting stack](#11-как-дебажить-forecasting-stack)
- [12. Частые ловушки](#12-частые-ловушки)
- [13. Рекомендуемый маршрут чтения для нового разработчика](#13-рекомендуемый-маршрут-чтения-для-нового-разработчика)

## 1. Назначение документа

Этот документ нужен разработчику, который заходит именно в forecasting-часть `Fedot.Industrial`.

Его цель:

- дать **быструю карту forecasting stack**;
- объяснить, как устроены текущие **model families**;
- зафиксировать **runtime contracts**, на которых сейчас держится forecasting runtime;
- показать, как forecasting связан с `benchmark/industrial`;
- дать практический порядок действий при добавлении, рефакторинге или отладке forecasting-модели.

Это не roadmap и не PR plan. Это именно **рабочий onboarding guide**.

Для общего engineering-контекста лучше читать вместе с:

- [industrial_development_guide.md](./industrial_development_guide.md)
- [radical_forecasting_refactor_plan.md](../../pr_plans/radical_forecasting_refactor_plan.md)
- [forecasting_phase_2_roadmap.md](../../pr_plans/forecasting_phase_2_roadmap.md)
- [forecasting_suite_workflow.md](../../benchmark_v2/forecasting_suite_workflow.md)
- [forecasting_developer_architecture.md](2.Концептуальная схема разработанной архитектуры модулья прогнозирования)

## 2. Архитектурный снимок forecasting stack

Текущая целевая модель forecasting stack в Industrial такая:

```mermaid
flowchart LR
    A["time series / InputData"] --> B["trajectory_transform"]
    B --> C["decomposition"]
    C --> D["rank_truncation"]
    D --> E["forecast_head"]
    E --> F["forecast + diagnostics"]
    F --> G["stage tuning"]
    F --> H["benchmark/industrial artifacts"]
    F --> I["regime routing / family evaluation"]
```

Главная идея:

- forecasting больше не должен мыслиться как один большой monolithic forecaster;
- даже если модель оформлена как shell-класс, внутри неё желательно видеть stage decomposition:
    - trajectory transform
    - decomposition
    - rank truncation
    - forecast head

Практическое следствие:

- если модель сложно описать в терминах stages, значит она пока ещё architectural outlier;
- если tuning, benchmark и diagnostics живут в других понятиях, чем runtime, значит стек ещё не до конца выровнен.

## 3. Карта forecasting-пакетов

Текущая структура [`ts_forecasting`](../../fedot_ind/core/models/ts_forecasting/__init__.py):

| Пакет             | Что там находится                            | Для чего заходить                       |
|-------------------|----------------------------------------------|-----------------------------------------|
| `lagged_model`    | lagged/low-rank/page/topological модели      | базовые и low-rank forecasting families |
| `dmd_models`      | HAVOK, OKHS/fDMD и близкие operator-models   | operator-style forecasting              |
| `ensemble_models` | hybrid/composite модели                      | branch-based forecasting и aggregation  |
| `neural_models`   | neural heads и bridge/runtime слой           | neural forecasting contracts            |
| `forecast_tuning` | stage tuning plan, execution, runtime bridge | tuning orchestration                    |
| `regime_utils`    | diagnostics и routing                        | explainability, family routing          |
| `lagged_strategy` | legacy compatibility entrypoints             | backward compatibility и старые imports |

Содержимое по файлам сейчас выглядит так:

### `lagged_model`

- [lagged_ridge_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/lagged_ridge_forecaster.py)
- [low_rank_lagged_ridge_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/low_rank_lagged_ridge_forecaster.py)
- [mssa_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/mssa_forecaster.py)
- [ssa_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/ssa_forecaster.py)
- [topo_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/topo_forecaster.py)

### `dmd_models`

- [havok_forecaster.py](../../fedot_ind/core/models/ts_forecasting/dmd_models/havok_forecaster.py)
- [okhs_fdmd_forecaster.py](../../fedot_ind/core/models/ts_forecasting/dmd_models/okhs_fdmd_forecaster.py)

### `neural_models`

- [neural_forecast_head.py](../../fedot_ind/core/models/ts_forecasting/neural_models/neural_forecast_head.py)
- [neural_forecast_head_bridge.py](../../fedot_ind/core/models/ts_forecasting/neural_models/neural_forecast_head_bridge.py)

### `ensemble_models`

- [hybrid_ensemble_forecaster.py](../../fedot_ind/core/models/ts_forecasting/ensemble_models/hybrid_ensemble_forecaster.py)

### `forecast_tuning`

- [stage_tuning.py](../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning.py)
- [stage_tuning_execution.py](../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning_execution.py)
- [stage_tuning_runtime.py](../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning_runtime.py)

### `regime_utils`

- [regime_diagnostics.py](../../fedot_ind/core/models/ts_forecasting/regime_utils/regime_diagnostics.py)
- [regime_routing.py](../../fedot_ind/core/models/ts_forecasting/regime_utils/regime_routing.py)

## 4. Схема model families

### 4.1. Canonical stage-native models

Source of truth сейчас находится в [forecasting_registry.py](../../fedot_ind/core/repository/forecasting_registry.py).

Текущий canonical набор:

- `lagged_ridge_forecaster`
- `topo_forecaster`
- `low_rank_lagged_ridge_forecaster`
- `ssa_forecaster`
- `mssa_forecaster`
- `havok_forecaster`
- `okhs_fdmd_forecaster`
- `hybrid_ensemble_forecaster`

Актуальные aliases:

- `mssa -> mssa_forecaster`
- `havok -> havok_forecaster`

### 4.2. Семейства моделей

| Family              | Модели                                                                                            | Идея                                    |
|---------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------|
| `lagged_linear`     | `lagged_forecaster`, `lagged_ridge_forecaster`, `topo_forecaster`                                 | lagged-like linear baselines            |
| `low_rank_linear`   | `low_rank_lagged_ridge_forecaster`, `ssa_forecaster`, `mssa_forecaster`                           | low-rank/page/hankel linear forecasting |
| `operator_model`    | `havok_forecaster`, `okhs`, `okhs_fdmd_forecaster`, `hybrid_ensemble_forecaster`, `classical_dmd` | operator-style or hybrid complex models |
| `neural_forecaster` | `patch_tst_model`, `tcn_model`, `deepar_model`, `nbeats_model`, `tft`                             | neural forecasting heads                |
| `simple_baseline`   | `naive_last_value`, `linear_trend`, etc.                                                          | простые fallback baselines              |

Family mapping централизован
в [regime_routing.py](../../fedot_ind/core/models/ts_forecasting/regime_utils/regime_routing.py)
через `adapter_name_to_family(...)`.

### 4.3. Подробная схема по моделям

| Модель                                                            | Основной runtime смысл                       | Типичный stage graph                                                     |
|-------------------------------------------------------------------|----------------------------------------------|--------------------------------------------------------------------------|
| `lagged_ridge_forecaster`                                         | canonical lagged baseline                    | `hankelisation -> ridge_head`                                            |
| `topo_forecaster`                                                 | lagged baseline на топологических признаках  | `hankelisation -> topological_features -> ridge_head`                    |
| `low_rank_lagged_ridge_forecaster`                                | low-rank lagged baseline                     | `hankelisation -> decomposition -> rank_truncation -> ridge_head`        |
| `ssa_forecaster`                                                  | compatibility wrapper над page/low-rank path | `page_embedding -> decomposition -> rank -> head`                        |
| `mssa_forecaster`                                                 | multivariate SSA-style path                  | `page_embedding -> decomposition -> rank -> head`                        |
| `havok_forecaster`                                                | switching/operator forecasting               | `hankelisation -> svd -> state/forcing head`                             |
| `okhs_fdmd_forecaster`                                            | OKHS/fDMD shell-first path                   | `trajectory -> representation/decomposition -> rank policy -> fdmd head` |
| `hybrid_ensemble_forecaster`                                      | composite model                              | `branch A + branch B + branch C -> weighted aggregation`                 |
| `patch_tst_model` / `tcn_model` / `deepar_model` / `nbeats_model` | neural heads                                 | neural head path with stage-aware wrapper/bridge                         |

## 5. Базовые runtime contracts

Главный source-of-truth:

- [forecasting_runtime.py](../../fedot_ind/core/models/ts_forecasting/forecasting_runtime.py)

### 5.1. `TensorDevicePolicy`

Назначение:

- единая политика выбора `device` и `dtype`;
- canonical internal behavior: `auto -> cuda if available else cpu`.

Почему это важно:

- device policy не должна тюниться как обычный hyperparameter;
- runtime и benchmark должны одинаково понимать, где и как создаются тензоры.

### 5.2. `ForecastTensorBatch`

Это основной internal payload forecasting runtime.

Содержит:

- `history`
- `target`
- `forecast_horizon`
- `idx`
- `metadata`

Смысл:

- не работать глубоко внутри runtime с сырыми `np.ndarray` и разрозненными полями;
- держать единый transport object для tensor-native forecasting path.

### 5.3. `ForecastingSplitSpec`

Задаёт правила разбиения временного ряда.

Поддерживаемые split kinds:

- `holdout`
- `time_series_split`
- `expanding_window`
- `rolling_window`
- `rolling_origin`
- `blocked`

Практический смысл:

- stage tuning и runtime evaluation не должны жить на одном ad hoc holdout;
- split semantics теперь является typed contract, а не спрятанной логикой.

### 5.4. `ForecastingFoldSplit`

Описывает один fold:

- train batch
- validation target
- индексы train/test
- fold metadata

Это важный debugging объект: если tuning ведёт себя странно, смотреть нужно именно на fold construction.

### 5.5. `ForecastingEvaluationResult`

Возвращает:

- `metric_name`
- `metric_value`
- `per_horizon_metrics`
- `metadata`

Этот объект нужен, чтобы:

- baseline и tuned evaluation сравнивались одинаково;
- benchmark и tuning говорили на одном metric contract.

### 5.6. Stage results

Основные stage-level results:

- `TrajectoryTransformResult`
- `DecompositionResult`
- `RankTruncationResult`
- `ForecastHeadResult`

Их смысл:

- превращать промежуточные стадии forecasting path в serializable, testable contracts;
- не держать stage metadata только в голове разработчика или в случайных dict-полях.

### 5.7. Boundary adapters

Важные boundary classes:

- `ForecastingBoundaryAdapter`
- `ForecastingRuntimeAdapter`

Роль:

- на границе с FEDOT можно иметь `InputData/OutputData`;
- внутри forecasting runtime лучше работать с `ForecastTensorBatch`.

## 6. Stage-tuning contracts

Главные файлы:

- [stage_tuning.py](../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning.py)
- [stage_tuning_execution.py](../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning_execution.py)
- [stage_tuning_runtime.py](../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning_runtime.py)

### 6.1. `ForecastingStageName`

Текущее canonical stage vocabulary:

- `trajectory_transform`
- `decomposition_rank`
- `forecast_head`
- `ensemble`

### 6.2. `ForecastingStageTuningPlan`

Это machine-readable описание того:

- какие стадии есть у модели;
- какие параметры относятся к какой стадии;
- какая family у модели;
- можно ли рассчитывать на simultaneous tuning.

На практике это означает, что модель должна уметь ответить:

`Что именно тюним сначала, что потом и в каком vocabulary?`

### 6.3. `ForecastingStageSearchSpace`

Это stage-specific search-space slice.

Нужен, чтобы:

- не тюнить всю модель как один неразборчивый blob;
- знать, какие параметры реально относятся к trajectory, rank или head stage.

### 6.4. `ForecastingStageTuningExecution`

Показывает:

- какие параметры были предложены;
- какие реально применились;
- какие проигнорированы;
- во что превратился parameter state после каждой стадии.

Для дебага это очень полезный объект: если tuning “ничего не меняет”, сначала надо смотреть его.

### 6.5. `SequentialStageTuningRunner`

Это coordinator-class для sequential tuning.

Он:

- итерируется по стадиям;
- строит candidate grids;
- прогоняет objective;
- выбирает лучший вариант stage-by-stage.

Именно его стоит читать, если задача касается tuning orchestration.

### 6.6. `ForecastMetricEvaluator`

Метрики больше не должны жить как большой `if/elif` helper.

Сейчас metric evaluation выделен в отдельный evaluator-класс, который маппит имя метрики на конкретную реализацию.

### 6.7. `ForecastingSeriesEvaluator`

Это runtime evaluator на уровне одного ряда.

Он отвечает за:

- split construction;
- training/evaluation по folds;
- сбор split metadata;
- формирование итоговой оценки.

### 6.8. `ForecastingSeriesStageTuningRunner`

Это orchestration-слой уже на уровне “baseline vs tuned”.

Он:

- считает baseline evaluation;
- строит objective;
- запускает sequential stage tuning;
- считает best-params evaluation;
- собирает `ForecastingSeriesStageTuningResult`.

## 7. Benchmark и evaluation contracts

Главный слой:

- [benchmark/industrial/core.py](../../benchmark/industrial/core.py)

### 7.1. Конфигурационные contracts

- `DatasetSpec`
- `ModelSpec`
- `RunSpec`
- `ArtifactSpec`
- `BenchmarkSuiteConfig`

Они описывают:

- что запускаем;
- над какими данными;
- с какими метриками;
- как пишем artifacts;
- как ведём progress/verbosity.

### 7.2. Runtime records

- `ForecastingSeriesRecord`
- `PredictionRecord`
- `MetricRecord`
- `BenchmarkRunRecord`
- `ForecastingBenchmarkResult`

Это основной benchmark-facing API. Если у модели нет корректного adapter path до этих records, она ещё не является
полноценным benchmark citizen.

### 7.3. Benchmark runner

Главный orchestration файл:

- [forecasting.py](../../benchmark/industrial/forecasting.py)

Ключевые coordinator classes:

- `ForecastingSuiteRunner`
- `ForecastingSeriesArtifactsRecorder`
- `ForecastingPostFitTuningCoordinator`

Хорошая mental model:

`runtime делает forecast, benchmark оформляет это в records и artifacts`

### 7.4. Policies

В benchmark/runtime сейчас уже есть централизованные policies:

- `ForecastingProgressPolicy`
- `ForecastingVerbosityPolicy`

Они нужны, чтобы:

- не размазывать logging/verbosity по нескольким слоям;
- централизованно управлять progress bars, metadata pruning и publication behavior.

## 8. Как проходит один forecasting run

Высокоуровневая схема:

```mermaid
flowchart TD
    A["BenchmarkSuiteConfig"] --> B["DatasetSpec + ModelSpec"]
    B --> C["ForecastingSuiteRunner"]
    C --> D["build_model_adapter(...)"]
    C --> E["ForecastingSeriesRecord"]
    E --> F["analyze_regime_diagnostics(...)"]
    F --> G["recommend_forecasting_model(...)"]
    D --> H["model.forecast(series_record)"]
    H --> I["baseline metrics"]
    I --> J["post-fit stage tuning"]
    J --> K["tuned metrics"]
    K --> L["BenchmarkRunRecord / MetricRecord / PredictionRecord"]
    L --> M["analytics.py -> artifacts"]
```

Практический смысл:

- баг может сидеть в runtime model implementation;
- или в adapter construction;
- или в stage tuning runtime;
- или в benchmark recording/publication layer.

Поэтому debugging обычно идёт не “внутрь модели сразу”, а по слоям.

## 9. Как читать код по семействам моделей

### 9.1. Если задача про lagged baselines

Читать в таком порядке:

1. [lagged_ridge_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/lagged_ridge_forecaster.py)
2. [low_rank_lagged_ridge_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/low_rank_lagged_ridge_forecaster.py)
3. [topo_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/topo_forecaster.py)
4. [stage_tuning.py](../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning.py)

### 9.2. Если задача про SSA/MSSA

Читать:

1. [mssa_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/mssa_forecaster.py)
2. [ssa_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/ssa_forecaster.py)
3. [forecasting_runtime.py](../../fedot_ind/core/models/ts_forecasting/forecasting_runtime.py)

### 9.3. Если задача про operator models

Читать:

1. [havok_forecaster.py](../../fedot_ind/core/models/ts_forecasting/dmd_models/havok_forecaster.py)
2. [okhs_fdmd_forecaster.py](../../fedot_ind/core/models/ts_forecasting/dmd_models/okhs_fdmd_forecaster.py)
3. [okhs_runtime.py](../../fedot_ind/core/models/kernel/okhs_runtime.py)
4. [regime_routing.py](../../fedot_ind/core/models/ts_forecasting/regime_utils/regime_routing.py)

### 9.4. Если задача про neural forecasting

Читать:

1. [neural_forecast_head.py](../../fedot_ind/core/models/ts_forecasting/neural_models/neural_forecast_head.py)
2. [neural_forecast_head_bridge.py](../../fedot_ind/core/models/ts_forecasting/neural_models/neural_forecast_head_bridge.py)
3. [stage_tuning_runtime.py](../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning_runtime.py)

### 9.5. Если задача про benchmark-side bugs

Читать:

1. [core.py](../../benchmark/industrial/core.py)
2. [forecasting.py](../../benchmark/industrial/forecasting.py)
3. [analytics.py](../../benchmark/industrial/analytics.py)
4. [verbosity.py](../../benchmark/industrial/verbosity.py)

## 10. Как добавить новую forecasting-модель

Рекомендуемая последовательность:

### Шаг 1. Определить family и stage graph

Нужно явно ответить:

- это `lagged_linear`, `low_rank_linear`, `operator_model` или `neural_forecaster`;
- как выглядит её stage graph.

### Шаг 2. Определить runtime contract

Нужно понимать:

- какие входные данные принимает runtime;
- какие diagnostics и metadata должна вернуть модель;
- что будет canonical parameter set.

### Шаг 3. Добавить stage tuning contract

Новая модель должна уметь участвовать в:

- `build_forecasting_stage_tuning_plan(...)`
- `build_forecasting_stage_search_spaces(...)`
- runtime stage tuning bridge

### Шаг 4. Прописать registry/defaults/search space

Минимум:

- [forecasting_registry.py](../../fedot_ind/core/repository/forecasting_registry.py)
- [default_operation_params.json](../../fedot_ind/core/repository/data/default_operation_params.json)
- [search_space.py](../../fedot_ind/core/tuning/search_space.py)

### Шаг 5. Подключить benchmark adapter

Путь:

- [forecasting.py](../../benchmark/industrial/forecasting.py)

Нужно обеспечить:

- `availability()`
- `forecast(...)`
- diagnostics metadata
- compatibility with baseline/tuned comparison

### Шаг 6. Добавить mirrored tests

Минимум:

- unit tests на runtime/helper logic;
- stage tuning tests;
- benchmark adapter regression test.

## 11. Как дебажить forecasting stack

### 11.1. Если падает import после реорганизации файлов

Проверять в таком порядке:

1. package `__init__.py`;
2. compatibility shims;
3. canonical import path в model file;
4. stage tuning/runtime imports;
5. benchmark adapter imports.

Это особенно важно после разбиения `ts_forecasting` на тематические пакеты.

### 11.2. Если модель не создаётся в benchmark

Смотреть:

1. `build_model_adapter(...)` в [forecasting.py](../../benchmark/industrial/forecasting.py)
2. `ModelSpec.params`
3. constructor сигнатуру модели
4. defaults/search space drift

### 11.3. Если tuning ведёт себя странно

Смотреть:

1. `ForecastingStageTuningPlan`
2. `ForecastingStageSearchSpace`
3. `ForecastingStageTuningExecution`
4. split spec и fold metadata
5. `ForecastingSeriesStageTuningResult`

### 11.4. Если benchmark-артефакты неполные или странные

Смотреть:

1. `BenchmarkRunRecord.metadata`
2. `verbosity policy`
3. `analytics.py`
4. family mapping и stage diagnostics payload

## 12. Частые ловушки

### 12.1. Несогласованность между constructor, defaults и search space

Это одна из самых частых причин benchmark/runtime bugs.

Проверять нужно всегда вместе:

- модель;
- `default_operation_params.json`;
- `search_space.py`;
- benchmark adapter.

### 12.2. Legacy import path всё ещё живёт рядом с новым

После реорганизации пакетов это особенно опасно: часть кода может использовать новый canonical path, а часть — старый
shim.

### 12.3. Модель benchmark-compatible, но не stage-aware

Это промежуточное состояние допустимо только временно. Зрелая forecasting-модель должна быть:

- benchmark-compatible;
- stage-aware;
- tuning-aware;
- routing-aware.

### 12.4. Diagnostics есть в runtime, но не доходят до benchmark

Если модель умеет `get_diagnostics()`, это ещё не значит, что `benchmark/industrial` их увидит. Нужно проверить adapter path и
serialization.

## 13. Рекомендуемый маршрут чтения для нового разработчика

### Минимальный маршрут

1. [forecasting_runtime.py](../../fedot_ind/core/models/ts_forecasting/forecasting_runtime.py)
2. [forecasting_registry.py](../../fedot_ind/core/repository/forecasting_registry.py)
3. [stage_tuning.py](../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning.py)
4. [stage_tuning_runtime.py](../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning_runtime.py)
5. [regime_routing.py](../../fedot_ind/core/models/ts_forecasting/regime_utils/regime_routing.py)
6. [benchmark/industrial/forecasting.py](../../benchmark/industrial/forecasting.py)

### Если хочется понять “живую” модельную архитектуру

1. [lagged_ridge_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/lagged_ridge_forecaster.py)
2. [mssa_forecaster.py](../../fedot_ind/core/models/ts_forecasting/lagged_model/mssa_forecaster.py)
3. [havok_forecaster.py](../../fedot_ind/core/models/ts_forecasting/dmd_models/havok_forecaster.py)
4. [okhs_fdmd_forecaster.py](../../fedot_ind/core/models/ts_forecasting/dmd_models/okhs_fdmd_forecaster.py)
5. [hybrid_ensemble_forecaster.py](../../fedot_ind/core/models/ts_forecasting/ensemble_models/hybrid_ensemble_forecaster.py)

### Если хочется понять benchmark flow end-to-end

1. [forecasting_suite_workflow.md](../benchmark_v2/forecasting_suite_workflow.md)
2. [core.py](../../benchmark/industrial/core.py)
3. [forecasting.py](../../benchmark/industrial/forecasting.py)
4. [analytics.py](../../benchmark/industrial/analytics.py)

---

## Краткая итоговая формула

Forecasting-разработка в Industrial устроена хорошо тогда, когда:

- модель понятна как stage graph;
- её runtime выражен typed contracts;
- tuning знает её stage structure;
- benchmark понимает её family и diagnostics;
- а debug path можно пройти по слоям, не распутывая один гигантский monolith.

## 14. Актуализация перед публикацией forecasting-ветки

Перед ревью этой ветки новый разработчик должен читать onboarding вместе с новыми reference-документами:

- [forecasting_runtime_api_reference.md](./4. Обзор этапов процесса прогнозирования в новой архитектурной реализации)
- [forecasting_models_reference.md](./3.Обзор реализаций текущих моделей прогнозирования)
- [benchmark_v2_forecasting_guide.md](./5.Модуль бенчмаркинга для валидации моделей прогнозирования)
- [forecasting_branch_development_history.md](./0.Хронология изменения в кодовой базе)
- [forecasting_merge_artifact_policy.md](./6.Правила формирования PR и коммитов)

### Куда смотреть при типовом баге

Если падает forecasting model:

- сначала проверить model family и canonical import path;
- затем открыть соответствующий подпакет `lagged_model`, `dmd_models`, `neural_models` или `ensemble_models`;
- после этого проверить `get_diagnostics()` и stage tuning hooks.

Если падает tuning:

- начать с `forecast_tuning/stage_tuning.py`;
- затем проверить `stage_tuning_execution.py`;
- после этого смотреть `stage_tuning_runtime.py` и split metadata.

Если падает benchmark run:

- начать с `benchmark/industrial/forecasting.py`;
- проверить `ModelSpec.params`;
- проверить adapter constructor;
- затем смотреть `stage_tuning_report_error` или item checkpoint в `progress/items`.

Если нужно анализировать уже сохранённые результаты:

- использовать `benchmark/industrial/result_visualization.py`;
- для M4 lagged debug path запускать `benchmark/industrial/examples/benchmark/visualize_m4_lagged_results_240426.py`;
- для полной отрисовки всех series передавать `--max-series-plots all`.

### Что не коммитить

Не добавлять в PR:

- benchmark results;
- `progress/items`;
- visualizations;
- локальные datasets;
- checkpoint-файлы;
- архивы и тяжёлые generated artifacts.

Подробное правило зафиксировано в [forecasting_merge_artifact_policy.md](./6.Правила формирования PR и коммитов).

---

## Источник: `docs/release_summary/forecasting_prerelease_270426/2.Концептуальная схема разработанной архитектуры модулья прогнозирования.md`

# Визуальная Архитектурная Схема Forecasting Stack

## Назначение

Этот документ дополняет [forecasting_developer_onboarding.md](./1.Онбординг для разработчиков новых релизов) и даёт
быстрый
визуальный вход в forecasting-архитектуру `Fedot.Industrial`.

Его удобно использовать:

- как первую карту при onboarding;
- как краткую шпаргалку во время рефакторинга;
- как reference при обсуждении новых моделей, tuning-flow и benchmark integration.

## 1. Общая Архитектура Forecasting Stack

```mermaid
flowchart TD
    A["Raw series / FEDOT InputData"] --> B["ForecastingBoundaryAdapter"]
    B --> C["ForecastTensorBatch"]

    C --> D["trajectory_transform"]
    D --> E["decomposition"]
    E --> F["rank_truncation"]
    F --> G["forecast_head"]

    G --> H["ForecastHeadResult / forecast"]
    H --> I["model diagnostics"]
    H --> J["stage tuning runtime"]
    H --> K["benchmark/industrial"]

    L["regime diagnostics"] --> M["routing decision"]
    M --> K
    I --> K
    J --> K
```

### Что важно помнить

- `InputData/OutputData` — это boundary-layer, а не внутренний forecasting runtime.
- Внутри runtime canonical transport object — `ForecastTensorBatch`.
- Внутренний stage-first vocabulary:
    - `trajectory_transform`
    - `decomposition`
    - `rank_truncation`
    - `forecast_head`

## 2. Слои Системы

```mermaid
flowchart LR
    A["Boundary layer"] --> B["Runtime contracts"]
    B --> C["Model families"]
    C --> D["Tuning layer"]
    C --> E["Regime-aware layer"]
    C --> F["Benchmark layer"]

    A1["InputData / OutputData"] -.-> A
    B1["ForecastTensorBatch"] -.-> B
    B2["ForecastingSplitSpec"] -.-> B
    B3["ForecastingEvaluationResult"] -.-> B

    C1["lagged_model"] -.-> C
    C2["dmd_models"] -.-> C
    C3["ensemble_models"] -.-> C
    C4["neural_models"] -.-> C

    D1["stage_tuning"] -.-> D
    D2["stage_tuning_execution"] -.-> D
    D3["stage_tuning_runtime"] -.-> D

    E1["regime_diagnostics"] -.-> E
    E2["regime_routing"] -.-> E

    F1["benchmark/industrial/core.py"] -.-> F
    F2["benchmark/industrial/forecasting.py"] -.-> F
    F3["benchmark/industrial/analytics.py"] -.-> F
```

## 3. Карта Model Families

```mermaid
flowchart TD
    A["ts_forecasting"] --> B["lagged_model"]
    A --> C["dmd_models"]
    A --> D["ensemble_models"]
    A --> E["neural_models"]
    A --> F["forecast_tuning"]
    A --> G["regime_utils"]
    A --> H["lagged_strategy (compat)"]

    B --> B1["lagged_ridge_forecaster"]
    B --> B2["low_rank_lagged_ridge_forecaster"]
    B --> B3["ssa_forecaster"]
    B --> B4["mssa_forecaster"]
    B --> B5["topo_forecaster"]

    C --> C1["havok_forecaster"]
    C --> C2["okhs_fdmd_forecaster"]

    D --> D1["hybrid_ensemble_forecaster"]

    E --> E1["neural_forecast_head"]
    E --> E2["neural_forecast_head_bridge"]

    F --> F1["stage plans"]
    F --> F2["sequential tuning"]
    F --> F3["series evaluation"]

    G --> G1["regime diagnostics"]
    G --> G2["routing decision"]
```

### Семейства и смысл

```mermaid
flowchart LR
    A["lagged_linear"] --> A1["lagged_forecaster"]
    A --> A2["lagged_ridge_forecaster"]
    A --> A3["topo_forecaster"]

    B["low_rank_linear"] --> B1["low_rank_lagged_ridge_forecaster"]
    B --> B2["ssa_forecaster"]
    B --> B3["mssa_forecaster"]

    C["operator_model"] --> C1["havok_forecaster"]
    C --> C2["okhs_fdmd_forecaster"]
    C --> C3["hybrid_ensemble_forecaster"]

    D["neural_forecaster"] --> D1["patch_tst_model"]
    D --> D2["tcn_model"]
    D --> D3["deepar_model"]
    D --> D4["nbeats_model"]
```

## 4. Runtime Contracts

```mermaid
classDiagram
    class TensorDevicePolicy {
        +device: str
        +dtype: str
        +resolve_device()
        +resolve_dtype()
    }

    class ForecastTensorBatch {
        +history
        +target
        +forecast_horizon
        +idx
        +metadata
        +to()
        +to_dict()
    }

    class ForecastingSplitSpec {
        +kind
        +validation_horizon
        +n_splits
        +gap
        +max_train_size
        +initial_window
        +step_length
    }

    class ForecastingFoldSplit {
        +train_batch
        +validation_target
        +fold_index
        +train_start
        +train_end
        +test_start
        +test_end
        +metadata
    }

    class ForecastingEvaluationResult {
        +metric_name
        +metric_value
        +per_horizon_metrics
        +metadata
    }

    class TrajectoryTransformResult
    class DecompositionResult
    class RankTruncationResult
    class ForecastHeadResult

    TensorDevicePolicy --> ForecastTensorBatch
    ForecastTensorBatch --> ForecastingFoldSplit
    ForecastingSplitSpec --> ForecastingFoldSplit
    ForecastingFoldSplit --> ForecastingEvaluationResult
    ForecastTensorBatch --> TrajectoryTransformResult
    TrajectoryTransformResult --> DecompositionResult
    DecompositionResult --> RankTruncationResult
    RankTruncationResult --> ForecastHeadResult
```

### Ключевая идея

Если новый forecasting path нельзя описать через эти runtime contracts, значит он пока плохо встраивается в текущую
архитектуру.

## 5. Stage-Tuning Архитектура

```mermaid
flowchart TD
    A["model_name + base_params"] --> B["ForecastingStageTuningPlan"]
    A --> C["ForecastingStageSearchSpace"]

    B --> D["SequentialStageTuningRunner"]
    C --> D

    D --> E["ForecastingStageTuningExecution"]
    D --> F["best_parameters"]

    F --> G["ForecastingSeriesEvaluator"]
    G --> H["baseline evaluation"]
    G --> I["tuned evaluation"]

    H --> J["ForecastingSeriesStageTuningResult"]
    I --> J
```

### Типовой порядок стадий

```mermaid
flowchart LR
    A["trajectory_transform"] --> B["decomposition_rank"]
    B --> C["forecast_head"]
    C --> D["ensemble"]
```

### Для чего это нужно

- tuning идёт не по одному неразборчивому `param blob`;
- можно дебажить, на какой стадии качество реально меняется;
- benchmark может публиковать `baseline vs tuned` не как магию, а как stage-aware процесс.

## 6. Regime-Aware Слой

```mermaid
flowchart LR
    A["train series"] --> B["analyze_regime_diagnostics(...)"]
    B --> C["RegimeDiagnosticsResult"]
    C --> D["recommend_forecasting_model(...)"]
    D --> E["RegimeRoutingDecision"]
    E --> F["model family recommendation"]
    E --> G["benchmark metadata"]
    E --> H["routing evaluation"]
```

### Практический смысл

- routing — это отдельный доменный слой, а не часть конкретной forecasting-модели;
- benchmark сравнивает не только “кто лучше предсказал”, но и “насколько routing вообще попал в правильную family”.

## 7. Архитектура `benchmark/industrial`

```mermaid
flowchart TD
    A["BenchmarkSuiteConfig"] --> B["DatasetSpec[]"]
    A --> C["ModelSpec[]"]
    A --> D["RunSpec"]
    A --> E["ArtifactSpec"]

    B --> F["dataset adapter"]
    F --> G["ForecastingSeriesRecord[]"]

    C --> H["model adapter"]
    G --> I["ForecastingSuiteRunner"]
    H --> I

    I --> J["baseline forecast"]
    I --> K["post-fit stage tuning"]
    J --> L["MetricRecord / PredictionRecord"]
    K --> M["stage_tuning_report"]
    L --> N["BenchmarkRunRecord"]
    M --> N

    N --> O["ForecastingBenchmarkResult"]
    O --> P["analytics.py"]
    P --> Q["publication artifacts"]
```

### Основные benchmark contracts

```mermaid
classDiagram
    class DatasetSpec
    class ModelSpec
    class RunSpec
    class ArtifactSpec
    class BenchmarkSuiteConfig
    class ForecastingSeriesRecord
    class PredictionRecord
    class MetricRecord
    class BenchmarkRunRecord
    class ForecastingBenchmarkResult

    BenchmarkSuiteConfig --> DatasetSpec
    BenchmarkSuiteConfig --> ModelSpec
    BenchmarkSuiteConfig --> RunSpec
    BenchmarkSuiteConfig --> ArtifactSpec
    DatasetSpec --> ForecastingSeriesRecord
    ModelSpec --> BenchmarkRunRecord
    ForecastingSeriesRecord --> PredictionRecord
    ForecastingSeriesRecord --> MetricRecord
    BenchmarkRunRecord --> ForecastingBenchmarkResult
    PredictionRecord --> ForecastingBenchmarkResult
    MetricRecord --> ForecastingBenchmarkResult
```

## 8. Как Новая Модель Встраивается В Систему

```mermaid
flowchart TD
    A["Новая forecasting-модель"] --> B["Определить family"]
    B --> C["Определить stage graph"]
    C --> D["Определить runtime contract"]
    D --> E["Добавить defaults"]
    E --> F["Добавить search space"]
    F --> G["Добавить stage tuning plan"]
    G --> H["Подключить benchmark adapter"]
    H --> I["Добавить diagnostics"]
    I --> J["Добавить tests"]
```

### Минимальный integration checklist

- модель имеет canonical name;
- есть defaults;
- есть stage-tuning contract;
- есть benchmark adapter path;
- есть diagnostics и family mapping;
- есть mirrored tests.

## 9. Как Дебажить Forecasting Stack По Слоям

```mermaid
flowchart TD
    A["Есть bug"] --> B{"Где он проявился?"}

    B -->|"constructor / params"| C["registry + defaults + search space"]
    B -->|"training / tuning"| D["stage_tuning + split contracts"]
    B -->|"forecast shape / device"| E["forecasting_runtime contracts"]
    B -->|"routing mismatch"| F["regime_utils"]
    B -->|"suite / artifacts"| G["benchmark/industrial"]

    C --> H["forecasting_registry.py"]
    C --> I["default_operation_params.json"]
    C --> J["search_space.py"]

    D --> K["stage_tuning.py"]
    D --> L["stage_tuning_execution.py"]
    D --> M["stage_tuning_runtime.py"]

    E --> N["ForecastTensorBatch"]
    E --> O["ForecastingSplitSpec"]
    E --> P["TensorDevicePolicy"]

    F --> Q["regime_diagnostics.py"]
    F --> R["regime_routing.py"]

    G --> S["benchmark/industrial/forecasting.py"]
    G --> T["benchmark/industrial/analytics.py"]
```

## 10. Практический Use Case: Что Открывать Первым

### Если баг в модели

```mermaid
flowchart LR
    A["model shell"] --> B["runtime contracts"]
    B --> C["stage tuning contract"]
    C --> D["benchmark adapter"]
```

### Если баг в benchmark suite

```mermaid
flowchart LR
    A["ModelSpec"] --> B["build_model_adapter(...)"]
    B --> C["ForecastingSuiteRunner"]
    C --> D["BenchmarkRunRecord.metadata"]
    D --> E["analytics.py artifacts"]
```

### Если нужно быстро понять архитектуру

```mermaid
flowchart LR
    A["forecasting_runtime.py"] --> B["stage_tuning_runtime.py"]
    B --> C["regime_routing.py"]
    C --> D["benchmark/industrial/forecasting.py"]
    D --> E["analytics.py"]
```

---

## Краткий Итог

Forecasting stack в Industrial лучше всего понимать так:

- **runtime contracts** задают язык;
- **model families** реализуют разные forecasting-подходы;
- **stage tuning** управляет оптимизацией по этапам;
- **regime-aware layer** отвечает за диагностику и routing;
- **benchmark/industrial** превращает всё это в records, artifacts и сравнимые результаты.

Если разработчик видит эту систему именно в таком порядке, вход в forecasting-слой становится заметно проще.

---

## Источник: `docs/release_summary/forecasting_prerelease_270426/3.Обзор реализаций текущих моделей прогнозирования.md`

# Forecasting Models Reference

## Назначение

Этот документ описывает текущие модели прогнозирования после рефакторинга.
Фокус: какое семейство моделей, какие этапы есть внутри модели, гиперпараметры, что надо тюнить и как.

Главная идея ветки - модель должна быть понятна как граф вычислений, даже если наружу она экспортируется как удобный
shell-класс.

## Model families

| Family | Модели | Назначение |
| --- | --- | --- |
| `lagged_linear` | `lagged_forecaster`, `lagged_ridge_forecaster`, `topo_forecaster` | Надёжные лаговые baseline-модели |
| `low_rank_linear` | `low_rank_lagged_ridge_forecaster`, `ssa_forecaster`, `mssa_forecaster` | Лаговые/страничные модели в низкоранговом пространстве |
| `operator_model` | `havok_forecaster`, `okhs_fdmd_forecaster`, `hybrid_ensemble_forecaster`, `classical_dmd` | Operator/DMD-style модели и гибриды |
| `neural_forecaster` | `patch_tst_model`, `tst_model`, `tcn_model`, `deepar_model`, `nbeats_model` | Neural forecasting heads |

## Lagged linear

### `lagged_forecaster`

Stage decomposition:

- `trajectory_transform`: `window_size`, `stride`
- `forecast_head`: `channel_model`, `alpha`

Что тюнится:

- `window_size`
- `stride`
- `alpha`

Что не тюнится:

- `channel_model` в текущем benchmark path фактически поддержан как `ridge`
- `device`

Diagnostics:

- stage tuning report в `BenchmarkRunRecord.metadata["stage_tuning_report"]`
- comparison в `metadata["stage_tuning_comparison"]`

### `lagged_ridge_forecaster`

Stage decomposition:

- `hankelisation -> ridge_head`

Основные параметры:

- `window_size`
- `stride`
- `alpha`

Тесты:

- `test_stage_tuning.py`
- `test_stage_tuning_runtime.py`
- `test_benchmark_industrial.py`

### `topo_forecaster`

Stage decomposition:

- `hankelisation -> topological_features -> ridge_head`

Назначение:

- пока реализовано просто для совместимости с старой реализацией `topo_forecaster`, в стиле `lagged_ridge_forecaster`.

Тесты:

- `test_topo_forecaster.py`

## Low-rank linear

### `low_rank_lagged_ridge_forecaster`

Stage decomposition:

- `hankelisation -> svd_decomposition -> rank_truncation -> ridge_head`

Что тюнится:

- параметры окна;
- rank/decomposition policy;
- `alpha`.

Diagnostics:

- trajectory diagnostics;
- decomposition diagnostics;
- rank diagnostics;
- forecast head diagnostics.

### `ssa_forecaster` и `mssa_forecaster`

Stage decomposition:

- `page_embedding -> decomposition -> rank_truncation -> forecast_head`

Forecast head:

- `head_policy="mlp"` по умолчанию;
- `head_policy="linear"` как fallback.

MLP head tuning:

- `head_activation`
- `head_depth`

Не тюнится через search space:

- `head_epochs`
- `head_learning_rate`
- `device`

Причина: обучение регулируется early stopping, scheduler и runtime defaults.

Тесты:

- `test_mssa_forecaster.py`
- `test_forecasting_runtime.py`
- `test_stage_tuning.py`

## Operator models

### `havok_forecaster`

Stage decomposition:

- `hankelisation -> svd_decomposition -> state/forcing forecast heads`

Forecast head:

- MLP head по умолчанию;
- linear fallback для простых/коротких сценариев.

Что тюнится:

- trajectory/decomposition параметры;
- `head_activation`;
- `head_depth`.

Что не тюнится:

- `epochs`;
- `learning_rate`;
- `batch_size`;
- `device`.

Тесты:

- `test_havok_forecaster.py`
- `test_stage_tuning_runtime.py`

### `okhs_fdmd_forecaster`

Stage decomposition:

- `hankelisation -> decomposition -> rank_truncation -> okhs_fdmd_head`

Состояние:

- модель уже имеет typed spec/run-result layer;
- старый kernel-level backend остаётся compatibility backend;
- stage diagnostics вынесены в общий vocabulary.

### `hybrid_ensemble_forecaster`

Stage decomposition:

- branch A: lagged baseline;
- branch B: low-rank lagged baseline;
- branch C: operator/neural branch;
- ensemble head: weighted aggregation.

Diagnostics:

- branch forecasts;
- branch metrics;
- ensemble weights;
- branch diagnostics.

## Neural forecasters

Модели:

- `patch_tst_model`
- `tst_model`
- `tcn_model`
- `deepar_model`
- `nbeats_model`

Runtime defaults:

- `epochs=150`
- `batch_size=16`
- `learning_rate=0.001`
- `device="cuda"` с fallback через device policy

Что тюнится:

- архитектурные параметры модели;
- patch/context параметры там, где модель реально их использует;
- activation/depth для MLP-like heads.

Что не тюнится:

- `epochs`;
- `batch_size`;
- `learning_rate`;
- `device`.

Причина:

- эти параметры являются runtime policy, а не model search space;
- learning rate регулируется scheduler;
- длительность обучения регулируется early stopping.

Тесты:

- `test_neural_forecast_head_bridge.py`
- `test_forecasting_neural_common.py`
- `test_stage_tuning.py`
- `test_stage_tuning_runtime.py`

## Search space policy

Search space должен описывать только параметры, которые действительно меняют модельную гипотезу.

Не добавлять в search space:

- `device`
- `epochs`
- `batch_size`
- `learning_rate`
- progress/verbosity policy

Если параметр нужен для ускоренного benchmark example, его можно передать в `ModelSpec.params`, но это не означает, что он должен тюниться.

## Diagnostics policy

Каждая новая forecasting-модель должна отдавать:

- `model_family`;
- stage-level diagnostics;
- fit diagnostics;
- prediction diagnostics, если они есть;
- stage tuning hooks, если модель участвует в tuning.

---

## Источник: `docs/release_summary/forecasting_prerelease_270426/4. Обзор этапов процесса прогнозирования в новой архитектурной реализации.md`

# Forecasting Runtime API Reference

## Назначение

Этот документ фиксирует текущее состояние forecasting runtime после рефакторинга ветки. Это не roadmap, а справочник по тем публичным контрактам, через которые разработчик должен подключать новые модели, tuning и benchmark-инструменты.

Основные entrypoints:

- [`forecasting_runtime.py`](../../../fedot_ind/core/models/ts_forecasting/forecasting_runtime.py)
- [`forecast_tuning/stage_tuning.py`](../../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning.py)
- [`forecast_tuning/stage_tuning_execution.py`](../../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning_execution.py)
- [`forecast_tuning/stage_tuning_runtime.py`](../../../fedot_ind/core/models/ts_forecasting/forecast_tuning/stage_tuning_runtime.py)
- [`progress_policy.py`](../../../fedot_ind/core/models/ts_forecasting/progress_policy.py)
- [`benchmark/industrial/verbosity.py`](../../../benchmark/industrial/verbosity.py)

## Runtime contracts

### `ForecastTensorBatch`

Канонический внутренний контейнер forecasting runtime. Он нужен, чтобы не протаскивать по моделям сырой `InputData`, `np.ndarray` и служебные dict-структуры.

Содержит:

- `history`: исторические значения ряда в tensor-формате;
- `target`: целевые значения, если они доступны;
- `forecast_horizon`: горизонт прогноза;
- `idx`: индексы наблюдений;
- `metadata`: служебный контекст;
- `device`: выбранное устройство исполнения.

Минимальный путь использования:

```python
from fedot_ind.core.models.ts_forecasting.forecasting_runtime import (
    TensorDevicePolicy,
    series_to_forecast_tensor_batch,
)

batch = series_to_forecast_tensor_batch(
    series,
    forecast_horizon=14,
    device_policy=TensorDevicePolicy(device="auto"),
    metadata={"model_name": "lagged_ridge_forecaster"},
)
```

### `ForecastingSplitSpec`

Описание временного разбиения для tuning/evaluation. Ветка отказалась от одного хвостового holdout как дефолтного способа оценки stage tuning.

Поддерживаемые режимы:

- `time_series_split`
- `expanding_window`
- `rolling_window`
- `holdout` как compatibility fallback

Ключевые параметры:

- `validation_horizon`
- `n_splits`
- `gap`
- `max_train_size`
- `initial_window`
- `step_length`

Правило ветки: если возможно, runtime стремится построить не меньше 10 фолдов; если ряд короткий, используется максимально возможное число, но не меньше 2.

## Stage tuning contracts

### Stage plan

`build_forecasting_stage_tuning_plan(...)` описывает, какие параметры относятся к каким стадиям модели.

Стадии:

- `trajectory_transform`
- `decomposition_rank`
- `forecast_head`
- `ensemble`

Пример:

```python
from fedot_ind.core.models.ts_forecasting.forecast_tuning.stage_tuning import (
    build_forecasting_stage_tuning_plan,
)

plan = build_forecasting_stage_tuning_plan(
    "havok_forecaster",
    params={"window_size": 32, "head_policy": "mlp"},
)
```

### Search spaces

`build_forecasting_stage_search_spaces(...)` возвращает search-space, сгруппированный по стадиям. Runtime-параметры вроде `device`, `epochs`, `batch_size`, `learning_rate` не должны быть частью search space для neural heads: ими управляют runtime defaults, scheduler и early stopping.

### Execution

`run_sequential_stage_tuning(...)` выполняется через `SequentialStageTuningRunner`. Runner:

- идёт по стадиям в стабильном порядке;
- строит кандидатов из search space;
- вызывает objective;
- сохраняет history по стадиям;
- возвращает лучшие параметры и отчёт по кандидатам.

### Runtime bridge

`run_forecasting_stage_tuning_on_series(...)` связывает stage tuning с реальной временной серией. Он:

- строит `ForecastTensorBatch`;
- применяет `ForecastingSplitSpec`;
- оценивает baseline;
- запускает sequential tuning;
- оценивает tuned-вариант;
- возвращает baseline vs tuned report.

## Progress и verbosity

Progress policy живёт в forecasting runtime и управляет `tqdm`-индикаторами для MLP head и stage tuning.

Verbosity policy живёт в `benchmark/industrial` и управляет размером metadata/artifact payload:

- `compact`: режет тяжёлые fold/candidate payload;
- `standard`: сохраняет рабочий набор диагностики;
- `debug`: добавляет runner context и подробные отчёты.

## Incremental persistence и resume

`benchmark/industrial` сохраняет item-level checkpoints после каждой пары `model + series`. Это защищает длинные M4-прогоны от потери уже посчитанных результатов.

Ключевой контракт:

- `RunSpec.resume_enabled=True`
- `RunSpec.resume_run_id="<existing_run_id>"`

При resume runner:

- загружает `progress/items/*.json`;
- восстанавливает records в память;
- пропускает уже посчитанные item-ы;
- продолжает progress/status counters.

## Result visualization module

[`result_visualization.py`](../../../benchmark/industrial/result_visualization.py) читает item-level checkpoints
из `progress/items` и строит отладочный отчёт.

Поддерживает:

- history + forecast plot с zoom на forecast zone;
- fold diagnostics;
- per-series relative gain;
- aggregate `baseline vs tuned` scatter;
- regime diagnostics fallback из `train_values`;
- HTML summary с gallery history-графиков.

Минимальный запуск:

```powershell
python benchmark\v2\examples\benchmark\visualize_m4_lagged_results_240426.py --series-ids D1 --plot-formats png
```

Чтобы отрисовать все доступные ряды:

```powershell
python benchmark\v2\examples\benchmark\visualize_m4_lagged_results_240426.py --max-series-plots all --plot-formats png
```

## Проверки

Минимальный набор перед изменениями runtime contracts:

- `tests/unit/core/models/test_forecasting_runtime.py`
- `tests/unit/core/models/test_stage_tuning.py`
- `tests/unit/core/models/test_stage_tuning_runtime.py`
- `tests/unit/models/test_benchmark_industrial.py`
- `tests/unit/models/test_benchmark_industrial_result_visualization.py`

---

## Источник: `docs/release_summary/forecasting_prerelease_270426/5.Модуль бенчмаркинга для валидации моделей прогнозирования.md`

# Benchmark/V2 Forecasting Guide

## Назначение

Этот документ объясняет, как устроен forecasting path в `benchmark/industrial`: от `BenchmarkSuiteConfig` до item-level checkpoints, analytics и visualizer-а.

Главные файлы:

- [`core.py`](../../../benchmark/industrial/core.py)
- [`forecasting.py`](../../../benchmark/industrial/forecasting.py)
- [`incremental_persistence.py`](../../../benchmark/industrial/incremental_persistence.py)
- [`analytics.py`](../../../benchmark/industrial/analytics.py)
- [`result_visualization.py`](../../../benchmark/industrial/result_visualization.py)

## Основной запуск

Публичный entrypoint:

```python
from benchmark.industrial import run_forecasting_benchmark_suite

result = run_forecasting_benchmark_suite(config)
```

Внутри forecasting path выполняет `ForecastingSuiteRunner`.

Runner отвечает за:

- загрузку dataset specs;
- построение model adapters;
- итерацию по моделям и рядам;
- baseline forecast;
- расчёт метрик;
- post-fit stage tuning comparison;
- item-level persistence;
- resume mode;
- сбор итогового `ForecastingBenchmarkResult`.

## `ForecastingSuiteRunner`

`ForecastingSuiteRunner` должен оставаться orchestration shell. Детали вынесены в coordinator-объекты:

- запись predictions/metrics;
- post-fit tuning comparison;
- incremental persistence;
- progress/verbosity policy.

Если в runner снова начинает расти процедурная логика, её лучше выносить в отдельный coordinator или pure helper.

## Model adapter lifecycle

Стандартный путь:

1. `ModelSpec`
2. `build_model_adapter(...)`
3. `model.fit(train_values, horizon)`
4. `model.forecast(horizon)`
5. `metadata = model.get_diagnostics()`
6. metrics + artifacts

Важно: adapter constructor должен принимать только свои параметры. Служебные поля вроде `progress_policy`, `stage_tuning_runtime`, `verbosity_policy` должны фильтроваться или обрабатываться явно.

## Post-fit tuning comparison

После baseline fit/evaluation runner запускает stage tuning comparison.

Результаты сохраняются в metadata:

- `stage_tuning_report`
- `stage_tuning_runtime`
- `stage_tuning_comparison`
- `stage_tuning_report_error`, если runtime недоступен

Comparison payload показывает:

- baseline metrics;
- tuned metrics;
- абсолютный gain;
- relative gain;
- best parameters;
- tuned forecast, если verbosity policy его сохраняет.

## Incremental persistence

Benchmark сохраняет результат после каждого item:

- `progress/run_context.json`
- `progress/series_records.json`
- `progress/run_progress.json`
- `progress/items/<dataset>__<subset>__<series>__<model>.json`

Это защищает длинные запуски от потери уже посчитанных рядов.

## Resume mode

Чтобы продолжить запуск:

```python
RunSpec(
    resume_enabled=True,
    resume_run_id="existing_run_id",
)
```

В resume mode runner:

- загружает item checkpoints;
- восстанавливает records;
- пропускает уже завершённые item-ы;
- продолжает progress counters.

Текущий режим не является `retry_failed_only`: он пропускает уже сохранённые item-ы целиком.

## Analytics/publication artifacts

`analytics.py` строит publication pack:

- aggregate metrics;
- regime diagnostics;
- stage diagnostics;
- stage tuning reports;
- family-level summaries;
- hybrid ensemble diagnostics;
- OKHS/HAVOK diagnostics.

Payload pruning управляется `ForecastingVerbosityPolicy`.

## Result visualizer

`result_visualization.py` работает не с итоговым `ForecastingBenchmarkResult`, а с `progress/items/*.json`. Это удобно для отладки частично завершённых запусков.

Поддерживаемые артефакты:

- `series_history_forecast`: история, forecast-zone zoom, baseline/tuned/actual;
- `series_fold_diagnostics`: fold timeline, fold forecasts, fold metrics;
- `series_relative_gain`: per-series relative gain;
- `aggregate/baseline_vs_tuned_metric_scatter`;
- `aggregate/improvement_case_summary`;
- `aggregate/regime_diagnostics`;
- `aggregate/regime_improvement_summary`;
- `aggregate/visualization_summary.html`.

Если `regime_diagnostics` отсутствуют в item JSON, visualizer пересчитывает их по `train_values`.

Пример:

```powershell
python benchmark\v2\examples\benchmark\visualize_m4_lagged_results_240426.py --series-ids D1 --plot-formats png
```

Отрисовать все доступные series:

```powershell
python benchmark\v2\examples\benchmark\visualize_m4_lagged_results_240426.py --max-series-plots all --plot-formats png
```

## Что не коммитить

Не включать в PR:

- `benchmark/industrial/examples/benchmark/results/`;
- `progress/items/*.json`;
- generated plots;
- local datasets;
- checkpoint-файлы.

Политика описана в [`forecasting_merge_artifact_policy.md`](6.Правила формирования PR и коммитов).

## Проверки

Минимум для benchmark/industrial forecasting changes:

```powershell
python -m py_compile benchmark\v2\forecasting.py benchmark\v2\analytics.py benchmark\v2\result_visualization.py
python -m pytest -q tests\unit\models\test_benchmark_industrial.py tests\unit\models\test_benchmark_industrial_result_visualization.py
```

---

## Источник: `docs/release_summary/forecasting_prerelease_270426/6.Правила формирования PR и коммитов.md`

# Политика артефактов перед вливанием forecasting-ветки

## Назначение

Этот документ фиксирует, какие файлы из текущей forecasting-ветки должны попадать в PR, а какие остаются локальными результатами экспериментов.

Главное правило: в `main` попадают код, тесты, маленькие runnable examples и документация. Результаты запусков, датасеты, checkpoint-файлы и визуализации не коммитятся.

## Что не включаем в PR

- `benchmark/results/`
- `benchmark/industrial/examples/benchmark/results/`
- `benchmark/industrial/examples/**/visualizations/`
- `results_of_experiments/`
- локальные датасеты в `data/`, `examples/data/`, `fedot_ind/data/`
- checkpoint-файлы и веса моделей: `*.pth`
- архивы: `*.zip`, `*.7z`
- тяжёлые 3D/point-cloud артефакты: `*.stl`, `*.ply`
- generated media из explainability или benchmark-прогонов: `*.gif`

## Что можно включать в PR

- исходный код новых runtime/model/benchmark модулей;
- unit-тесты и маленькие synthetic fixtures;
- runnable scripts без встроенных результатов;
- русскоязычную документацию в `docs/dev`;
- `.gitignore`, если он защищает от случайного добавления локальных артефактов.

## Проверка перед коммитом

1. Выполнить `git status --short`.
2. Убедиться, что в списке нет benchmark output, датасетов, checkpoint-файлов и архивов.
3. Если новый runnable example лежит рядом с output-папкой, добавить только `.py` script, а не `results/`.
4. Если нужно сохранить результаты эксперимента для анализа, оставить их локально или вынести во внешнее хранилище, но не включать в PR.

## Текущий контекст ветки

Ветка содержит много локально сгенерированных файлов от benchmark/debug-прогонов. Они полезны для анализа, но не являются частью publishable change-set. Поэтому `.gitignore` расширен под новые output-пути `benchmark/industrial` и типовые тяжёлые расширения.
