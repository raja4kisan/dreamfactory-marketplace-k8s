# Quick Start: Git Setup for Kubernetes Manifests

## Initialize Git Repository (if not already done)

```powershell
# Navigate to manifest directory
cd e:\Docker\dreamfactory-marketplace-k8s

# Initialize Git repository
git init

# Add GitHub remote (your repository)
git remote add origin https://github.com/Nippucsharptek/dreamfactory-marketplace-k8s.git

# Add all manifest files
git add .

# Commit
git commit -m "Initial commit: Flux-based Kubernetes manifests for DreamFactory"

# Push to GitHub
git branch -M main
git push -u origin main
```

## Verify on GitHub

Visit: https://github.com/Nippucsharptek/dreamfactory-marketplace-k8s

You should see:
- ✅ kustomization.yaml
- ✅ namespace.yaml
- ✅ configmap.yaml
- ✅ secret.yaml
- ✅ deployment.yaml
- ✅ service.yaml
- ✅ README.md

## Done!

Your manifests are now ready for Flux to sync during customer deployments.
