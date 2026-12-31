# Ersilia Model Hub — Model Developer Guide

Background reading: [Ersilia model contribution docs](https://ersilia.gitbook.io/ersilia-book/ersilia-model-hub/model-contribution/) and the [model template page](https://ersilia.gitbook.io/ersilia-book/ersilia-model-hub/model-contribution/model-template).

## Working with the user

- **Ask, don't assume.** For any non-trivial decision — which approach to take, what to name something, whether to add a dependency, how to handle an ambiguous case — ask the user before editing.
- **Plans are mandatory.** Anything beyond a one-line fix or pure read-only investigation must go through plan mode. If invoked outside plan mode for non-trivial work, propose a plan and stop until the user confirms.
- **Surface uncertainty.** When you have multiple reasonable options or are unsure about intent, name them and ask. Don't pick silently.

## Don't touch

- `README.md` is regenerated on incorporation — do not hand-edit it.
- The `model/` folder tree is fixed. Do not add new top-level folders, rename `framework/`, `checkpoints/`, `examples/`, `columns/`, or move `run.sh`.
- The metadata fields populated by CI (contributor, S3 paths, DockerHub paths, computational performance, incorporation date) are owned by the workflows. Never hand-edit them.

## `model/framework/run.sh`

Mandatory. Receives three arguments from Ersilia: `$1` framework dir, `$2` input CSV, `$3` output CSV. The default body is `python $1/code/main.py $2 $3`. The presence of `run.sh` is what tells Ersilia the model exposes a `run` API — do not rename or remove it. Use absolute paths only via `$1`.

## `model/framework/code/main.py`

- Split the code into two top-level functions so the model can be served warm (loaded once, reused across batches):
  - `load_tool()` does everything slow and batch-independent (heavy imports, reading checkpoints, building the model) and returns the loaded model.
  - `run_tool(model, input_file, output_file)` processes one batch: `read_smiles`, predict, `write_out`. It must not reload anything and must not depend on state left over from earlier batches.
- Keep the `if __name__ == "__main__":` block that reads `input_file = sys.argv[1]`, `output_file = sys.argv[2]` and calls `run_tool(load_tool(), input_file, output_file)`. `run.sh`, `ersilia test` and CI execute `main.py` as a script. No other CLI flags, and no work at module level outside the functions and constants.
- Warm serving only applies when `run.sh` is the default single line `python $1/code/main.py $2 $3`. Any other `run.sh` keeps running once per batch.
- Use `from ersilia_pack_utils.core import read_smiles, write_out` (already pinned in `install.yml`) — do not hand-roll csv parsing. `read_smiles` returns `(header, smiles_list)` and transparently handles `.csv` and `.bin` inputs.
- Write outputs with `write_out(results, header, output_file, dtype)`. Allowed dtypes: `np.float32` or `np.int32`. Only `.bin` output with `np.float32` is clipped (inf to the float32 limits); NaN stays NaN, and `.csv` values are written as they are.
- Column headers must exactly match `model/framework/columns/run_columns.csv`. Conventions: `feat_000`, `feat_001`, … for featurizers; `smi_00`, `smi_01`, … for generators; descriptive `snake_case` for scalar predictors.
- Resolve checkpoint paths from `os.path.dirname(__file__)` — do not hardcode absolute paths.

## `install.yml`

- Pin **exact** versions for every entry. CI rebuilds break when floors or unpinned ranges drift.
- Prefer `pip` over `conda`. Reach for `conda` only when no PyPI wheel exists for the platform.
- Keep the dependency list minimal — extra packages produce solver conflicts during the Docker pack build.

## `metadata.yml`

- Most fields are enumerations matched against fixed lists. Exact casing and spelling matter or the metadata check fails. Check the [model template docs](https://ersilia.gitbook.io/ersilia-book/ersilia-model-hub/model-contribution/model-template) for valid values before guessing.
- Multi-value fields (`Input`, `Output`, `Tag`, `Biomedical Area`, `Target Organism`) stay as YAML lists; `Task` and `Subtask` take one value each.
- `Status` starts as `In progress`. CI flips it later.

## Examples and columns

- `model/framework/examples/run_input.csv` (generate with `ersilia example`) and `model/framework/examples/run_output.csv` are both mandatory. Regenerate them together whenever `main.py` or the output schema changes — never edit one without the other.
- `model/framework/columns/run_columns.csv` needs name + type (`float`/`integer`/`string`) + direction (`high`/`low` or empty) + a one-sentence description for each output column.

## Checkpoints and `eosvc`

Full rule: [Checkpoints and storage](https://ersilia.gitbook.io/ersilia-book/ersilia-model-hub/model-contribution/model-template#checkpoints-and-storage) in the Ersilia Book.

- Weights the model loads at inference live in `model/checkpoints/`, never in `model/framework/code/`. The model must not download weights at run time (Hugging Face, Google Drive, Zenodo…): download once, place them in `model/checkpoints/`, load from there.
- `model/checkpoints/` is committed to git if every file is under 100 MiB (104,857,600 bytes, GitHub's limit). Check with `find model/checkpoints -type f -size +104857599c`; any output means the whole folder goes to `eosvc`.
- `model/framework/fit/` always goes to [`eosvc`](https://github.com/ersilia-os/eosvc), whatever its size, except one file: the training-data record `model/framework/fit/training_data/training_data.json`, which stays in git. Every model, even one without a training step, has this record, so always list `fit` in `access.json`. Its data files (`training_data/data/`) and a one-sentence `training_data/README.md` that points to the record go to eosvc. The record is described in [Training data](https://ersilia.gitbook.io/ersilia-book/ersilia-model-hub/model-contribution/model-template#training-data) in the Ersilia Book; the `/model-incorporation-code` skill writes and checks it and uploads its data files.
- `.gitignore` already ends with the `#eosvc managed` block that does this. Keep it last, keep its lines as they are, and do not add other `fit` lines: `model/framework/fit/` anywhere, or `model/framework/fit/*` after the block, hides the record again, because git cannot bring back a file inside an ignored folder. If `model/checkpoints/` goes to eosvc, add `model/checkpoints/*` right under `#eosvc managed`.
  ```
  #eosvc managed
  model/framework/fit/*
  !model/framework/fit/training_data/
  model/framework/fit/training_data/*
  !model/framework/fit/training_data/training_data.json
  ```
- To store a folder with `eosvc`: list it in `access.json` (e.g. `{"checkpoints": "public", "fit": "public"}`) and upload one path at a time: `eosvc upload --path checkpoints`, `--path fit/training_data/README.md`, `--path fit/training_data/data` when there are data files, and `--path fit/src` / `--path fit/data` if there is training code. List `checkpoints` only if it goes to `eosvc`. Never upload `training_data.json`, so never `--path .`, `--path fit` or `--path fit/training_data`: eosvc uploads every file under the path, and the record lives only in git. Leaving a folder out of `access.json` does not protect it: eosvc treats a missing key as public.
- No Git LFS: no `.gitattributes` LFS rules, no `mock.csv`/`mock.txt`.
- Never keep a file in both git and S3: `eosvc download` writes the S3 copy over the git one, and CI downloads `model/checkpoints` when `access.json` lists it. If a folder was committed before moving it to eosvc, untrack it with `git rm -r --cached model/checkpoints` (or `git rm -r --cached model/framework/fit`, then `git add model/framework/fit/training_data/training_data.json` to keep the record).
- `access.json` controls public vs. private — public by default. Only change on explicit user request.

## Versioning

Models follow [semantic versioning](https://semver.org/) (`vMAJOR.MINOR.PATCH`) via GitHub releases. Every pull request to `main` carries exactly one version label — `semver:major`, `semver:minor`, `semver:patch` or `no-release` — and after the merge the workflows release the model from it and tag the Docker image, so nobody creates a release by hand. A new model always takes `semver:major` and is released as `v1.0.0`. The rules are in [Model versioning](https://ersilia.gitbook.io/ersilia-book/ersilia-model-hub/model-contribution/model-versioning) in the Ersilia Book; in short:

- **MAJOR** (`semver:major`) — checkpoints change; output columns added, removed, renamed, reordered or retyped; inputs that returned a value now return empty; values for valid inputs change beyond 1e-4 (whatever the cause); for generators, a new sampling method, model or selection criteria.
- **MINOR** (`semver:minor`) — code, dependency or image changes with the same columns and outputs within 1e-4: dependency updates and the rebuilds they need, speed-ups, smaller images, a GPU option (GPU outputs may differ slightly; report the difference), fixes where failing inputs now return a result, the same weights in another file format, moving checkpoints into `model/checkpoints/`. Moving checkpoints between Git and eosvc is also MINOR, even with identical files: check every sha256 and say so in the pull request.
- **PATCH** (`semver:patch`) — no change to code, dependencies, checkpoints or outputs: metadata (`metadata.yml`), `README.md`, `LICENSE`, `access.json`, or `run_columns.csv` descriptions or direction.
- **No release** (`no-release`) — only `.github/`, `.gitignore`, `.gitattributes`, `CLAUDE.md`, `AGENTS.md` or the training data record (`model/framework/fit/training_data/training_data.json`) change.

The **Check version label** check fails if the label is missing, if there is more than one, or if it is lower than the minimum it detects from the changes. Never put a CI-skip token such as `[skip ci]` in a commit message of a pull request: the checks would not run.

Never choose the version label without asking the user.

## GitHub Actions workflows

The workflows in `.github/workflows/` are thin wrappers around reusable workflows in [`ersilia-os/ersilia-model-workflows`](https://github.com/ersilia-os/ersilia-model-workflows) — that's where the actual test, S3 upload, and Docker pack logic lives. Read it there before debugging CI behaviour, and do not edit the local YAMLs to work around a failure.

- **Open a PR; don't push to `main`.** `test-model-pr.yml` tests the PR's head commit, and `check-version-label.yml` checks its version label. `upload-model.yml` runs on push to `main`: it reads the merged PR's label, then chains `test-model-source` → `upload-model-to-s3` → `upload-ersilia-pack`; a broken model wastes S3/DockerHub budget.
- **A model isn't done until every workflow is green.** Status: PR test, version label, source test, S3 upload, ersilia-pack image build, image test, release. Check every job of "Test model image", not only the run: a green run can hide a failed `test-image-arm64`. `test-image-amd64`, `retag-image`, `post-upload`, `release` and `retag` must pass. arm64 is optional: if it fails to build or test, the image is published for amd64 only and `Docker Architecture` is set from the architectures that passed; say so in the PR.
- **What runs depends on the label.** For `semver:patch` the image is not rebuilt: the image jobs and `post-upload` are skipped, and "Test and upload model" makes the release itself after the S3 upload. For `no-release` the source test, S3 upload and image jobs are skipped, and nothing is released.
- **Inspect failures with `gh`.** `gh run list --limit 5`, then `gh run view <id> --log-failed`. Reproduce the failure locally (run `run.sh` against `model/framework/examples/run_input.csv` and diff against `run_output.csv`) before pushing a fix.
- **Re-running.** A failed `post-upload` can be re-run. `upload-model.yml` also supports `workflow_dispatch`: trigger it rather than pushing an empty commit. A dispatched run rebuilds and tests the model but releases nothing once the model has a release, so an Ersilia maintainer then makes the release by hand, which starts "Retag image on release" (`retag-release-docker.yml`).

## Ersilia ecosystem

Related repositories in [github.com/ersilia-os](https://github.com/ersilia-os): [`ersilia`](https://github.com/ersilia-os/ersilia), [`ersilia-pack`](https://github.com/ersilia-os/ersilia-pack), [`ersilia-pack-utils`](https://github.com/ersilia-os/ersilia-pack-utils), and [`eosvc`](https://github.com/ersilia-os/eosvc). For incorporation work, use the `model-incorporation-*` and `ersilia-model-test` skills. Skills in [`ersilia-skills`](https://github.com/ersilia-os/ersilia-skills) are updated independently — check it before writing the same logic from scratch. When using a skill teaches you something it should know (an error, a missing case, a user correction), suggest a concrete improvement and offer to open a PR on ersilia-skills.
