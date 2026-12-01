# ITU BDS MLOPS'26 - Project

by Ashanti Martins, Julia Otto, Maja Kalina Ośka, Bruno Alessandro Damian Modica Figueira

This project turns two Jupyter notebooks into an automated, tested and versioned ML pipeline. The goal was not to improve the model, but to restructure the notebooks into a proper project:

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

All Python dependencies are declared in `pyproject.toml`and pinned to the versions given by the course staff. `uv.lock` records the exact versions, and every environment (local, Dagger, Docker) installs from it.

---

---

## Project structure

```
├── .github/workflows/
│   ├── ci.yml              tests on every PR and push to main
│   └── dagger.yml          train → validate → publish → deploy on main
├── dagger/
│   ├── pipeline.go         Dagger stages: test, train, publish, deploy
│   └── pipeline_test.go    Go unit tests for the stage parser
├── data/                   *.dvc pointers to the two metadata CSVs (images are downloaded, not committed)
├── docker/
│   └── Dockerfile          serving image
├── docs/                   dataset documentation and azure setup notes 
├── infra/
│   ├── azure/
│   │   └── app.yaml        Azure Container Apps spec
├── models/                 exported Production model lands here (models/model + version.json)
├── notebooks/              original notebooks, unchanged (reference)
├── tests/                  Python unit tests, one file per module
├── vial_classifier/
│   ├── config.py           all constants and paths from the notebooks' configuration cells
│   ├── utils.py            MLflow tracking setup, shared helpers
│   ├── dataset.py          S3 download, DVC pull, loading (path, label) pairs
│   ├── features.py         transforms, Dataset class, stratified split, dataloaders
│   ├── drift.py            load inference logs, KS tests, detect_drift
│   ├── modeling/
│   │   ├── model.py        SimpleCNN
│   │   ├── train.py        training loop, threshold tuning, the MLflow run
│   │   ├── evaluate.py     test evaluation, drift baseline statistics
│   │   ├── wrapper.py      SimpleLoggingWrapper (MLflow pyfunc)
│   │   ├── registry.py     register, compare with Production, promote
│   │   └── export.py       export the Production model to models/model + version.json
│   ├── pipeline.py         CLI entry point used by Dagger (train, export)
│   └── serve.py            FastAPI app: /health /invocations /version /drift
├── pyproject.toml          dependencies
├── uv.lock                 exact pinned versions, used by every environment
```
---

## Serving and deployment with Azure

The model is running in Azure 

https://mlops-itu-jtk.orangestone-e685228a.norwayeast.azurecontainerapps.io

Use a 'get' endpoint based on what you need: 

ex: https://mlops-itu-jtk.orangestone-e685228a.norwayeast.azurecontainerapps.io/health

| Endpoint | What it does |
|---|---|
| `GET /health` | `{"status": "ok"}` once the model is loaded |
| `GET /version` | the model version and training time (from `version.json`) |
| `GET /drift` | drift check over requests from the last N days (`?days=7`) |
| `POST /invocations` | prediction for a raw image |

---
---

## How to run it locally
The trained model is not in the repository. models/model/ and artifacts/ are gitignored, so after cloning you have to train the model yourself with the steps below:

Reproducibility: results depend on exact library versions (especially PyTorch). Always install from uv.lock.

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

- Python unit tests (tests/): one file per module. They use tiny fake images and do not download data or train the full model, so they run in seconds. Run them with dagger run go run . test.

- Go unit tests (dagger/pipeline_test.go): a table-driven test for parseStage, which checks that the pipeline accepts test, train and publish and rejects a missing or unknown stage. Run them with go test -v from dagger folder.


---

## Data 

The two metadata CSVs are versioned with DVC (`data/**/*.dvc`). The DVC cache is committed in `.dvc/cache`. The images themselves are downloaded from S3 bucket and are gitignored.

---

## CI/CD

| Workflow | Runs on | What it does |
|---|---|---|
| `ci.yml` | every PR to `main`, pushes to `main`, manual | Go unit tests, then `dagger run go run . test` (Python tests in a container) |
| `dagger.yml` | pushes to `main`, manual | `dagger run go run . train`, then `dagger run go run . publish`  |

GitHub Actions only triggers the pipeline and passes secrets in. All the actual work happens in the Dagger stages, so a stage behaves the same locally and in CI.


## Known limitations
- Empty registry in CI: each GitHub runner starts with an empty MLflow registry, so every CI training run is promoted to Production. Locally, the registry persists in .dagger-mlflow-state/.
- Drift log is reset on redeploy: the inference log lives inside the container, so /drift only sees requests made since the last deployment.   

--- 



