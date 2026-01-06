# DreamFactory Azure Marketplace - Kubernetes Manifests

This repository contains Kubernetes manifests for deploying DreamFactory via Azure Marketplace using Flux GitOps.

## Repository Structure

```
.
├── kustomization.yaml    # Flux entry point
├── namespace.yaml        # dreamfactory namespace
├── configmap.yaml        # Static configuration
├── secret.yaml           # Sensitive data (injected by Flux)
├── deployment.yaml       # DreamFactory application
└── service.yaml          # LoadBalancer service
```

## How It Works

1. **Customer deploys from Azure Marketplace**
   - ARM template creates AKS, MySQL, Redis
   - Flux extension is automatically installed on AKS
   - Flux is configured to sync from this Git repository

2. **Flux syncs manifests**
   - Pulls the latest manifests from `main` branch
   - Substitutes variables (DB credentials, Redis password, etc.) from ARM template
   - Applies manifests to AKS cluster

3. **DreamFactory deploys automatically**
   - Namespace is created
   - Secrets and ConfigMaps are applied
   - Deployment creates DreamFactory pods
   - LoadBalancer service exposes DreamFactory publicly

## Variable Substitution

The following variables are substituted by Flux from the ARM template deployment:

- `${MYSQL_HOST}` - MySQL server FQDN
- `${MYSQL_USER}` - MySQL admin username
- `${MYSQL_PASSWORD}` - MySQL admin password
- `${MYSQL_DB}` - MySQL database name
- `${REDIS_HOST}` - Redis hostname
- `${REDIS_PORT}` - Redis SSL port
- `${REDIS_PASSWORD}` - Redis primary key
- `${LICENSE_KEY}` - DreamFactory license key (optional)

## Accessing DreamFactory

After deployment completes (typically 5-10 minutes):

```bash
# Get AKS credentials
az aks get-credentials --resource-group <rg-name> --name <aks-name>

# Check deployment status
kubectl get pods -n dreamfactory

# Get LoadBalancer IP
kubectl get svc -n dreamfactory

# Access DreamFactory
# Navigate to http://<EXTERNAL-IP> in your browser
```

## Updating Manifests

To update the DreamFactory deployment:

1. Edit the desired manifest files in this repository
2. Commit and push to the `main` branch
3. Flux will automatically detect changes and reconcile within 1 minute

## Support

For issues with the Azure Marketplace deployment, contact DreamFactory support or file an issue in this repository.

## License

This configuration is provided as part of the DreamFactory Azure Marketplace offering.
