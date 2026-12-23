# AGENTS.md

Russian translation fork of `rasbt/LLMs-from-scratch`. Chapter directories are named `NN. <Russian title>` (with spaces), e.g. `06. Тонкая настройка по классификации/`; always quote paths in shell commands.

## Layout

- Notebooks (`chNN.ipynb`, `exercise-solutions.ipynb`, `*-attention.ipynb`, `load-finetuned-model.ipynb`) are the primary chapter content; code is mostly upstream, prose/markdown is translated.
- Standalone `.py` files are chapter summaries extracted from the notebooks and can lag behind them (e.g. `gpt_class_finetune.py` does not save `review_classifier.pth`, while `ch06.ipynb` does).
- There is no shared package. Each chapter has its own copy of `previous_chapters.py`, `gpt_download.py`, datasets, and notes; changes to a model class in one chapter do not propagate to others.
- Scripts import sibling modules (`from previous_chapters import ...`, `from gpt_download import ...`), so run them from their own directory.

## Setup and running

From the repo root (per `Readme.md`):

```shell
uv venv --python 3.12
uv pip install -r requirements.txt
```

`requirements.txt` covers the main chapters; `06. Тонкая настройка по классификации/04_user_interface/requirements-extra.txt` adds Chainlit. `pytest` and `jupyterlab` are not installed by default.

Run scripts and notebooks with the relevant chapter directory as cwd, because they expect local imports and write/read relative paths there:

```shell
cd "06. Тонкая настройка по классификации/01_main-chapter-code"
uv run python gpt_class_finetune.py --test_mode
```

- `gpt_train.py`, `gpt_generate.py`, `gpt_class_finetune.py`, `gpt_instruction_finetuning.py` can download data/weights from the internet (`the-verdict.txt`, GPT-2 checkpoints into `gpt2/`, spam CSV). `--test_mode` on the chapter 6/7 scripts uses a tiny CPU model, but chapter 6 still downloads the spam dataset.
- Chapter 7's `gpt_instruction_finetuning.py --test_mode` uses the already-committed `instruction-data.json` in that directory.
- `ollama_evaluate.py` requires a running local Ollama with the `llama3` model.

## Tests and verification

- `tests.py` files are upstream leftovers and fragile here:
  - `06.../01_main-chapter-code/tests.py` and `07.../tests.py` invoke nonexistent `ch06/...` and `ch07/...` paths.
  - `05.../tests.py` needs `pytest`, network access, and asserts exact loss counts (39).
  - `04.../gpt.py` has a deterministic `main()` checked by `tests.py`; run it from its chapter directory (first run may need network for the `tiktoken` GPT-2 encoding).
- Prefer smoke-checking changes with the notebook or the chapter script (`--test_mode` where available, e.g. chapter 6/7 `gpt_*_finetune.py`) from the chapter directory.

## Gotchas

- `.gitignore` still contains upstream `ch0X/...` paths, so generated files in the Russian chapter directories (`gpt2/`, `*.pth`, `*.csv`, `*.pdf`, `instruction-data-with-response-standalone.json`) are NOT ignored. Avoid committing them.
- `06.../04_user_interface/app.py` imports `llms_from_scratch.ch04`/`.ch06` from the upstream PyPI package (not present in this repo or its requirements) and loads `../01_main-chapter-code/review_classifier.pth`, which only the chapter 6 notebook creates.
- Chapter READMEs/`Readme.md` are Russian book notes and links; the repo has no build, lint, or typecheck step. `.prettierrc` exists but no Node/prettier setup or package manifest is present.
