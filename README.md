## pi-clusters (Kubernetes Homelab GitOps)

# 🚀 pi-cluster (Kubernetes Homelab GitOps)

![Kubernetes](https://img.shields.io/badge/Kubernetes-K3s-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![FluxCD](https://img.shields.io/badge/GitOps-FluxCD-5468FF?style=for-the-badge&logo=flux&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Hardware-Raspberry_Pi_5-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Networking-Cloudflare_Tunnels-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)

Declarative GitOps repository for managing a self-hosted Kubernetes (K3s) homelab cluster on a **Raspberry Pi 5** using **FluxCD**, **Kustomize**, **SOPS/age**, **Cloudflare Tunnels**, and **Renovate**.
---

## Architecture & Tech Stack

* **Platform:** Kubernetes (K3s) on Raspberry Pi 5 (ARM64 Linux)
* **GitOps Engine:** FluxCD
* **Templating / Overlays:** Kustomize (`base` / `staging` structure)
* **Secrets Management:** SOPS with `age` encryption (`.sops.yaml`)
* **Networking & Exposure:** Cloudflare Tunnels + Ingress (no open router ports)
* **Observability:** `kube-prometheus-stack` (Prometheus & Grafana with TLS)
* **Dependency Automation:** Renovate (self-hosted CronJob)

---

## Repository Structure
bash
```
.
├── apps/
│   ├── base/
│   │   ├── audiobookshelf/     # Audiobookshelf base manifests
│   │   └── linkding/           # Linkding base manifests
│   └── staging/
│       ├── audiobookshelf/     # Cloudflare Tunnel & secret overlays
│       └── linkding/           # Cloudflare Tunnel, Ingress & env secrets
├── clusters/
│   └── staging/
│       ├── flux-system/        # FluxCD bootstrap & sync manifests
│       ├── .sops.yaml          # SOPS encryption rules
│       ├── apps.yaml           # Flux Kustomization for apps
│       ├── infrastructure.yaml # Flux Kustomization for infrastructure
│       └── monitoring.yaml     # Flux Kustomization for monitoring
├── infrastructure/
│   └── controllers/
│       ├── base/renovate/      # Renovate CronJob & config
│       └── staging/renovate/   # Staging overlay for Renovate
├── monitoring/
│   ├── configs/staging/
│   │   └── kube-prometheus-stack/ # Grafana TLS secret & config overlay
│   └── controllers/
│       ├── base/kube-prometheus-stack/    # HelmRepository & HelmRelease
│       └── staging/kube-prometheus-stack/ # Staging monitoring overlay
├── renovate.json               # Renovate bot configuration
└── .gitignore
```

## Deployed Workloads
Category	      Component	                    Description
Apps	           Audiobookshelf	         Self-hosted audiobook and podcast server exposed via Cloudflare Tunnel.
Apps	           Linkding	               Self-hosted bookmark manager exposed via Ingress & Cloudflare Tunnel.
Infrastructure	 Renovate	               Automated Kubernetes manifest & image dependency updates via CronJob.
Monitoring	     kube-prometheus-stack	 Cluster metrics and dashboards (Prometheus + Grafana) secured with TLS.



## GitOps & Secret Management
Reconciliation: FluxCD monitors clusters/staging and automatically applies changes to apps/, infrastructure/, and monitoring/.

Secrets: Sensitive Kubernetes manifests (such as cloudflare-secret.yaml, linkding-container-env-secret.yaml, and grafana-tls-secret.yaml) are encrypted at rest with SOPS using the rules defined in clusters/staging/.sops.yaml.

Local Files: Unencrypted certificates/keys (tls.key, tls.crt) and local environment files are excluded via .gitignore and should never be committed directly to the repository.

## Useful Commands:
Bash

# Check Flux reconciliation status
flux get all -A

# Force an immediate sync with Git
flux reconcile kustomization flux-system --with-source

# Verify pods across all namespaces
kubectl get pods -A

# Encrypt a secret with SOPS before committing
sops --encrypt --in-place path/to/secret.yaml


