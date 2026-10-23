# Troubleshooting Runbook

Every entry follows **Symptom → Check → Fix → Prevent**. These are real issues seen on the GTM dev environment.

Start every incident with the triage order: **Is it up? → What changed? → What do the logs say?**

```bash
kubectl get nodes
kubectl get pods -n gtm
kubectl logs deploy/gtm-app-web -n gtm --tail=100
```

## Site is completely down

- **Symptom:** browser says the site can't be reached or times out.
- **Check:** `kubectl get nodes`. If it errors or shows nothing, the cluster may be stopped. Check whether PostgreSQL is stopped too.
- **Fix:** start the cluster, then the database: `az aks start` and `az postgres flexible-server start`. Wait 5–10 minutes, then check `kubectl get pods -n gtm`.
- **Prevent:** dev is stopped on purpose to save cost. Announce before demos and start it 15 minutes early.

## Pod stuck in CrashLoopBackOff

- **Symptom:** `kubectl get pods -n gtm` shows `CrashLoopBackOff` and the restart count keeps climbing.
- **Check:** `kubectl logs <pod> -n gtm --previous` shows why the last start died. The most common cause is a **missing environment variable / secret**.
- **Fix:** add the missing secret to Key Vault, add its name to the Helm chart's secret list, then `helm upgrade`.
- **Prevent:** keep the chart's secret list and the app's required env vars in sync, and check them in CI.

## Login page shows 500 error: "No site key specified"

- **Symptom:** the login or sign-up page returns a 500 error; Rollbar shows `ActionView::Template::Error (No site key specified.)`.
- **Check:** the reCAPTCHA keys (`RECAPTCHA_SITE_KEY`, `RECAPTCHA_SECRET_KEY`) are missing from the pod's environment.
- **Fix:** add both keys to Key Vault and the chart's secret list, then redeploy.
- **Prevent:** every third-party key the app reads must be in the chart's secret list.

## Key Vault access denied (403 / ForbiddenByRbac)

- **Symptom:** `az keyvault secret list` or a pod's secret mount fails with `ForbiddenByRbac`.
- **Check:** was the role assignment just made? Azure RBAC takes about **2 minutes** to propagate.
- **Fix:** wait 2 minutes and retry. If it still fails, confirm the role is assigned to the right identity. Terraform Cloud runs as its own service principal, not as you.
- **Prevent:** grant human access explicitly in Terraform. Don't assume whoever ran Terraform has access.

## Deploy fails: no matches for kind "SecretProviderClass"

- **Symptom:** `helm upgrade` fails with `no matches for kind "SecretProviderClass"`.
- **Check:** the Secrets Store CSI driver add-on isn't enabled on the cluster.
- **Fix:** enable the Key Vault secrets provider add-on on AKS, then re-run the deploy.
- **Prevent:** verify the cluster prerequisites in step 0 of every deploy runbook.

## Pod stuck in ImagePullBackOff

- **Symptom:** a new pod never starts; its status is `ImagePullBackOff`.
- **Check:** `kubectl describe pod <pod> -n gtm`. Look for a wrong image tag or a missing registry permission.
- **Fix:** push the image with the expected tag, or correct the tag in the Helm values and redeploy.
- **Prevent:** deploy by immutable git-SHA tags, not `latest`.

## Photo upload fails: 413 Request Entity Too Large

- **Symptom:** a user's photo upload fails right away with a 413 error.
- **Check:** the file is over 25 MB, which is the ingress limit (`proxy-body-size`).
- **Fix:** ask the user to resize the image. Only raise the limit if there's a business reason.
- **Prevent:** show the size limit on the upload form.

## Command not found: helm (or kubectl, az, terraform)

- **Symptom:** a runbook step fails with `command not found`.
- **Check:** run `az version && kubectl version --client && terraform version && docker --version && helm version`.
- **Fix:** install the missing tool (on macOS: `brew install helm`).
- **Prevent:** run that toolchain check as step 0 before any deploy.

## Bad release: roll back

- **Symptom:** errors started right after a deploy.
- **Check:** `helm history gtm-app -n gtm` shows the recent releases.
- **Fix:** `helm rollback gtm-app -n gtm` returns to the previous release. Confirm the pods are healthy, then investigate.
- **Prevent:** roll back first, debug second. Restore service before finding the root cause.
