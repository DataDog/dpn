# AWS EKS — Keycloak certificate & URL details

Reference for the [Run on AWS EKS](./README.md#run-on-aws-eks) section. You only need this file for custom domains (Option C) or to fix a deployment where `FE_URL` / `DASH_URL` were not exported.

---

## Option C — custom domain, DNS managed elsewhere

The validation records do not exist until Terraform requests the certificate, so this is a loop:

1. During `make tf-apply-aws` the certificate is created and stays `PENDING_VALIDATION`, even though the overall apply may not finish.
2. Fetch the pending validation data (works whether or not the certificate has finished validating):
   ```bash
   cd deploy/terraform/aws && terraform output -json acm_validation_records
   ```
   For each entry, add a **CNAME** record: name = `cname_name`, value = `cname_value` (TTL 300 is fine). There is one entry for `domain_name` and one for `www.<domain_name>` (always requested as a SAN). Ignore `www.` if you don't use it, but the record must still exist for the certificate to validate.
3. Add the record that routes traffic: a **CNAME** (or ALIAS/ANAME if your provider supports one at the zone apex and `domain_name` *is* the apex) pointing `domain_name` at the NLB hostname:
   ```bash
   terraform output -raw frontend_lb_dns_name
   ```
4. Re-run `make tf-apply-aws`. Terraform waits up to 10 minutes for ACM to see the CNAME and issue the certificate. If it times out because DNS has not propagated, run `make tf-apply-aws` again once the record is live.

> Option B (Route 53 zone in the same AWS account) needs none of this — Terraform creates the certificate, the validation records and the `domain_name` → NLB alias automatically.
>
> Full reference: `deploy/terraform/aws/variables.tf` (`domain_name` / `route53_zone_id`).

---

## Why `FE_URL` / `DASH_URL` matter

Keycloak's Service is ClusterIP-only, so the app must be told Keycloak's externally reachable URL, and the Keycloak client's allowed origins must include it. With `FE_URL` / `DASH_URL` exported **before** `make deploy-k8s-eks`, the target:

- patches `KEYCLOAK_PUBLIC_URL` into `app-config` before Keycloak's Deployment is applied, and
- templates the client's `redirectUris` / `webOrigins` into the realm-import ConfigMap before Keycloak's first boot.

Login then works immediately. The only manual step left is accepting the browser certificate warning on Option A (self-signed).

---

## Fix: you forgot to export `FE_URL` / `DASH_URL`

If `make deploy-k8s-eks` ran without them, the app has `localhost`-only values and dashboard login fails with `NetworkError when attempting to fetch resource`.

> **Never use `frontend_url` for `FE_URL`.** nginx proxies Keycloak only on its own dedicated listener(s), not on the dashboard's. See the routing table in `deploy/kubernetes/base/services/frontend.yaml`.

### 1. Patch the live cluster

**Option A (self-signed):**
```bash
FE_URL=$(cd deploy/terraform/aws && terraform output -raw frontend_keycloak_https_url)
kubectl patch configmap app-config -n finance --type=merge -p "{\"data\":{\"KEYCLOAK_PUBLIC_URL\":\"$FE_URL\"}}"
sed "s|https://localhost:30443|$FE_URL|g" frontend-stub/index.html > /tmp/finance-index.html
kubectl create configmap frontend-dashboard --from-file=index.html=/tmp/finance-index.html -n finance --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deployment/keycloak deployment/frontend -n finance
```

**Option B or C (custom domain):**
```bash
FE_URL=$(cd deploy/terraform/aws && terraform output -raw frontend_keycloak_acm_url)
kubectl patch configmap app-config -n finance --type=merge -p "{\"data\":{\"KEYCLOAK_PUBLIC_URL\":\"$FE_URL\"}}"
sed "s|https://localhost:30443|$FE_URL|g" frontend-stub/index.html > /tmp/finance-index.html
kubectl create configmap frontend-dashboard --from-file=index.html=/tmp/finance-index.html -n finance --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deployment/keycloak deployment/frontend -n finance
```

### 2. Patch the Keycloak client's allowed origins

CORS allow-listing, unrelated to the certificate — required for every option. `FE_URL` must still be set from step 1.

```bash
kubectl rollout status deployment/keycloak -n finance --timeout=120s
DASH_URL=$(cd deploy/terraform/aws && terraform output -raw frontend_url)
KC_POD=$(kubectl get pod -n finance -l app=keycloak -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n finance "$KC_POD" -- /opt/keycloak/bin/kcadm.sh config credentials --server http://localhost:8080 --realm master --user admin --password 'Finance@Admin2025!'
CLIENT_ID=$(kubectl exec -n finance "$KC_POD" -- /opt/keycloak/bin/kcadm.sh get clients -r finance -q clientId=finance-gateway --fields id --format csv --noquotes)
kubectl exec -n finance "$KC_POD" -- /opt/keycloak/bin/kcadm.sh update "clients/$CLIENT_ID" -r finance \
  -s "redirectUris=[\"http://localhost:30080/*\",\"https://localhost:30443/*\",\"http://gateway-api:8080/*\",\"$DASH_URL/*\",\"$FE_URL/*\"]" \
  -s "webOrigins=[\"http://localhost:30080\",\"https://localhost:30443\",\"http://gateway-api:8080\",\"$DASH_URL\",\"$FE_URL\"]"
```

> ⚠️ **This patch is ephemeral.** It changes the running realm in memory only. Keycloak runs in `start-dev` mode with an in-process H2 database (see `deploy/kubernetes/base/infrastructure/keycloak.yaml`), so **any** Keycloak pod restart resets it to the static import file's `localhost`-only origins. Restarts include:
> - `kubectl rollout restart deployment/keycloak`
> - `make tags` / `instrument` / `security` / `dbm` redeploys (they can cycle Keycloak)
> - node replacement or a pod crash
>
> If login starts failing with `Failed to fetch` after working before, re-run this patch. To avoid it entirely, export `FE_URL` / `DASH_URL` before `make deploy-k8s-eks`.
