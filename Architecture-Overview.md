# Architecture Overview

The GTM platform is a **Ruby on Rails 6.1** web application running in containers on **Azure Kubernetes Service (AKS)**. Infrastructure is defined in **Terraform** (run in Terraform Cloud) and the app is deployed with a **Helm** chart.

## Diagram

```mermaid
flowchart LR
    U[User's browser] -->|HTTPS| DNS[Azure DNS<br/>dev.grassrootstech.io]
    DNS --> ING[ingress-nginx<br/>TLS from cert-manager<br/>Let's Encrypt]
    subgraph AKS[Azure Kubernetes Service - namespace gtm]
        ING --> SVC[Service gtm-app-web]
        SVC --> WEB[Rails web pods<br/>Puma]
        CSI[Secrets Store CSI driver] -.->|mounts secrets| WEB
    end
    ACR[Azure Container Registry] -.->|image pull| WEB
    CSI -.->|workload identity| KV[Azure Key Vault]
    WEB --> PG[(Azure Database for<br/>PostgreSQL Flexible Server)]
    WEB --> RD[(Azure Managed Redis)]
    WEB --> FILES[(Azure Files<br/>uploaded images)]
    WEB --> STRIPE[Stripe<br/>payments]
    WEB --> SG[SendGrid<br/>email]
    WEB --> RC[Google reCAPTCHA]
    WEB --> RB[Rollbar<br/>error tracking]
```

## Components

| Component | What it does | Notes for support |
|---|---|---|
| Azure DNS | Resolves `dev.grassrootstech.io` to the ingress public IP | Prod will use the apex domain later |
| ingress-nginx | Front door; routes HTTPS traffic to the app | Upload size limit is 25 MB (`proxy-body-size`) |
| cert-manager | Gets and renews TLS certificates from Let's Encrypt | Cert problems show up as browser security warnings |
| Rails web pods | The application itself (Puma web server) | Deployment `gtm-app-web`; health check path is `/` |
| Azure Container Registry | Stores the app's Docker images | A bad image tag causes `ImagePullBackOff` |
| Key Vault + CSI driver | Holds secrets; the CSI driver mounts them into pods as env vars | Pods authenticate with **workload identity**, no passwords in the chart |
| PostgreSQL Flexible Server | Main database | Can be **stopped** to save cost; the app fails if it is stopped |
| Azure Managed Redis | Cache and session/job store | Cannot be stopped; bills until deleted |
| Azure Files | Persistent storage for uploaded photos | Mounted as a volume, survives pod restarts |
| Stripe | Card payments, Buyer Fee collection | Never retry a failed charge by hand |
| SendGrid | Transactional email (sign-up, receipts) | API key lives in Key Vault |
| reCAPTCHA | Bot protection on sign-up and login | Missing keys break the login page |
| Rollbar | Error tracking | First place to look for a 500 error |

## Environments

| Environment | URL | Status |
|---|---|---|
| dev | `dev.grassrootstech.io` | Live; stopped between work sessions to save cost |
| uat | `uat.grassrootstech.io` | Planned (after CI/CD) |
| prod | `grassrootstech.io` | Planned; separate cluster and subscription |

## How a change gets deployed

1. Code is merged to the main branch in GitHub.
2. A Docker image is built and pushed to Azure Container Registry.
3. `helm upgrade` rolls out the new image to the `gtm-app-web` deployment.
4. Kubernetes replaces pods one at a time; if the new pod fails its health check, the old one keeps serving.
5. Rollback: `helm rollback gtm-app` returns to the previous release.

## Cost controls

Dev is stopped when nobody is working on it:

- Stop: `az aks stop` and `az postgres flexible-server stop`. Data is kept.
- Start: the same commands with `start`. Allow about 5–10 minutes.
- **Do not** use `terraform destroy` to save money. It deletes the database and uploaded files.
