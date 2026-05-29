# ci-workflows

Workflows **reutilizáveis** (`workflow_call`) de CI/CD para apps em **GKE**, consumidos por outros reppositórios via `uses: s3b4hjr/ci-workflows/.github/workflows/<x>.yml@<ref>`.

Stack: GCP/GKE • registry `gcr.io` • auth **OIDC/WIF** • secrets **SOPS (GCP KMS)** • deploy **Helm** (`helm upgrade --install --atomic`). Agnóstico — projeto, cluster e ambiente vêm por input/variável.

## Pré-requisitos no repo consumidor

**Variables** (Settings → Secrets and variables → Actions → Variables):
| Variable | Exemplo |
|---|---|
| `WIF_PROVIDER` | `projects/N/locations/global/workloadIdentityPools/POOL/providers/PROVIDER` |
| `WIF_SERVICE_ACCOUNT` | `deployer@PROJECT.iam.gserviceaccount.com` |
| `GCP_PROJECT_ID` | `myproject` (projeto do registry) |

**Secrets** (conforme o workflow): `GIT_COMMENT_TOKEN` (PAT classic, pra disparar workflows em cascata), `ORG_SSH_KEY` (módulos Go privados), `DEFECTDOJO_URL`/`DEFECTDOJO_TOKEN` (opcionais).

A Service Account do WIF precisa de: push no GCR, `roles/container.developer` no cluster e **decrypt** na key KMS do SOPS.

**Layout do repo de app:** chart em `./helm` (lê `helm/Chart.yaml`) + `helm/environments/<env>/{values.yaml,secrets.yaml}` (secrets cifrado com SOPS).

## Workflows

| Workflow | Faz | Inputs principais | Outputs |
|---|---|---|---|
| `pr-check-go.yaml` | lint (golangci) + SAST (gosec→SARIF) + Trivy FS + Checkov | `project-id`, `go-version` | — |
| `build-go.yml` | build Go + push imagem GCR (WIF) | `image-tag`*, `gcp-project-id`*, `extra-tags`, `dockerfile`, `build-path`, `cgo-enabled` | `image-tag`, `full-image`, `app-name` |
| `docker-image-security-scan.yaml` | Trivy image (vuln/secret/misconfig) + gate | `image-ref`*, `gcp-project-id`*, `scan-severity`, `max-allowed-vulnerabilities` | `scan-status`, `total-vulnerabilities` |
| `deploy-helm.yml` | GKE creds + SOPS decrypt + `helm upgrade --atomic` | `image-tag`*, `environment`*, `cluster-name`*, `cluster-location`*, `gcp-project`*, `namespace`*, `helm-values`, `helm-version`, `sops-version`, `timeout` | — |
| `retag-image.yml` | promove imagem (add-tag, sem rebuild) | `source-image`*, `target-tag`* | `full-image`, `image-tag` |
| `release-branch-automation.yml` | SemVer por Conventional Commits + cria tag RC | `default_bump`, `base_branch`, `image_name`… | `rc_tag`, `version` |

`*` = obrigatório. Todos pedem `permissions: id-token: write` (já declarado internamente).

## Fluxo recomendado (consumidor)

```
PR(develop) ──> pr-check-go
push(develop) ─> release-branch-automation ─(tag vX.Y.Z-rc.N)─> build-go ─> docker-image-security-scan ─> deploy-helm (pre-production)
tag vX.Y.Z ────> retag-image (rc -> prod, sem rebuild) ─> deploy-helm (production, gate via Environment)
```

## Exemplo de wiring

```yaml
# .github/workflows/pipeline.yml no repo de app
on:
  pull_request: { branches: [develop] }
  push: { branches: [develop], tags: ["v*"] }

jobs:
  pr-check:
    if: github.event_name == 'pull_request'
    uses: s3b4hjr/ci-workflows/.github/workflows/pr-check-go.yaml@main
    secrets: inherit

  build:
    if: startsWith(github.ref, 'refs/tags/v') && contains(github.ref_name, '-rc.')
    uses: s3b4hjr/ci-workflows/.github/workflows/build-go.yml@main
    with: { image-tag: ${{ github.ref_name }}, gcp-project-id: myproject }
    secrets: inherit

  deploy-hml:
    needs: build
    uses: s3b4hjr/ci-workflows/.github/workflows/deploy-helm.yml@main
    with:
      image-tag: ${{ needs.build.outputs.image-tag }}
      environment: pre-production
      cluster-name: dev-cluster
      cluster-location: us-central1-a
      cluster-location-flag: --zone
      gcp-project: myproject-dev
      namespace: apps
```

Exemplo completo (chart + os dois modelos de pipeline) no repo `s3b4hjr/sre-skills`, em `examples/go-api`.

## Versionamento e pinning

Tagueie releases deste repo (`v1`, `v1.2.0`) e, em produção, **pine o consumidor por tag ou SHA** em vez de `@main` (supply chain). Veja a skill `github-actions-best-practices`.
