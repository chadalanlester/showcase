# SRE Portfolio: Chad Lester

Lab builds across **AWS, Azure, GCP and IBM Cloud**: infrastructure as code, Kubernetes, GitOps, observability, and the scripts and runbooks that go with them.

These are labs on free-tier and trial accounts, torn down after testing to control cost. A project that has captured evidence of a run links to it; one without is code and docs only. Account IDs, subscription IDs, public IPs and personal details in evidence files are redacted.

**Stack:** Terraform · CloudFormation · Ansible · Kubernetes (EKS, AKS, GKE) · Helm · Argo CD · Prometheus · Grafana · Alertmanager · CloudWatch · GitHub Actions · Python

## Start here

### [Project 4: Resilient web app with self-healing (AWS EKS)](project-4-resilient-app/)

- A small Python API on EKS behind a LoadBalancer, deployed through [Argo CD](project-4-resilient-app/k8s/argocd/).
- [Kubernetes manifests](project-4-resilient-app/k8s/base/): health probes, an HPA from 2 to 6 replicas on CPU, a PodDisruptionBudget, and a PrometheusRule that alerts when no replica is available.
- Failure and recovery scripts: [chaos_kill_pods.py](project-4-resilient-app/scripts/chaos_kill_pods.py), [load_gen.py](project-4-resilient-app/scripts/load_gen.py), [remediate_restart.py](project-4-resilient-app/scripts/remediate_restart.py), and [check_slo.py](project-4-resilient-app/scripts/check_slo.py), which checks the success rate against an SLO in Prometheus.

**Evidence:**
- [hpa-chaos-evidence.txt](project-4-resilient-app/docs/hpa-chaos-evidence.txt): the HPA at 6/6 replicas during the load and chaos run (09:31).
- [evidence-20250901-100823.md](project-4-resilient-app/docs/evidence-20250901-100823.md): service, deployment, pods and HPA back at 2/2 by 10:08.

### [Project 9: AI feedback triage (AWS serverless)](project-9-aws-ai-feedback-triage/)

- Feedback arrives through API Gateway or as CSV uploads to S3. Two Lambdas send it to Amazon Comprehend for sentiment, entities and key phrases, and store the results in DynamoDB.
- Strongly negative feedback triggers an SNS alert. CloudWatch alarms watch both Lambdas, and a dashboard graphs their invocations.
- [Terraform modules](project-9-aws-ai-feedback-triage/infra/) for the API, Lambda, DynamoDB, S3, IAM and monitoring, plus a [unit test](project-9-aws-ai-feedback-triage/tests/test_handlers.py) with a stubbed Comprehend client.

**Evidence:** [screenshots](project-9-aws-ai-feedback-triage/docs/screenshots/) of the API response, items read back from DynamoDB through both paths, the SNS alert email and the CloudWatch dashboard.

### [Project 3: GitHub OIDC Terraform pipeline (AWS)](project-3-secure-oidc-terraform/)

- GitHub Actions authenticates to AWS through OIDC, with no stored keys, and runs `terraform plan` on pull requests.
- The Terraform builds a hardened S3 bucket: KMS encryption with a rotating customer-managed key, versioning, all four public-access blocks, and access logs to a separate bucket.
- The README is candid about what is unfinished. The lab's IAM role was broader than least privilege, and the apply workflow is disabled until it has a remote state backend and an approval gate.

**Evidence:** [evidence-20250901-134312.md](project-3-secure-oidc-terraform/docs/evidence-20250901-134312.md): each bucket setting read back after the apply.

## More labs

| Project | What it is | Evidence |
| --- | --- | --- |
| [1: Multi-cloud GitOps](project-1-multicloud-gitops/) | EKS and GKE built with Terraform, with Argo CD App-of-Apps on both clusters running a demo app and kube-prometheus-stack | [docs/](project-1-multicloud-gitops/docs/): nodes, app and Argo CD state from both clusters |
| [2: Case platform](project-2-case-platform/) | Terraform modules for two EC2 hosts: NGINX in Docker through cloud-init, plus Node and NGINX exporters | Not captured |
| [5: AWS CloudFormation](project-5-AWS_CloudFormation/) | A CloudFormation stack: EC2, a Lambda health check, CloudWatch alarms, EventBridge and SNS, with [runbooks](project-5-AWS_CloudFormation/runbooks/) | Verification commands in the README; output not captured |
| [6: Azure AKS GitOps](project-6-azure-aks-gitops/README-PORTFOLIO.md) | AKS built with Terraform through a manually triggered plan/apply workflow, with kube-prometheus-stack and a default-deny NetworkPolicy | [evidence/](project-6-azure-aks-gitops/evidence/): nodes, monitoring pods and services, CI run |
| [7: Azure HA web](project-7-azure-ha-web/) | A hub-spoke network with Azure Firewall and Bastion, and App Gateway WAF v2 in front of a VM Scale Set, logging to Log Analytics | [evidence/20250904T010050Z/](project-7-azure-ha-web/evidence/20250904T010050Z/): App Gateway 200, backend health, diagnostics |
| [10: GCP AI observability](project-10-gcp-ai-observability/) | GKE Autopilot with Prometheus, Grafana, the K8sGPT operator, a custom-metrics HPA and a Vertex AI forecasting script | Not captured |
| [11: IBM Cloud SRE](Project-11-IBMCloud-SRE/) | [Terraform](Project-11-IBMCloud-SRE/terraform/) for Code Engine, Container Registry, Object Storage, Secrets Manager and Sysdig, plus a containerized [transaction API](Project-11-IBMCloud-SRE/app/) and its [runbook](Project-11-IBMCloud-SRE/runbooks/transaction-api.md) | Not captured. The folder also holds copies of the other projects; the IBM work is in the three linked paths |

There is no project 8.

## CI

Workflows live in [`.github/workflows/`](.github/workflows/):

- [`ci.yml`](.github/workflows/ci.yml): yamllint, plus `terraform fmt` and `validate` across the Terraform roots.
- [`security.yml`](.github/workflows/security.yml): Trivy filesystem scan, tfsec, and an SBOM from Syft.
- [`secret-scan.yml`](.github/workflows/secret-scan.yml): gitleaks on every push and pull request.
- [`tf-plan-proj3.yml`](.github/workflows/tf-plan-proj3.yml) and [`p6-aks-infra.yml`](.github/workflows/p6-aks-infra.yml): Terraform plan and apply for Projects 3 and 6.

Some checks in these workflows can't fail yet (a `|| true`, a soft-fail flag). I'm reworking them so each check can fail, and until that lands, some runs on `main` are red.

## Other

- [`runbooks/transaction-api.md`](runbooks/transaction-api.md): the runbook for Project 11's transaction API.
- [`postmortems/template.md`](postmortems/template.md): a postmortem template.
- [`fun/dream_interpreter/`](fun/dream_interpreter/): a small Python + OpenAI program that interprets dreams in a Freud or Jung persona, a toy example of persona prompts.

## Contact

- LinkedIn: [linkedin.com/in/chadalanlester](https://www.linkedin.com/in/chadalanlester)
- Email: [chad@chadlester.com](mailto:chad@chadlester.com)
- Web: [chadlester.com](https://chadlester.com)
