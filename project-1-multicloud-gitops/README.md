# Project 1: Multi-Cloud GitOps (AWS EKS + GCP GKE)

## Objective

Provision EKS and GKE with Terraform, install Argo CD in each cluster, and run a demo app and a monitoring stack on both through GitOps.

## Architecture

```mermaid
flowchart LR
  WS[Workstation: Terraform] --> EKS[AWS EKS, us-west-1]
  WS --> GKE[GCP GKE, us-central1-a]
  Repo[(This repo: k8s-manifests/)] -->|App-of-Apps| ArgoE[Argo CD on EKS]
  Repo -->|App-of-Apps| ArgoG[Argo CD on GKE]
  ArgoE --> AppE[hello app + kube-prometheus-stack]
  ArgoG --> AppG[hello app]
  AppE --> LBE[Cloud LoadBalancer]
  AppG --> LBG[Cloud LoadBalancer]
```

Terraform runs from the workstation. Argo CD reconciles everything under `k8s-manifests/`, and each cloud exposes the services through its own LoadBalancer.

## Layout

| Path | What it holds |
| --- | --- |
| [`terraform/aws-eks/`](terraform/aws-eks/) | VPC, subnets, EKS control plane and node group |
| [`terraform/gcp-gke/`](terraform/gcp-gke/) | Zonal GKE cluster (`us-central1-a`, to avoid regional SSD quota) |
| [`k8s-manifests/argocd/`](k8s-manifests/argocd/) | App-of-Apps root and the `platform` AppProject |
| [`k8s-manifests/app/`](k8s-manifests/app/) | Demo app (`nginxdemos/hello`) behind a LoadBalancer |
| [`k8s-manifests/monitoring/`](k8s-manifests/monitoring/) | kube-prometheus-stack Application and an alert on any 5xx rate from the demo app |
| [`scripts/kubecontexts.sh`](scripts/kubecontexts.sh) | Sets up kubeconfig contexts for both clusters |

## Prerequisites

- macOS with Homebrew
- AWS and GCP accounts

## Setup

```bash
# 1) AWS EKS
cd project-1-multicloud-gitops/terraform/aws-eks && terraform init && terraform apply

# 2) GCP GKE
cd ../gcp-gke && terraform init && terraform apply

# 3) Configure kube contexts
../../scripts/kubecontexts.sh
```

4. Install Argo CD in each cluster with Helm (exposed through a `LoadBalancer` service; the admin password is in the `argocd-initial-admin-secret` Secret).
5. Apply [`k8s-manifests/argocd/app-of-apps.yaml`](k8s-manifests/argocd/app-of-apps.yaml) in each cluster. Argo CD then syncs the demo app and the monitoring stack.

## Evidence

Captured from both clusters during the lab run. Public IPs are redacted.

- [docs/eks-nodes.txt](docs/eks-nodes.txt): EKS nodes `Ready` (v1.29)
- [docs/demo-app.txt](docs/demo-app.txt): demo app on EKS, 2/2 replicas behind an ELB
- [docs/argocd.txt](docs/argocd.txt): Argo CD on EKS. The `apps` Application is `Synced`/`Healthy`; `kube-prometheus-stack` was `OutOfSync` but `Healthy` at capture
- [docs/monitoring.txt](docs/monitoring.txt): kube-prometheus-stack pods and services on EKS
- [docs/gke-nodes.txt](docs/gke-nodes.txt): GKE nodes `Ready` (v1.33)
- [docs/gke-demo-app.txt](docs/gke-demo-app.txt): demo app on GKE, 2/2 replicas behind a LoadBalancer
- [docs/gke-argocd.txt](docs/gke-argocd.txt): Argo CD on GKE, `apps` `Synced`/`Healthy`

## Teardown

Destroy both clusters when finished, to avoid cloud costs:

```bash
cd project-1-multicloud-gitops/terraform/aws-eks
terraform destroy -var region=us-west-1

cd ../gcp-gke
terraform destroy -var project=chad-homelab -var region=us-central1-a
```
