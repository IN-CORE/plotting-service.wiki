This guide covers getting a local development environment running, and running the tests, for every repository in the IN-CORE platform. It is the mechanical companion to [CONTRIBUTING.md](https://github.com/IN-CORE/IN-CORE/blob/main/CONTRIBUTING.md), which covers the process side ([GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), branch naming, PR review, CLA).

Each repository section has the same five parts:

1. **Prerequisites**: runtimes and services you need before you start
2. **Setup**: from a clean clone
3. **Run it**: how to start the component locally
4. **Test it**: how to run the test suite
5. **After a dependency change**: what to regenerate, and what to commit

## Contents

- [Getting the source](#getting-the-source)
- [Shared prerequisites](#shared-prerequisites)
- [IN-CORE account and tokens](#in-core-account-and-tokens)
- Python libraries: [pyincore](https://github.com/IN-CORE/pyincore) · [pyincore-viz](https://github.com/IN-CORE/pyincore-viz) · [pyincore-data](https://github.com/IN-CORE/pyincore-data) · [pyincore-incubator](https://github.com/IN-CORE/pyincore-incubator)
- Python based services: [incore-auth](https://github.com/IN-CORE/incore-auth) · [plotting-service](https://github.com/IN-CORE/plotting-service) · [maestro-service](https://github.com/IN-CORE/maestro-service)
- Java based services: [incore-services](https://github.com/IN-CORE/incore-services)
- JavaScript/TypeScript based user interface: [incore-ui](https://github.com/IN-CORE/incore-ui) · [incore-studio](https://github.com/IN-CORE/incore-studio)
- Docs and infrastructure: [incore-docs](https://github.com/IN-CORE/incore-docs) · [incore-helm](https://github.com/IN-CORE/incore-helm) · [incore-lab](https://github.com/IN-CORE/incore-lab)

---

## Getting the source

This repository is a superproject that tracks several of the component repositories as git submodules. 

```bash
git clone --recurse-submodules https://github.com/IN-CORE/IN-CORE.git
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

12 repositories are tracked here as submodules: `incore-auth`, `incore-docs`, `incore-helm`, `incore-lab`, `incore-services`, `incore-studio`, `incore-ui`, `plotting-service`, `pyincore`, `pyincore-data`, `pyincore-incubator`, `pyincore-viz`. 

`maestro-service` is part of the platform but is **not** a submodule of this repository, and must be cloned separately:

```bash
git clone https://github.com/IN-CORE/maestro-service.git
```

All repositories use [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow): branch from `develop`, PR back into `develop`. The exception is this superproject, which currently has only `main`. Only admins can make contributions directly to the superproject. See also [CONTRIBUTING.md](CONTRIBUTING.md#workflow).

## Shared prerequisites

**You will not need all of these. Install what the repositories you are working on ask for.**


| Tool                                                                                                                                                                                            | Used by                                                                    | Notes                                                                                                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **[conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html)** or **[micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html)** | all Python repos                                                           | conda is the officially supported installation path for the pyincore family. CI uses micromamba. [mamba](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html) is a drop-in faster replacement for conda if you prefer it. |
| **Python 3.11+**                                                                                                                                                                                | `pyincore, pyincore-viz, pyincore-data`                                    | `pyincore` sets `python_requires=">=3.11"`; CI tests 3.11, 3.12, 3.13.                                                                                                                                                                            |
| **Python 3.9**                                                                                                                                                                                  | `pyincore-incubator`, `maestro-service`                                    | Older pins; see [Known problems](#known-problems).                                                                                                                                                                                                |
| **GDAL C library**                                                                                                                                                                              | `pyincore`, `pyincore-viz`, `pyincore-incubator`                           | Only needed for the (unsupported) pip install path. On Ubuntu: `gdal-bin`, `libgdal-dev`. Conda pulls this in for you.                                                                                                                            |
| **Ipopt**                                                                                                                                                                                       | `pyincore`                                                                 | Required by the CGE analyses. Comes from the `ipopt>=3.11` conda dependency.                                                                                                                                                                      |
| **pre-commit**                                                                                                                                                                                  | `pyincore`, `pyincore-viz`, `pyincore-data`, `pyincore-incubator`          | `brew install pre-commit` or `pip install pre-commit`.                                                                                                                                                                                            |
| **JDK 11**                                                                                                                                                                                      | `incore-services`                                                          | CI uses Zulu 11. The Gradle build sets source/target compatibility to 11.                                                                                                                                                                         |
| **Node 18+**                                                                                                                                                                                    | `incore-studio`                                                            | `engines` requires node >= 16; CI builds on 18.                                                                                                                                                                                                   |
| **Node 12–14**                                                                                                                                                                                  | `incore-ui`                                                                | CI builds on 12 and 14 only; see [Known problems](#known-problems).                                                                                                                                                                               |
| **Poetry**                                                                                                                                                                                      | `maestro-service`                                                          | `pip install poetry`                                                                                                                                                                                                                              |
| **Docker**                                                                                                                                                                                      | every repo                                                                 | Every component ships a Dockerfile; several are easiest to run this way.                                                                                                                                                                          |
| **MongoDB**                                                                                                                                                                                     | `incore-services`, `incore-auth`                                           |                                                                                                                                                                                                                                                   |
| **PostgreSQL**                                                                                                                                                                                  | `maestro-service`, `incore-services` (GeoServer-backed dataset publishing) |                                                                                                                                                                                                                                                   |
| **Helm 3 + a Kubernetes cluster**                                                                                                                                                               | `incore-helm`                                                              |                                                                                                                                                                                                                                                   |


## IN-CORE account and tokens

Most of the Python repositories talk to the IN-CORE web services, and their tests authenticate against the **dev** deployment.

1. Create an IN-CORE account: [https://tools.in-core.org/](https://tools.in-core.org/) (sign-up link can also be found in [CONTRIBUTING.md](CONTRIBUTING.md#upload-data)).
2. `pyincore` caches tokens under `~/.incore/`. `IncoreClient` creates this directory on first use and writes one token file per service URL.
3. `pyincore`'s test suite does **not** use the cache. `tests/conftest.py` reads `tests/pyincore/.incorepw`, a two-line file containing a JWT and the key to decode it, and uses the credentials inside to log into `INCORE_API_DEV_URL`. In CI this file is written from the `PYTEST_USER_TOKEN` secret. Ask in the `#in-core-dev-team` Slack channel for the equivalent for local runs. **Do not commit this file.**

---

## plotting-service

Flask service that generates sample points for plotting DFR3 curves.

### 1. Prerequisites

conda, Python 3.8.10, plus `pyincore` and `pyincore-viz` from the `in-core` conda channel.

### 2. Setup

The environment file lives in the nested `plotting-service/` directory, not at the repository root:

```bash
cd plotting-service/plotting-service
conda env create -f env.yml
conda activate plotting-service
```

Then initialize the cache database:

```bash
cd ../util-script
python init_db.py
```

### 3. Run it

```bash
cd plotting-service
python app.py
# or
flask run
```

In the container it runs under gunicorn: `gunicorn app:app --config gunicorn.config.py`, exposed on port 5000.

### 4. Test it

There is **no test workflow in CI** (only `.github/workflows/docker.yaml`). `test/test_samples.py` is an HTTP smoke script against a **running** local service on port 5000. It has `def test_`* helpers and an `if __name__ == "__main__"` entry point; it prints responses rather than asserting much.

Start the service first (see step 3), then:

```bash
cd test
python test_samples.py
```

### 5. After a dependency change

`plotting-service/env.yml` is the single authoritative dependency file. There is no `requirements.txt` and no lock file. Edit it, then rebuild:

```bash
conda env update -f env.yml --prune
conda activate plotting-service
```

Because this service depends on `pyincore` and `pyincore-viz` from the `in-core` channel, a `pyincore` release can change this service's resolved environment without any change here. Recreate the environment from scratch (`conda env remove -n plotting-service` then `conda env create -f env.yml`) when a test result looks inexplicable.