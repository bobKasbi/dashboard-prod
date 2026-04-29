# Dashboard (PROD)

This repository contains the **production Helm chart** for deploying the Dashboard application.

## Purpose

- Helm-only repository
- No Angular source code
- No build/test pipeline
- Uses pre-built images from DEV pipeline

## Structure

- `helm/dashboard/` → Helm chart
- `values.yaml` → example configuration (sanitized)

## Deployment

```bash
helm upgrade --install dashboard-prod ./helm/dashboard -f values.yaml
```

## Notes

- Replace values in `values.yaml` according to your environment
- Do not store secrets in this repository
