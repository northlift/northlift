# Verified delivery & agent infrastructure

I build infrastructure that treats “green” and “deployed” as claims to verify: bind evidence to revisions, verify behavior independently, fail closed, and keep recovery bounded.

Based in Germany. Focused on Kubernetes/GitOps, delivery platforms, supply-chain integrity, and AI-agent evaluation/runtime.

## Projects

| Project | What it demonstrates |
|---|---|
| [EvalGate](https://github.com/northlift/evalgate) | Kubernetes-native AI-agent evaluation and release gate: Go operator, restricted Python worker, independent verifier, standalone CLI, deterministic synthetic fixtures, and revision-bound evidence. |
| [Northlift Delivery Lab](https://github.com/northlift/delivery-lab) | Disposable rootless-Docker delivery lab: Forgejo CI → protected merge → signed build receipt and CycloneDX SBOM → policy-gated deployment → behavioral verification → automatic rollback and recovery scenarios. |
| [Delivery Platform Case Study](https://github.com/northlift/delivery-platform-case-study) | Sanitized case study of five delivery control points — Build, Authorize, Deploy, Verify, Recover — and why deployment progress is not proof of restored behavior. |
| [Infrastructure Lab](https://github.com/northlift/infrastructure-lab) | Earlier hybrid K3s/EKS GitOps lab and architectural reference using OpenTofu, Helm, Argo CD, Cloudflare and observability tooling; treat credentials and deployment choices as lab-only, not a production security baseline. |

Each project documents its intended scope, assumptions and limitations.

## Focus

Kubernetes · GitOps · delivery/platform engineering · supply-chain integrity (SBOM, signed receipts) · observability and failure drills · AI-agent evaluation and policy gates
