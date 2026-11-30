# Project 7: Azure HA Web on Hub-Spoke + VMSS (Terraform + Ansible)

**Stack:** Terraform, an Azure hub-spoke network (hub: Azure Firewall + Bastion; spoke: App Gateway WAF v2 + VM Scale Set), Log Analytics with the Azure Monitor Agent, and diagnostic settings.

## What it builds

- **Hub-spoke network:** a hub VNet with `AzureFirewallSubnet` and `AzureBastionSubnet`, and a spoke VNet with `appgw-subnet` and `web-subnet`.
- **Forced egress:** a route table on `web-subnet` only sends `0.0.0.0/0` through Azure Firewall.
- **App Gateway WAF v2:** autoscaling, OWASP 3.2 rules, an HTTP listener on 80 for the demo, a health probe and backend HTTP settings.
- **Web tier:** a Linux VM Scale Set (Ubuntu 22.04) in the spoke; [cloud-init](terraform/cloud-init/web.yaml) installs NGINX.
- **Monitoring:** a Log Analytics workspace, a Data Collection Rule, the Azure Monitor Agent on the VMSS, and diagnostic settings to Log Analytics on the App Gateway, Firewall and Bastion.
- **Content updates:** an [Ansible playbook](ansible/playbooks/site.yml) pushes web content through the VMSS Custom Script Extension, so no SSH is exposed.

## Why (SRE)

- **HA:** App Gateway v2 autoscale in front of a stateless VMSS web tier.
- **Security:** hub-spoke isolation, egress through Azure Firewall, Bastion for admin access, WAF in front.
- **Observability:** the agent sends to Log Analytics; App Gateway, Firewall and Bastion diagnostics are on.
- **Incident readiness:** central logs, backend health probes, and IaC for fast rebuilds.

## Evidence

Captured in [`evidence/20250904T010050Z/`](evidence/20250904T010050Z/). Subscription IDs and public IPs are redacted.

- [terraform-outputs.txt](evidence/20250904T010050Z/terraform-outputs.txt): `appgw_public_ip`, `resource_group`, `bastion_name`
- [appgw-curl-head.txt](evidence/20250904T010050Z/appgw-curl-head.txt): `HTTP/1.1 200 OK` through the App Gateway
- [appgw-backend-health.json](evidence/20250904T010050Z/appgw-backend-health.json): at capture, one VMSS instance was `Healthy` (probe got 200) and one was `Unhealthy` ("Cannot connect to backend server"). The App Gateway kept serving through the healthy one. The `.txt` copy beside it is empty.
- [vmss-instances.txt](evidence/20250904T010050Z/vmss-instances.txt) and [vmss-runcommand-nginx.json](evidence/20250904T010050Z/vmss-runcommand-nginx.json): both VMSS instances provisioned; NGINX `active` and returning 200 locally on the instance the run command targeted
- [diag-agw.json](evidence/20250904T010050Z/diag-agw.json), [diag-fw.json](evidence/20250904T010050Z/diag-fw.json), [diag-bastion.json](evidence/20250904T010050Z/diag-bastion.json): diagnostic settings bound
- [az-resource-list.txt](evidence/20250904T010050Z/az-resource-list.txt): a full resource-group inventory

## Deploy (Mac)

```bash
brew install azure-cli terraform ansible jq
az login && az account set --subscription "YOUR_SUBSCRIPTION"

# One-time: remote Terraform state in Azure
./scripts/bootstrap-state.sh p7state eastus

cd terraform
cp tfvars.example terraform.tfvars   # then edit it
export TF_VAR_ssh_public_key="$(cat ~/.ssh/id_rsa.pub)"
terraform init -backend-config=backend.hcl
terraform fmt -recursive && terraform validate
terraform plan -out plan.tfplan && terraform apply plan.tfplan

APPGW_IP="$(terraform output -raw appgw_public_ip)"
curl -I "http://$APPGW_IP"   # expect 200 OK
```

Update the web content without SSH:

```bash
cd ../ansible
ansible-galaxy collection install -r collections/requirements.yml
export AZURE_SUBSCRIPTION_ID="$(az account show --query id -o tsv)"
ansible-playbook playbooks/site.yml -e "content_version=$(date +%s)"
```

## Incident playbook (quick)

- **5xx spike:** check the App Gateway WAF logs in Log Analytics, validate the health probe, scale the VMSS if needed.
- **Egress blocked:** check the Azure Firewall logs and confirm the route table on the spoke subnets.
- **Host issue:** roll a content change with the Ansible job, or run a script through the VMSS extension.

## Teardown

```bash
cd terraform && terraform destroy
```
