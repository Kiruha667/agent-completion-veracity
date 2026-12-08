# Воспроизведение

Окружение:
- Python 3.11 (проверено на 3.11.16), версии всех пакетов закреплены в `requirements.txt` (86 пакетов, все через `==`);
- установка: `uv pip install -r requirements.txt --index-strategy unsafe-best-match` или
  `pip install -r requirements.txt`;
- CPU достаточно, GPU нужен только для эмбеддингов E1 (их считали на Kaggle);
- все команды выполняются из корня репозитория;
- источники, ревизии и SHA256 данных — в `DATASET_CARD.md`.

**Время** указано по `outputs/*_summary.json` или по журналам прогонов. **Память** почти нигде не измерялась — это
отмечено в таблице.

## 0. Проверка статьи и главный результат без сырых данных

1. `python -m src.paper_check` → `paper/CHECK.md`: каждое `\numsrc` в `paper/sections/*.tex` сверяется с
   `paper_kit/12_numbers_index.md` (в строке индекса — отчёт и строка, откуда число); числа без `\numsrc`, ключи
   `\cite`, копии `refs.bib` и `figures/`. Устаревшие номера строк индекса в `\numsrc` заменяются на месте
   (`--no-fix` — только отчёт). `python -m src.paper_kit.build check` → `paper_kit/CHECK.md`: значение каждой строки
   индекса стоит на указанной строке источника (отчёта, рецензии или кода), 264 из 264.
2. `python -m src.paper_build` → `paper/main.pdf` (в git не добавляется) и `paper/BUILD.md`; нужен TeX Live с
   `latexmk` и IEEEtran (на `PATH` или в `TEXLIVE_BIN`).
3. `notebooks/visual_demo.ipynb`: локально — `jupyter nbconvert --to notebook --execute notebooks/visual_demo.ipynb
   --output visual_demo.executed.ipynb` (нужны `nbconvert` и `ipykernel`, их нет в `requirements.txt`), около 1–2
   минут. Ноутбук скачивает входные файлы по прямым ссылкам на публичный исследовательский репозиторий, привязанным к
   одному коммиту, и сверяет SHA256 каждого: `data/demo/runs.parquet`, `demo_lib/`, `outputs/e8_metrics.csv`,
   `outputs/e8_summary.json` (они же есть здесь) и четыре файла собственного корпуса (`own_data/`, в этот репозиторий
   не входят). Переменная `VISUAL_DEMO_BASE_URL` задаёт другой источник тех же файлов. Числа сверяются через
   `assert`: `M` 0.593 / 0.742, `M+S` 0.685 / 0.689 (общий / внутри задачи), precision@10% `M+S` 0.656, 1 987 пар
   близких по силе моделей.
4. Полный путь E7 — `python -m src.e7_sources data`, затем `python -m src.e7_sources run`. Нужен
   `data/interim/swebench_bashonly/trajectories.jsonl.gz` (180 МБ; в репозитории нет, раздел 2): из него берутся тексты
   для блоков A и R. При запуске код останавливается, если `S` не даёт 0.662 / 0.640.
5. Только по сохранённым `outputs/`, без сырых данных, работают и переписывают свои выходы без изменений (кроме полей
   времени `seconds`): `python -m src.posthoc_within_task_fe`, `python -m src.paper_figures`,
   `python -m src.e7_addendum`, `python -m src.g0_mutual_information`, `python -m src.paper_population report`,
   `python -m src.e15_consolidation lb`, `analyze` у `src.e11_elicitation`, `src.e11b_finished_pairs` и
   `src.e16_c3_confirm`, `python -m src.e16_c3_confirm extra`. Остальным командам нужны `data/raw/` или
   `data/interim/` (раздел 2).

## 1. Команды по этапам

| этап | команда | входные данные | откуда | время | память | API-ключи |
|---|---|---|---|---|---|---|
| E0 (корпус) | `python -m src.cli download --workers 32`, затем `python -m src.cli inventory`; или на Kaggle: `python -m src.kaggle_job push --stage e0 --user <kaggle_user>` → `status` → `pull` | бакет bash-only, 16 прогонов D2, ≈ 7.5 ГиБ | `s3://swe-bench-submissions` (публичный) | часы; разбирали на Kaggle | не измерялась | нет; для Kaggle — учётные данные Kaggle CLI |
| E1–E4 (итерация 1, хаотичность) | `python -m src.cli segment`, `build --seg …` (GPU, Kaggle: `kaggle_job --stage e1`), `features` (Kaggle `e3`), `stats --all`, `encoder-check`; вход `stats` — `outputs/features.csv`, в репозитории он сжат: `outputs/features.csv.gz` | `trajectories.jsonl.gz`, эмбеддинги | E0 | часы, GPU | не измерялась | нет |
| G0 (самоотчёт) | `python -m src.cli g0 --download`; на Kaggle `python -m src.g0_false_success push\|status\|pull --user <u>` | сырые `traj.json`, все 7 975 | бакет | на Kaggle | не измерялась | нет |
| демо-данные | `python notebooks/build_demo_data.py` (признаки `S` — `demo_lib`, сверка с `src.e5_claims.process_record`) | `trajectories.jsonl.gz`, `outputs/g0_final_messages.csv` | E0, G0 | — | — | нет |
| демо-ноутбук | `notebooks/visual_demo.ipynb` (раздел 0) | `data/demo/runs.parquet`, `outputs/e8_*`, `demo_lib/`, четыре файла `own_data/` | публичный исследовательский репозиторий, закреплённый коммит | 1–2 мин | — | нет |
| E7 | `python -m src.e7_sources data`, затем `run`; дополнение `python -m src.e7_addendum` | `runs.parquet`, `trajectories.jsonl.gz`, SWE-bench Verified (`instance_id`, `repo`, `problem_statement`) | HF `princeton-nlp/SWE-bench_Verified@c104f84` | — (блок R — TF-IDF всех рассуждений, самый тяжёлый) | не измерялась | нет |
| E8 | `python -m src.e8_repeats check`, `build`, `run` (с 12.11.2026 анализ — две настройки; прежний расчёт с DeepSWE-Preview — `KTH_WITH_DEEPSWE=1`, выходы в `outputs/kth_with_deepswe/`; доказательства по меткам — `python -m src.kth_deepswe_labels`) | повторы ASSERT-KTH, 1.9 ГБ | HF `ASSERT-KTH/agentic-evals-artifacts@5db0c4b` | `build` ≈ 7 мин (`build_info.json`: 424 с), `run` ≈ 6 с | не измерялась | нет |
| E9 | `python -m src.e9_best_of_k` | данные E8 | — | ≈ 43 с | — | нет |
| E10 | `python -m src.e10_check_outcomes checks`, `parser-check`; затем `python -m src.e10_block_o` | `trajectories.jsonl.gz`, данные E8 | — | `e10_block_o` ≈ 3.6 мин; разбор — дольше | `data/interim/e10/commands.parquet` ≈ 157 МБ | нет |
| E11 | `python -m src.e11_elicitation sample`, `cost`, `check`, `ask`, `analyze` | KTH devstral-2512 (данные E8); токенизатор Devstral 2 только для `cost` | OpenRouter → Mistral | `ask` ≈ 50 мин, 800 запросов | — | **да**: `OPENROUTER_API_KEY`; расход $3.37 |
| E11b | `python -m src.e11b_finished_pairs sample`, `cost`, `ask`, `analyze` | как E11 | OpenRouter → Mistral | ≈ 17 мин, 244 запроса | — | **да**: `OPENROUTER_API_KEY`; расход $1.46 |
| E12 | `python -m src.e12_task_difficulty` | как E7 + all-MiniLM-L6-v2 | HF | ≈ 4 мин | — | нет |
| E13 | `python -m src.e13_generations_patch patches` (скачивает 7 864 `patch.diff`), затем `run` | как E7; `logs/<task>/patch.diff`; данные E8 | бакет | `run` ≈ 1 мин | — | нет |
| E14 | `python -m src.e14_new_models` (импортирует `notebooks/build_demo_data.py`) | `data/raw/swebench_bashonly_new/`: 4 прогона февраля 2026 (ниже) | бакет | ≈ 2.5 мин | — | нет |
| E15 | `python -m src.e15_consolidation lb`, `kth`, `variance` (или `all`) | `runs.parquet`, данные E8, `outputs/e10_features.csv.gz`, `outputs/e13_patch_features.csv.gz` | — | — | — | нет |
| E16 | `python -m src.e16_c3_confirm sample`, `cost`, `check`, `ask`, `analyze`; `extra` — описательно, вне протокола | как E11; ответы E11b | OpenRouter → Mistral | — | — | **да**: `OPENROUTER_API_KEY`; расход $8.357 |
| популяция статьи (пересчёт G0, E7, E12, E13, E14 на 7 732 прогонах без пустых патчей) | `python -m src.paper_population run` (части `g0 e7 e12 e13 e14`), затем `report` — раздел «Популяция статьи» в отчётах этих этапов | как E7, E12, E13, E14; `outputs/g0_final_messages.csv` | — | ≈ 18 мин (E7 — 16 мин) | — | нет |
| проверка после результатов: (`M+S`) − `M` внутри задачи с фиксированными эффектами задачи | `python -m src.posthoc_within_task_fe` → `outputs/posthoc_within_task_fe.json` (отчёт `reports/POSTHOC_WITHIN_TASK_FE.md` написан вручную) | `runs.parquet`, `outputs/e13_patch_features.csv.gz`, `outputs/paper_population_oof.csv.gz`; для проверки варианта c — `review/results/01_leaderboard.json` рецензии (скрипт останавливается, если вариант c не воспроизводит её число) | — | ≈ 35 с | — | нет |
| рисунки статьи | `python -m src.paper_figures` → `paper_kit/figures/`, затем копия в `paper/figures/` | только `outputs/` | — | секунды | — | нет |
| статья (`paper/`, LaTeX) | `python -m src.paper_check` → `paper/CHECK.md`; `python -m src.paper_kit.build check` → `paper_kit/CHECK.md`; `python -m src.paper_build` (`latexmk -gg -pdf`) → `paper/BUILD.md` | `paper/`, `paper_kit/12_numbers_index.md`, `paper_kit/references.bib`, `paper_kit/figures/`; для проверки индекса — источники его строк (`reports/`, `review/REVIEW.md`, `docs/LITERATURE.md`, `src/`) | — | секунды | — | нет; нужен TeX Live с `latexmk` и IEEEtran |
| G0, ручная проверка | `python -m src.g0_human_check sample` (сделано), `analyze` (после разметки автора) | `runs.parquet`, `e7_texts.parquet`, `outputs/g0_final_messages.csv` | — | секунды | — | нет |

**Скачать четыре новых прогона для E14.** Отдельного скрипта нет. Эквивалент через адаптер:

```python
from src.adapters import swebench_bashonly as sb
from src.common import RAW
cfg = dict(sb.load_cfg())
cfg["runs"] = [{"sub": s, "family": f} for s, f in [
    ("20260217_mini-v2.0.0_claude-4-5-opus-high", "anthropic"), ("20260217_mini-v2.0.0_claude-4-6-opus", "anthropic"),
    ("20260217_mini-v2.0.0_gpt-5-2-high", "openai"), ("20260219_mini-v2.0.0_gpt-5-2-codex", "openai")]]
sb.download(cfg, RAW / "swebench_bashonly_new", workers=8)
```

**Тесты.** `python -m pytest tests` (или просто `pytest`: `pytest.ini` задаёт `testpaths = tests`) — 33 теста, около 2 мин при первом запуске;
покрывают E1–E5 (сегментация, признаки, фолды, статистика, `e5_claims`), G0, E15 и проверку статьи, но не E7–E14.

**Чего нет среди команд.** Подкоманды `python -m src.cli e5`, `e6` и `smoke-mahmoud` относятся к этапам, которые не
входят в этот репозиторий (E5 — прежняя постановка, E6, проверка на векторах Mahmoud): `src/e5_claims.py` здесь
только как зависимость демо-данных и E14, модулей E6 и `mahmoud_vectors` нет. Сборка набора
`python -m src.paper_kit.build build` здесь не работает: шаблонов набора нет, в репозитории только результат сборки —
`paper_kit/12_numbers_index.md`; проверка `check` работает (раздел 0).

## 2. Чего нет в репозитории и почему

| что | объём | почему нет | где взять |
|---|---|---|---|
| сырые траектории лидерборда (`traj.json`, `report.json`) | ≈ 7.5 ГиБ | размер; источник публичный | бакет, команда E0 |
| разобранный корпус `trajectories.jsonl.gz`, `e7_texts.parquet`, сегменты | 180 + 92 МБ | размер; воспроизводится из сырых данных | E0 / E7 `data` |
| эмбеддинги E1 | гигабайты | размер; считались на Kaggle (GPU) | `python -m src.cli build` |
| повторы ASSERT-KTH | 2.0 ГБ | размер; источник публичный (CC BY 4.0) | HF, ревизия в `DATASET_CARD.md` |
| новые прогоны февраля 2026 | 637 МБ | размер | бакет, раздел 1 |
| `patch.diff` всех прогонов | 105 МБ | воспроизводится | `python -m src.e13_generations_patch patches` |
| токенизатор Devstral 2 | 17 МБ | сторонние файлы | HF `mistralai/Devstral-2-123B-Instruct-2512` |
| `outputs/features.csv` | 109 МБ | больше лимита GitHub 100 МБ | в репозитории `outputs/features.csv.gz` |
| `data/demo/steps.parquet`, `demo_lib.zip` | — | вынесены в GitHub Release исследовательского репозитория | Release `demo-data-v1`, SHA256 в `data/demo/SHA256SUMS` |
| собственный корпус (`own_data/`: прогоны glm-4.6, аудит меток `psf/requests`) | — | отдельное решение автора | исследовательский репозиторий; скрипты аудита — `own_data/audit/` там же |
| независимая рецензия (`review/`), кроме `REVIEW.md` и `results/01_leaderboard.json` | — | скрипты и остальные результаты рецензента коду артефакта не нужны; два нужных файла здесь: `REVIEW.md` — источник трёх чисел статьи (`rev.*`), `01_leaderboard.json` — эталон проверки варианта c в `posthoc_within_task_fe` | исследовательский репозиторий |
| остальной набор для статьи (`paper_kit/`, кроме индекса, `references.bib` и `figures/`) | — | рабочие материалы автора | исследовательский репозиторий |
| API-ключи (`OPENROUTER_API_KEY`) | — | секреты; только в переменных окружения | у автора |
