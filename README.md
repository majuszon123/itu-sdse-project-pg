# ITU BDS MLOPS'26 - Project (V2)

# Vial Classifier — MLOps Project (ITU BDS MLOps '26)

This project turns two Jupyter notebooks into an automated, tested and versioned ML pipeline. The model is a small CNN that classifies images of pharmaceutical vials as **clean (0)** or **defective (1)**.

The goal was not to improve the model, but to restructure the notebooks into a proper project:

- Python modules in a [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/) layout
- unit tests for every module
- a **Dagger pipeline written in Go** that runs every stage in containers
- **GitHub Actions** workflows that run the Dagger pipeline on every PR and every push to `main`
- a Docker image that serves the model over HTTP

The original notebooks are kept unchanged in [`notebooks/`](notebooks/) as the reference ("ground truth") for the refactor.



---

## Requirements

- Python 3.13 and uv
- Docker Desktop, running (Dagger needs it)
- Go 1.27.0
- Dagger v0.21.9

All Python dependencies are declared in `pyproject.toml` and pinned to the versions given by the course staff. `uv.lock` records the exact versions, and every environment (local, Dagger, Docker) installs from it. 

---

## How to run it
The trained model is not in the repository. models/model/ and artifacts/ are gitignored, so after cloning you have to train the model yourself with the steps below:

All commands have to run from the dagger/ folder:

```bash
cd dagger
dagger run go run . test     # Python unit tests in a container
dagger run go run . train    # fetch data, train, register, promote, export
```

`train` writes the model artifact back to your machine:

- `models/model/`: the MLflow pyfunc model (`MLmodel`, `python_model.pkl`, `version.json`, …).
- `artifacts/`:  metrics and training metadata:

The first run is slow (it installs PyTorch and downloads ~730 MB of images); Dagger caches the steps afterwards.

The third stage, dagger run go run . publish, builds the serving image and pushes it to GitHub Container Registry. It runs in GitHub Actions (see CI/CD), because it needs GITHUB_TOKEN, GITHUB_REPOSITORY_OWNER and IMAGE_TAG,.

## Tests

The project has two kinds of tests, and both run automatically in ci.yml on every pull request:

Python unit tests (tests/): one file per module. They use tiny fake images and do not download data or train the full model, so they run in seconds. Run them with dagger run go run . test.
Go unit tests (dagger/pipeline_test.go): a table-driven test for parseStage, which checks that the pipeline accepts test, train and publish and rejects a missing or unknown stage. Run them with go test -v from dagger/.


---

## Data 

The two metadata CSVs are versioned with DVC (`data/**/*.dvc`). The DVC cache is committed in `.dvc/cache`. The images themselves are downloaded from S3 bucket and are gitignored.

---

## CI/CD

| Workflow | Runs on | What it does |
|---|---|---|
| `ci.yml` | every PR to `main`, pushes to `main`, manual | Go unit tests, then `dagger run go run . test` (Python tests in a container) |
| `dagger.yml` | pushes to `main`, manual | `dagger run go run . train`, then Lasse model validator, then `dagger run go run . publish` , then deploy |

GitHub Actions only triggers the pipeline and passes secrets in. All the actual work happens in the Dagger stages, so a stage behaves the same locally and in CI.

---


---

