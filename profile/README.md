# Depthmark

**Secure your GitHub SDLC toolchain — zero-trust tokens, CI/CD hardening, and review integrity.**

Organizations running GitHub at scale share the same risks: long-lived PATs scattered across workflows, inconsistent CI/CD pipelines with unpinned actions, no enforcement of review separation-of-duties, and zero visibility into self-hosted runner health. Depthmark is an open-source toolkit that makes security structural — not something bolted on after the fact.

---

## Projects

### Zero-Trust Token Exchange

| Project | Description |
|---|---|
| **[github-sts](https://github.com/Depthmark/github-sts)** | OIDC-to-GitHub token exchange service — eliminate PATs with short-lived, scoped installation tokens |
| **[github-sts-action](https://github.com/Depthmark/github-sts-action)** | GitHub Action wrapper — 5 lines of YAML to replace your first PAT |
| **[github-sts-helm](https://github.com/Depthmark/github-sts-helm)** | Helm chart for deploying github-sts to any Kubernetes cluster |

### Code Review Integrity

| Project | Description |
|---|---|
| **[vcs-pr-peer-review](https://github.com/Depthmark/vcs-pr-peer-review)** | GitHub App enforcing separation of duties — committers cannot approve their own PRs |

### Runner Observability

| Project | Description |
|---|---|
| **[github-arc-metrics](https://github.com/Depthmark/github-arc-metrics)** | Kubernetes controller surfacing ARC runner OOM kills, memory thrashing, and resource usage via GitHub Checks and Prometheus |

### CI/CD Foundations

| Project | Description |
|---|---|
| **[reusable-workflows](https://github.com/Depthmark/reusable-workflows)** | Hardened, composable GitHub Actions workflows for Go, Node.js, Helm, and workflow security scanning |
| **[template-go](https://github.com/Depthmark/template-go)** | Production-ready Go service template with security, CI/CD, and observability from day zero |
| **[template-node](https://github.com/Depthmark/template-node)** | Production-ready Node.js/TypeScript service template |
| **[template-helm](https://github.com/Depthmark/template-helm)** | Helm chart template with OCI publishing, cosign signing, and SLSA attestation |

---

## How It Fits Together

```
                        ┌──────────────────┐
                        │  github-sts      │  OIDC token exchange
                        │  (Go service)    │  (the foundation)
                        └────────┬─────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              ▼                  ▼                   ▼
   ┌──────────────────┐  ┌─────────────┐  ┌────────────────────┐
   │ github-sts-action│  │github-sts-  │  │ reusable-workflows │
   │ (Actions wrapper)│  │helm (K8s)   │  │ (CI/CD library)    │
   └──────────────────┘  └─────────────┘  └────────────────────┘
                                                     │
              ┌──────────────────────────────────────┼───────┐
              ▼                  ▼                            ▼
   ┌──────────────────┐  ┌─────────────────┐  ┌─────────────────┐
   │ template-go      │  │ template-node   │  │ template-helm   │
   │ template-node    │  │                 │  │                 │
   └──────────────────┘  └─────────────────┘  └─────────────────┘

   ┌────────────────────┐  ┌───────────────────────┐
   │ vcs-pr-peer-review │  │  github-arc-metrics   │
   │ (review integrity) │  │  (runner observability)│
   └────────────────────┘  └───────────────────────┘
```

---

## Security Principles

Every Depthmark project follows these standards:

- **Zero long-lived secrets** — OIDC federation via github-sts, never PATs
- **Pinned dependencies** — All GitHub Actions referenced by full commit SHA
- **Minimal containers** — Distroless or Alpine, non-root, static binaries
- **Signed artifacts** — Cosign image signing and SLSA provenance attestation on every release
- **Least privilege** — Workflows default to `permissions: {}`, grant only what each job needs
- **Workflow security scanning** — actionlint, zizmor, and poutine on every PR
- **Replay protection** — JTI-based token reuse prevention
- **Observable by default** — Prometheus metrics and structured JSON logging across all services

---

## Quick Start

Replace a PAT in any GitHub Actions workflow:

```yaml
- uses: Depthmark/github-sts-action@v1
  id: sts
  with:
    sts-url: https://sts.your-org.internal
    scope: your-org/target-repo
    identity: ci-deploy

- uses: actions/checkout@<sha>
  with:
    token: ${{ steps.sts.outputs.token }}
```

Five lines. No PAT. Token auto-revokes when the job ends.

---

## Contributing

We welcome contributions across all projects. Each repository contains its own development setup instructions. Start by opening an issue to discuss your idea, then submit a PR.

---

## License

All projects are released under the [MIT License](https://opensource.org/licenses/MIT) unless otherwise noted.
