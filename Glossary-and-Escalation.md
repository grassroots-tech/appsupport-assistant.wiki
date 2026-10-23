# Glossary and Escalation

## Glossary

| Term | Plain-English meaning |
|---|---|
| AKS | Azure Kubernetes Service: Microsoft's managed Kubernetes, where the app's containers run |
| Pod | One running copy of the app container |
| Deployment | Tells Kubernetes how many pods to run and which image to use |
| Ingress | The front door that routes web traffic into the cluster |
| Helm | A package manager for Kubernetes; our app is deployed as the `gtm-app` Helm release |
| Key Vault | Azure's secret store (passwords, API keys) |
| Workload identity | Lets a pod prove who it is to Azure without a stored password |
| CSI driver | The add-on that mounts Key Vault secrets into pods |
| CrashLoopBackOff | A pod keeps starting, crashing and restarting |
| ImagePullBackOff | Kubernetes can't download the container image |
| Terraform | Infrastructure-as-code tool that creates the Azure resources |
| Buyer Fee | $2–4 added to purchases by buyers outside the community; it funds community projects |
| Community Business | A business owned within the community, with a storefront on GTM |
| Ally Business | An outside business that supports the community through a storefront |
| RCA | Root Cause Analysis: the write-up after an incident explaining why it happened |
| SLI / SLO | Service Level Indicator (what we measure) / Objective (the target we promise) |

## Severity levels

| Severity | Meaning | Example | Response |
|---|---|---|---|
| SEV1 | Site down or payments broken for everyone | Cluster stopped during a demo | Immediately; escalate now |
| SEV2 | Major feature broken, workaround exists | Login 500 error | Within 1 hour |
| SEV3 | Minor issue, few users | One upload too large | Next business day |

## Escalation path

1. **App Support (you):** follow the [[Troubleshooting Runbook]]. Gather the pod status, the logs and the time it started.
2. **Platform / SRE on-call:** infrastructure problems (cluster, Key Vault, DNS, certificates).
3. **Application engineering:** code errors in Rollbar, data fixes.
4. **Payments:** any Stripe charge problem goes to the engineering lead before anyone contacts the buyer.

## What to include when you escalate

- What the user saw, and when it started (with time zone)
- What changed recently (a deploy? a config change?)
- What you checked, and the output
- Severity, and how many users are affected
