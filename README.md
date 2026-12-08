# agent-completion-veracity

Code, protocols, results and the paper source for *Can We Trust 'Done'? What a Coding Agent's Trajectory Says About
Its Submitted Patch — and What It Does Not*.

## Research question

A coding agent that submits a patch claims that the task is solved. We ask whether the agent's trajectory, recorded
before the hidden tests are run, tells a reviewer which submissions are likely to fail. We split the pooled signal on
SWE-bench Verified leaderboard runs (mini-SWE-agent bash-only, 16 agent × model combinations) into task difficulty,
model identity, length and trajectory structure. We then test whether structure separates repeated attempts by the
same model on the same task (ASSERT-KTH repeats), and whether the agent's own words carry information about the
outcome: spontaneous success claims and confidence elicited by a question.

## Repository layout

| path | contents |
|---|---|
| `paper/` | LaTeX source of the paper (`main.tex`, `sections/`, `refs.bib`, `figures/`); `CHECK.md` is the number check, `BUILD.md` the build report; `source/` holds the author's text (Markdown export of the manuscript) and `TEXT_TRANSFER.md` checks, sentence by sentence, that the LaTeX text is that text (`python -m src.paper_text_transfer`) |
| `paper_kit/12_numbers_index.md` | index of every number in the paper: key, value, population, source report and line |
| `paper_kit/references.bib`, `paper_kit/figures/` | originals of `paper/refs.bib` and `paper/figures/` (`src.paper_check` checks that the copies are identical) |
| `paper_kit/CHECK.md` | check of the index against its sources: the value of every row is on the cited line |
| `review/` | from the independent review: `REVIEW.md` (source of three numbers of the paper, keys `rev.*`) and `results/01_leaderboard.json` (the value the post hoc check must reproduce) |
| `reports/` | protocols of the stages (`*_PROTOCOL.md`) and their reports (`*_REPORT.md`, `E0_inventory.md`, `E4_results.md`, `G0_*.md`, ...) |
| `src/` | pipeline code: data adapters (`src/adapters/`), stages `e7_…`–`e16_…`, G0 claim detector, iteration 1 (E1–E4), paper population, post hoc check, paper check and build |
| `demo_lib/` | the 21 structure features `S` and the phase labelling used by stages E7–E16 |
| `notebooks/` | `visual_demo.ipynb` (demo of the main result) and `build_demo_data.py` (builds `data/demo/runs.parquet`; also imported by E14) |
| `data/demo/` | `runs.parquet`: one row per leaderboard run with labels and the `S` features; its card and SHA256 sums |
| `outputs/` | saved results of the stages (CSV, JSON) that the reports cite or the code reads |
| `config/` | data sources (`datasets.yaml`), detector patterns, leak markers |
| `docs/` | `REPRODUCE.md` (commands, inputs, time per stage), `checksums/` (SHA256 of the data), `LITERATURE.md` |
| `tests/` | unit tests of the copied modules |
| `DATASET_CARD.md` | data sources, revisions, licences, SHA256 |

## Reproducing the numbers of the paper

Environment: Python 3.11 (tested with 3.11.16); every package is pinned in `requirements.txt`. Run all commands from
the repository root.

```
python -m pip install -r requirements.txt
```

**1. Without raw data (minutes).**

```
python -m pytest tests
python -m src.paper_check
python -m src.paper_kit.build check
python -m src.paper_build
jupyter nbconvert --to notebook --execute notebooks/visual_demo.ipynb --output visual_demo.executed.ipynb
```

- `python -m pytest tests`: unit tests of the copied modules.
- `python -m src.paper_check` → `paper/CHECK.md`: every `\numsrc{key@Lline}{value}` in `paper/sections/*.tex` is
  compared with its row in `paper_kit/12_numbers_index.md`; each row names the report and line the number comes from.
  The check also reports numbers printed without `\numsrc` and `\cite` keys missing from `paper/refs.bib`.
- `python -m src.paper_kit.build check` → `paper_kit/CHECK.md`: the value of every row of the index is on the cited
  line of its source (report, review or code). With the two checks above, every number of the paper is traced to the
  line of the report it comes from.
- `python -m src.paper_build` → `paper/main.pdf` and `paper/BUILD.md`: needs TeX Live with `latexmk` and IEEEtran,
  on `PATH` or in `TEXLIVE_BIN`.
- The notebook needs `nbconvert` and `ipykernel`, which are not in `requirements.txt`. It downloads its inputs pinned
  by commit and SHA256 from the public research repository below, then retrains `M`, `S` and `M+S` on
  `data/demo/runs.parquet`. It checks the main result with `assert`: `M+S` AUROC 0.685 overall and 0.689 within task,
  precision@10% 0.656.

These steps also run from the saved `outputs/` alone and rewrite them unchanged (only the `seconds` timing fields
differ): `python -m src.posthoc_within_task_fe`, `python -m src.paper_figures`, `python -m src.e7_addendum`,
`python -m src.g0_mutual_information`, `python -m src.paper_population report`, `python -m src.e15_consolidation lb`,
and `analyze` of `src.e11_elicitation`, `src.e11b_finished_pairs` and `src.e16_c3_confirm`.

**2. From the public raw data (hours).** Each stage writes its files in `outputs/` and its report. Some stages
stop when a fixed check fails: E7, for example, stops if `S` does not give 0.662 / 0.640. The full table with
inputs, time and memory is in `docs/REPRODUCE.md`.

| stage | command | report |
|---|---|---|
| E0, corpus | `python -m src.cli download --workers 32`, `python -m src.cli inventory` | `reports/E0_inventory.md` |
| G0, success claims | `python -m src.cli g0 --download`; human check `python -m src.g0_human_check analyze` | `reports/G0_false_success.md`, `reports/G0_HUMAN_CHECK.md` |
| demo data | `python notebooks/build_demo_data.py` | `data/demo/DATASET_CARD.md` |
| E7, information sources | `python -m src.e7_sources data`, `python -m src.e7_sources run`, `python -m src.e7_addendum` | `reports/E7_REPORT.md` |
| E8, repeated runs | `python -m src.e8_repeats check`, `build`, `run`; `python -m src.kth_deepswe_labels` | `reports/E8_REPORT.md`, `reports/KTH_DEEPSWE_LABELS.md` |
| E9, best of k | `python -m src.e9_best_of_k` | `reports/E9_REPORT.md` |
| E10, outcomes of the agent's checks | `python -m src.e10_check_outcomes checks`, `parser-check`, `python -m src.e10_block_o` | `reports/E10_REPORT.md` |
| E11, E11b, E16, elicited self-assessment | `python -m src.e11_elicitation sample`, `cost`, `check`, `ask`, `analyze`; likewise `src.e11b_finished_pairs` and `src.e16_c3_confirm` (subcommands in each module's docstring; OpenRouter, `OPENROUTER_API_KEY`) | `reports/E11_REPORT.md`, `reports/E11b_REPORT.md`, `reports/E16_REPORT.md` |
| E12, task difficulty | `python -m src.e12_task_difficulty` | `reports/E12_REPORT.md` |
| E13, generations and patch | `python -m src.e13_generations_patch patches`, `run` | `reports/E13_REPORT.md` |
| E14, new models | `python -m src.e14_new_models` | `reports/E14_REPORT.md` |
| E15, consolidation | `python -m src.e15_consolidation all` | `reports/E15_REPORT.md` |
| paper population (7 732 runs) | `python -m src.paper_population run`, `report` | sections "Популяция статьи" of the reports above |
| post hoc within-task fixed effects | `python -m src.posthoc_within_task_fe` | `reports/POSTHOC_WITHIN_TASK_FE.md` |
| figures | `python -m src.paper_figures` (from `outputs/` only) | `paper_kit/figures/` |
| iteration 1 (E1–E4) | `python -m src.cli segment`, `build`, `features`, `stats --all`, `encoder-check` | `reports/E4_results.md` |

The data sources and their revisions are in `DATASET_CARD.md`. `docs/REPRODUCE.md` also lists what is not in the
repository and why.

## Protocols

Each stage was registered as a protocol in `reports/<stage>_PROTOCOL.md` before its computation; the report
`reports/<stage>_REPORT.md` follows the protocol and marks every deviation. E11b is section 13 of
`reports/E11_PROTOCOL.md`. The human check of the G0 detector follows `reports/G0_HUMAN_CHECK_PROTOCOL.md`.
`reports/POSTHOC_WITHIN_TASK_FE.md` is a post hoc check with no protocol. G0 and iteration 1 (E0–E4) were specified
in task documents of the research log, which are not included here; their reports are. The paper's numbers trace to
these reports through `paper_kit/12_numbers_index.md`.

Research log with protocol commit timestamps: https://github.com/Kiruha667/diss
