# my-workflows

[![semgrep](https://img.shields.io/github/actions/workflow/status/mathewmusango/my-workflows/semgrep.yml?branch=main&label=semgrep)](https://github.com/mathewmusango/my-workflows/actions/workflows/semgrep.yml)
[![codeql](https://img.shields.io/github/actions/workflow/status/mathewmusango/my-workflows/codeql.yml?branch=main&label=codeql)](https://github.com/mathewmusango/my-workflows/actions/workflows/codeql.yml)
[![dependabot](https://img.shields.io/github/actions/workflow/status/mathewmusango/my-workflows/dependabot%2Fdependabot-updates?branch=main&label=dependabot)](https://github.com/mathewmusango/my-workflows/actions/workflows/dependabot/dependabot-updates)
[![tag](https://img.shields.io/github/v/tag/mathewmusango/my-workflows?label=tag)](https://github.com/mathewmusango/my-workflows/tags)
[![license](https://img.shields.io/github/license/mathewmusango/my-workflows?color=blue&label=license)](LICENSE)

Reusable GitHub Actions workflows — checks and security jobs that other repositories call instead of reimplementing them.

Consumers own the trigger: the leaves are all [`on: workflow_call`](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) and are called by remote ref. [Dependabot](.github/dependabot.yml) opens the weekly action bumps for the pins below, and `semgrep.yml` is the one thing that runs on this repository's own pushes and pull requests.

## What's available

| Workflow | Checks | Reports | Inputs (`with:`) |
| --- | --- | --- | --- |
| `checks-jsonc.yml` | `*.jsonc` | `jsonc` | `script`, `design-root` |
| `checks-js.yml` | `*.js` | `syntax` | — |
| `checks-shell.yml` | `*.sh`, `.githooks/` | `shellcheck` | — |
| `checks-yaml.yml` | `*.yml`, `*.yaml` | `syntax`, `actionlint` | — |
| `checks-python.yml` | `*.py`, `pyproject.toml` | `ruff` | — |
| `checks-docker.yml` | `Dockerfile`/`Containerfile`, compose files | `hadolint`, compose `config` | — |
| `checks-terraform.yml` | `*.tf`, `*.tfvars`, `*.hcl` | `fmt`, `validate`, `lint` | — |
| `security-terraform.yml` | every run | `security` — the Checkov scan | — |
| `security-pip-audit.yml` | every run | `audit` — `pip-audit` over `requirements*.txt` | — |
| `security-npm-audit.yml` | every run | `audit` — `npm audit` over `package-lock.json` | — |
| `security-dependency-review.yml` | pull requests | `dependency-review` | — |
| `security-image.yml` | a given `image-ref` | `image` — Trivy, HIGH/CRITICAL | `image-ref`\*, `severity`, `ignore-unfixed`, `exit-code` |
| `security-kubesec.yml` | every run, a `manifests-dir` | `kubesec` — Kubernetes pod hardening, SARIF | `manifests-dir` |
| `security-iam-policy.yml` | every run | `iam-policy` — AWS Access Analyzer on a Terraform plan | `role-arn`\*, `region`\*, `template-path`\*, `actions`, `resources`, `reference-policy`, `reference-policy-type` |
| `tests-vitest.yml` | a given `working-directory` | `vitest` (typecheck optional) | `working-directory`, `node-version`, `typecheck`, `ignore-scripts` |
| `release-image-ghcr.yml` | a tag | builds, scans, then pushes to GHCR | `context`, `dockerfile`, `latest`, `severity` |
| `release-github.yml` | a tag | the GitHub Release | `tag`, `generate-notes` |
| `deploy-links.yml` | scheduled / manual, `site-url` | `links` — a deployed site's sitemap | `site-url`\*, `additional-urls`, `timeout-seconds` |

An input marked `*` is required; every other one has a documented default, so a caller that omits it still works.

The `checks-*` workflows skip — reporting success — when none of their files changed, so requiring them never blocks an unrelated pull request. The corpus-driven security leaves (`security-terraform`, `security-pip-audit`, `security-npm-audit`) run **unconditionally**: their verdict comes from an advisory or policy corpus that moves without the tree, so a diff gate would suppress them exactly where they cannot change the answer. `security-dependency-review` is pull-request-only by nature — its input is the diff.

## Usage

```yaml
jobs:
  python:
    uses: mathewmusango/my-workflows/.github/workflows/checks-python.yml@<full-commit-sha> # v<tag>
```

Pin the ref to a **full commit SHA**, never a tag — and keep the release tag in the trailing comment, which is what lets Dependabot version-map the bump.

## Branch protection

Three [rulesets](rulesets/README.md) govern the repository.

## Security

Report vulnerabilities privately — see [SECURITY.md](SECURITY.md).

## License

MIT — see [LICENSE](LICENSE).
