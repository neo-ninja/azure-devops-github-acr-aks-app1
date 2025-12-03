# GitHub Actions Setup for AKS Deployment

This guide will help you configure GitHub Actions to automatically build and deploy your application to Azure Kubernetes Service (AKS).

## Prerequisites

- Azure subscription
- Azure Container Registry (ACR)
- Azure Kubernetes Service (AKS) cluster
- GitHub repository

## Setup Instructions

### 1. Update Workflow Environment Variables

Edit `.github/workflows/deploy.yml` and update these values:

```yaml
env:
  AZURE_CONTAINER_REGISTRY: aksdevopsacr  # Your ACR name
  CONTAINER_NAME: custom2aksnginxapp1     # Your image name
  RESOURCE_GROUP: your-resource-group     # Your Azure resource group
  CLUSTER_NAME: your-aks-cluster          # Your AKS cluster name
```

### 2. Create Azure Service Principal

Run this command in Azure CLI to create a service principal:

```bash
az ad sp create-for-rbac --name "github-actions-sp" \
  --role contributor \
  --scopes /subscriptions/{subscription-id}/resourceGroups/{resource-group} \
  --sdk-auth
```

This will output JSON credentials. Copy the entire JSON output.

### 3. Get ACR Credentials

Get your ACR username and password:

```bash
# Enable admin user on ACR (if not already enabled)
az acr update -n aksdevopsacr --admin-enabled true

# Get credentials
az acr credential show --name aksdevopsacr
```

### 4. Configure GitHub Secrets

Go to your GitHub repository → Settings → Secrets and variables → Actions, and add these secrets:

1. **AZURE_CREDENTIALS**: Paste the entire JSON output from step 2
2. **ACR_USERNAME**: Your ACR username from step 3
3. **ACR_PASSWORD**: Your ACR password from step 3

### 5. Configure AKS to Pull from ACR

Attach your ACR to your AKS cluster:

```bash
az aks update -n your-aks-cluster -g your-resource-group --attach-acr aksdevopsacr
```

### 6. Verify Kubernetes Manifest

Ensure your `kube-manifests/01-Deployment-and-LoadBalancer-Service.yml` uses the correct image path:

```yaml
image: aksdevopsacr.azurecr.io/custom2aksnginxapp1
```

The GitHub Actions workflow will automatically update this with the specific image tag during deployment.

## How It Works

The GitHub Actions workflow will:

1. **Trigger**: Automatically run on push to `main` branch or manual trigger
2. **Build**: Build your Docker image from the Dockerfile
3. **Push**: Push the image to ACR with both the git SHA and `latest` tags
4. **Deploy**: Deploy the updated image to your AKS cluster using the Kubernetes manifests

## Manual Trigger

You can manually trigger the workflow:
1. Go to Actions tab in your GitHub repository
2. Select "Build and Deploy to AKS" workflow
3. Click "Run workflow"

## Monitoring

- View workflow runs in the Actions tab of your GitHub repository
- Check deployment status: `kubectl get deployments`
- Check service status: `kubectl get services`
- Get external IP: `kubectl get service app1-nginx-loadbalancer-service`

## Troubleshooting

### Authentication Issues
- Verify AZURE_CREDENTIALS secret is correctly formatted JSON
- Ensure service principal has contributor access to the resource group

### ACR Access Issues
- Verify ACR_USERNAME and ACR_PASSWORD secrets are correct
- Check that ACR admin user is enabled
- Verify AKS has pull permissions from ACR

### Deployment Issues
- Check AKS cluster is running: `az aks show -n your-aks-cluster -g your-resource-group`
- Verify kubectl context: `kubectl config current-context`
- Check pod status: `kubectl get pods`
- View pod logs: `kubectl logs <pod-name>`

## Alternative: Using Managed Identity (Recommended for Production)

For production, consider using managed identity instead of service principal credentials:

1. Enable managed identity on AKS
2. Grant ACR pull permission to the managed identity
3. Update the workflow to use managed identity authentication

## Next Steps

- Add environment-specific deployments (dev, staging, prod)
- Implement pull request preview environments
- Add automated testing before deployment
- Set up monitoring and alerting
