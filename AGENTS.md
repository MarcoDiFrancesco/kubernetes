# Repository Guide for OpenCode Agents

Single-node K3s homelab cluster on Raspberry Pi 5 (`linux/arm64`), persistent NVMe storage at `/mnt/nvme`, Cloudflare Tunnel -> Traefik ingress routing.

## Communication & Agent Rules

- **ALWAYS ANSWER CONCISELY**: Give direct, succinct answers on both initial responses and all follow-ups. Avoid filler, fluff, and unnecessary explanations.
- **KEEP CODE & CONFIG SIMPLE**: Prefer simple, direct solutions without hardcoded lists or complex workarounds (e.g., hardcoding subdomain regexes in every PromQL query instead of filtering at the source in Telegraf). If a solution looks overly complex or hard to debug, ask the user for confirmation first with a concrete example of the complexity.

## Architecture & Workload Conventions

- **Manifest layout**: `manifests/<namespace>/<workload>.yaml`
  - Each namespace folder typically contains workload manifests, `limits.yaml` (`LimitRange`), and optional Traefik `redirect.yaml`.
  - Persistent host-path storage resides in `/mnt/nvme/k8s/data/<namespace>/`.
- **Target architecture**: `linux/arm64`. Any container images or binaries must support arm64.
- **Architecture diagram conventions**: In the Mermaid overview diagram (`README.md`), color nodes per block/workload (distinct brand colors for each service/tool) rather than applying a single uniform color per namespace.

## Secrets & Pre-commit Rules (CRITICAL)

- **Never commit secrets**:
  - `kind: Secret` inside tracked manifests is blocked by pre-commit hooks (`block-kind-secret`).
  - Secret manifests must be named `*.secret.yaml` (git-ignored, verified by `block-secret-files`).
