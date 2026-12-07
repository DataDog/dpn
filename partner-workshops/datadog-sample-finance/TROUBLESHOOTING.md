# Meridian Financial — Troubleshooting

Work through the layers **in order**. A failure in an early layer often shows up as a confusing symptom later (e.g. a Keycloak secret mismatch looks like "no traces in APM"). Confirm each layer is healthy before you investigate the next.

```
Infrastructure → Application → Identity → Instrumentation → Telemetry → Backend
```

## Symptom → layer

| Symptom | Start at |
|---|---|
| Pod won't start | 1 — Infrastructure |
| `/health` fails or times out | 2 — Application |
| `401` / `invalid_client_credentials` | 3 — Identity |
| No traces in APM at all | 4 — Instrumentation |
| One service traced, another not | 4 — Instrumentation (that pod's init containers) |
| Traces stop randomly | 5 — Telemetry (Agent pod on that node) |
| Data sent but nothing in the Datadog UI | 6 — Backend |
| `terraform plan`/`apply` fails before any resource changes | 6 — Backend |

---

## 1 — Infrastructure

```bash
kubectl get nodes
kubectl get pods -n finance                  # 12 pods Running
kubectl get pods -n datadog                  # Agent DaemonSet + Cluster Agent Running
kubectl get events -n finance --sort-by='.lastTimestamp' | tail -20
```

**Expected:** all nodes `Ready`, all pods `Running`. Do not continue until they are.

- **Pending** → not enough CPU/memory (local) or node group still scaling (EKS).
- **CrashLoopBackOff** → `kubectl logs -n finance <pod> --previous`. Datadog Operator issues: [deploy/kubernetes/datadog/README.md](./deploy/kubernetes/datadog/README.md).
- **ImagePullBackOff** (local) → image not loaded. Run `make load-images` (kind, k3d, minikube, Colima only).

## 2 — Application

```bash
kubectl port-forward svc/gateway-api 8080:8080 -n finance &
curl -s http://localhost:8080/health
```

**Expected:** `200`.

- **500** → read the failing service's logs (`kubectl logs -n finance deploy/<service>`). Usually an application bug, not Datadog.
- **Init container stuck** → `kubectl logs -n finance <pod> -c wait-for-postgres` (or `wait-for-activemq`).
- **STOMP messages never reach a consumer** → broker address mismatch (`anycastPrefix`/`multicastPrefix`). See [activemq-broker-config.yaml](./deploy/kubernetes/base/infrastructure/activemq-broker-config.yaml).

## 3 — Identity

```bash
kubectl get secret app-secrets -n finance \
  -o jsonpath='{.data.keycloak-client-secret}' | base64 -d
```

**Expected:** the real secret. Use it as `KEYCLOAK_CLIENT_SECRET` if you run `scripts/*.py` from your laptop.

- **401 `invalid_client_credentials`** → caller uses the wrong secret. The in-cluster `traffic-generator` reads it automatically. Laptop scripts must export it (not the `REPLACE_WITH_SECRET` default).
- **Browser login redirects to the wrong host** → `KEYCLOAK_PUBLIC_URL` in `app-config` does not match the URL you use. See [README — Credentials](./README.md#credentials).
- **Missing spans** → confirm auth first. A request that returns `401` never produces the expected span. The span is a symptom, not the cause.

## 4 — Instrumentation

```bash
kubectl get pod -n finance -l app=gateway-api \
  -o jsonpath='{.items[0].spec.initContainers[*].name}'
# Expected: datadog-lib-python-init datadog-init-apm-inject
kubectl get pod -n finance -l app=gateway-api \
  -o jsonpath='{.items[0].metadata.labels.admission\.datadoghq\.com/enabled}'
# Expected: true
```

**Expected:** Single Step init containers and the `admission.datadoghq.com/enabled: "true"` label present (only after `make instrument`).

- **Init containers missing, no error** → the Admission Controller did not inject. The webhook uses `failurePolicy: Ignore`, so pods start anyway. See [INSTRUMENTATION.md — Admission Controller](./INSTRUMENTATION.md#admission-controller-injection-not-working).
- **EKS only** → control plane cannot reach the Cluster Agent webhook on port 8000. Check the `ingress_cluster_8000_datadog_admission_webhook` rule in `deploy/terraform/aws/main.tf`.
- **Patch failure** (`.rej` files, `patch` errors on `make instrument`, `make dbm`, `make security`) → run the matching reverse target (`make uninstrument`, `make undbm`, `make unsecurity`), then re-run the stage. Details per stage: [INSTRUMENTATION.md](./INSTRUMENTATION.md).

## 5 — Telemetry

```bash
kubectl exec -n finance deploy/gateway-api -- env | grep DD_AGENT_HOST
kubectl exec -n datadog daemonset/datadog-agent -c trace-agent -- \
  agent status | grep -A5 "Traces received"
```

**Expected:** `DD_AGENT_HOST` resolves to the node IP (Downward API `status.hostIP`), and the Agent reports received traces.

- **`DD_AGENT_HOST` wrong or `localhost`** → check the pod spec env, not the app code.
- **Traces lost only from pods on one node** → the Agent pod on that node is not `Running`. Compare `kubectl get pods -n datadog -o wide` with the pod's node.
- **Agent check errors** → `kubectl exec -n datadog daemonset/datadog-agent -c agent -- agent status`. `no valid instances` → review `deploy/kubernetes/datadog/checks/`. `authentication failed` → fix credentials in `datadog-secret`.

## 6 — Backend

```bash
curl -s "https://api.datadoghq.com/api/v1/validate" -H "DD-API-KEY: ${DD_API_KEY}"
# Expected: {"valid":true}
```

- **`{"valid":false}`** → wrong `DD_API_KEY`, or you used the Application Key **ID** instead of the **value** for `DD_APP_KEY`. See [README — Prerequisites](./README.md#prerequisites).
- **Data reaches the Agent but not the UI** → `DD_SITE` does not match your org (`datadoghq.com`, `datadoghq.eu`, `us3.datadoghq.com`, …). Check the Agent config and `deploy/terraform/datadog/staging.tfvars`.
- **Terraform provider schema error** → provider version drift. Pin it in `deploy/terraform/datadog/main.tf`.
- **`Failed to read variables file`** → run through `make tf-plan-dd` / `make tf-apply-dd`. They create `staging.tfvars` from the example on first use.
