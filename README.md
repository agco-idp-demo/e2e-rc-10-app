# `e2e-rc-10-app`

Self-serve Kustomize GitOps & Vertex AI MLOps repository for **`e2e-rc-10`**, targeting Kubernetes namespace `workspace-e2e-rc-10`.

- **Repository:** `agco-idp-demo/e2e-rc-10-app`
- **Golden Path:** `ml-modeling`
- **Overlays:** `overlays/<factory_env>` (`test | staging | production`; `tenant-runtime-config` receives `GCP_PROJECT_ID`, EU failover regions, `GCS_STAGING_BUCKET`, Central Artifact Registry coordinates, `IMAGE_NAME_PREFIX`, `VERTEX_SERVICE_ACCOUNT`, and optional MLflow/Voxel51 coordinates after Path 1a project creation, and `ServiceAccount/ml-modeling-ksa` receives `iam.gke.io/gcp-service-account` only after Path 1b provisions the Workload Identity binding)
- **Argo CD Cluster Reconciliation:** Pending platform onboarding in [`ai-platform-foundation-apps`](https://github.com/AGCO-AI-Platform-Engineering/ai-platform-foundation-apps) — per-tenant `AppProject` destination allowlisting for `workspace-e2e-rc-10` (Story 10.8) and `ApplicationSet` discovery mapping cluster environments (`test/staging/production`) to `overlays/<factory_env>` (Story 10.6).
- **Owner:** `user:default/guest`

## Vertex AI Pipeline Layout

Place developer-owned Vertex AI / KFP pipeline code under `pipelines/`:

```text
pipelines/
├── pipeline.py         # KFP v2 pipeline definition
├── run_pipeline.sh     # Entrypoint invoked locally and by GitHub Actions
└── requirements.txt    # Optional pipeline Python dependencies
```

Environment-specific `agco-mlops` settings live in `config/mlops_config.test.yaml`.

## Central Artifact Registry

All tenant container images are published to AGCO's shared **Central Artifact Registry**:

- **Repository URI:** `europe-west3-docker.pkg.dev/prj-c-ar-h2h8/containers`
- **Image Prefix (`IMAGE_NAME_PREFIX`):** `e2e-rc-10-test` (prefix every image name with `e2e-rc-10-test-`, e.g. `europe-west3-docker.pkg.dev/prj-c-ar-h2h8/containers/e2e-rc-10-test-pipeline:latest`, to avoid tag collisions across tenants in the shared `containers` repository).

> **Important CLI note:** When listing images or resolving digests with `gcloud artifacts docker images list`, **do NOT pass `--project`** (passing `--project=${GOOGLE_CLOUD_PROJECT}` targets your tenant GCP project instead of `prj-c-ar-h2h8`). Omit `--project` so `gcloud` resolves `prj-c-ar-h2h8` directly from the full repository URI:
>
> ```bash
> gcloud artifacts docker images list "europe-west3-docker.pkg.dev/prj-c-ar-h2h8/containers" --include-tags
> ```

## Install `agco-mlops` SDK

Authenticate with Application Default Credentials (required by `keyrings.google-artifactregistry-auth` to pull from private Artifact Registry), create a virtual environment, and install `agco-mlops` using `SDK_PYTHON_INDEX_URL`:

```bash
gcloud auth application-default login
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip keyrings.google-artifactregistry-auth
export SDK_PYTHON_INDEX_URL="<https://...-python.pkg.dev/.../simple/>"
python -m pip install --extra-index-url "${SDK_PYTHON_INDEX_URL}" "agco-mlops[gcp,compile,verify]"
```

## Run Locally

1. Copy the environment template:

   ```bash
   cp .env.example .env
   ```

2. Compile and verify locally, or submit directly to Vertex AI:

   ```bash
   bash pipelines/run_pipeline.sh --config-path config/mlops_config.test.yaml --compile-only
   agco-mlops verify pipelines/ --allowed-registry "europe-west3-docker.pkg.dev/prj-c-ar-h2h8/containers" --config config/mlops_config.test.yaml
   bash pipelines/run_pipeline.sh --config-path config/mlops_config.test.yaml --submit-vertex --build-image --wait
   ```

## GitHub Actions CI/CD

- **Pull Request Verification (`.github/workflows/pipeline-ci.yaml`):** Runs automatically on PRs to `main` touching `pipelines/**` or `config/mlops_config.*.yaml`. On Day-1 (before Python files exist under `pipelines/`), the `detect` job skips verification cleanly. Once pipeline sources exist, `download-sdk` obtains `agco-mlops[verify,compile]` wheels into an isolated per-job temp directory (from `SDK_PYTHON_INDEX_URL` via WIF when configured, or built from `agco-idp-demo/ai-platform-sdk-mlops` source at `SDK_GIT_REF`—default `main`—using a dedicated repo-scoped read-only GitHub App via `vars.SDK_APP_CLIENT_ID` / `secrets.SDK_APP_PRIVATE_KEY`), and the unprivileged `verify` job (`permissions: { contents: read }`) compiles and runs `agco-mlops verify` offline across every `config/mlops_config.*.yaml` profile.
- **Pipeline Execution (`.github/workflows/pipeline-run-test.yaml`):** Trigger manually via GitHub Actions **`workflow_dispatch`** on `main` (bound to the protected `test` GitHub Environment). Supported inputs: `entrypoint` (default `pipelines/run_pipeline.sh`), `dataset_source_uri` (`gs://...`), `gpu_type`, `gpu_count`, `build_image`, `wait_for_completion`, `extra_args`, and `sdk_ref` (optional `ai-platform-sdk-mlops` Git ref when installing from source; defaults to `vars.SDK_GIT_REF` or `main`). When `SDK_PYTHON_INDEX_URL` is unset, the workflow installs `agco-mlops` from source and exports `AGCO_MLOPS_SRC_DIR` for downstream Docker/Cloud Build staging.
