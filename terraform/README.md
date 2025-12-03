# Terraform - Azure AKS & ACR Infrastructure

This Terraform configuration creates:
- Azure Resource Group
- Azure Container Registry (ACR)
- Azure Kubernetes Service (AKS) cluster
- Role assignment to allow AKS to pull images from ACR

## Prerequisites

1. [Terraform](https://www.terraform.io/downloads.html) >= 1.0
2. [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
3. An Azure subscription

## Quick Start

### 1. Login to Azure

```bash
az login
az account set --subscription "Your Subscription Name or ID"
```

### 2. Initialize Terraform

```bash
cd terraform
terraform init
```

### 3. Configure Variables (Optional)

Copy the example file and customize:

```bash
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` with your preferred values. **Important:** The ACR name must be globally unique!

### 4. Review the Plan

```bash
terraform plan
```

### 5. Apply the Configuration

```bash
terraform apply
```

Type `yes` when prompted to create the resources.

### 6. Get the Outputs

After successful deployment:

```bash
# View all outputs
terraform output

# Get kubectl credentials
terraform output -raw kube_config_command

# Run the command to configure kubectl
az aks get-credentials --resource-group rg-aks-demo --name aks-demo-cluster

# Get ACR credentials for GitHub secrets
terraform output -raw acr_admin_username
terraform output -raw acr_admin_password
```

## Configure GitHub Actions

After running Terraform, update your `.github/workflows/deploy.yml` with the output values:

```yaml
env:
  AZURE_CONTAINER_REGISTRY: <acr_name from output>
  CONTAINER_NAME: custom2aksnginxapp1
  RESOURCE_GROUP: <resource_group_name from output>
  CLUSTER_NAME: <aks_cluster_name from output>
```

### GitHub Secrets Required

1. **AZURE_CREDENTIALS**: Create a service principal:
   ```bash
   az ad sp create-for-rbac --name "github-actions-sp" \
     --role contributor \
     --scopes /subscriptions/{subscription-id}/resourceGroups/rg-aks-demo \
     --sdk-auth
   ```

2. **ACR_USERNAME**: Get from `terraform output -raw acr_admin_username`

3. **ACR_PASSWORD**: Get from `terraform output -raw acr_admin_password`

## Update Kubernetes Manifest

Update `kube-manifests/01-Deployment-and-LoadBalancer-Service.yml` with your ACR name:

```yaml
image: <your-acr-name>.azurecr.io/custom2aksnginxapp1
```

## Cost Estimation

With default settings (Basic ACR + 2x Standard_B2s nodes):
- **ACR Basic**: ~$5/month
- **AKS**: Control plane is free, you pay for the VMs
- **2x Standard_B2s VMs**: ~$30-40/month

**Total**: ~$35-45/month

To reduce costs:
- Use 1 node instead of 2
- Use smaller VMs like Standard_B2s
- Delete resources when not in use

## Clean Up

To destroy all resources:

```bash
terraform destroy
```

Type `yes` when prompted.

## Troubleshooting

### ACR name already taken
ACR names must be globally unique. Change `acr_name` in your `terraform.tfvars`.

### Insufficient permissions
Ensure your Azure account has Contributor access to the subscription or resource group.

### Kubernetes version not available
List available versions:
```bash
az aks get-versions --location eastus --output table
```

### VM size not available
List available VM sizes:
```bash
az vm list-sizes --location eastus --output table
```
