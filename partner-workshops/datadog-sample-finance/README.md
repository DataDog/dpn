# Meridian Financial — Datadog Observability Sample App

A hands-on observability learning environment built on a realistic financial platform, modeling the fictional customer **Meridian Financial**. Six microservices spanning Python, Java, Node.js and Go — pre-wired for Datadog but shipping with all instrumentation **commented out**, so you enable each layer progressively.

> Something not working? See **[TROUBLESHOOTING.md](./TROUBLESHOOTING.md)** — a layer-by-layer diagnostic model instead of chasing symptoms.

**Three paths:**

1. [Run and stop locally](#run-locally)
2. [Instrument the code](#instrument-the-code)
3. [Run on AWS EKS](#run-on-aws-eks)

Run `make help` any time for the full target list.

---

## Prerequisites

```bash
brew install kubectl helm terraform
kubectl version --client && helm version && terraform version   # Terraform >= 1.5
```

Terraform is needed on **every** path: it also applies the Datadog resources (`make tf-apply-dd`), wherever the app runs.

**Kubernetes** — pick one:

| Where | Setup | Notes |
|---|---|---|
| **Docker Desktop** | Settings → Kubernetes → Enable | Simplest. Local images are available automatically. |
| **Rancher Desktop** | https://rancherdesktop.io | Local images are available automatically. |
| **kind** | `brew install kind && kind create cluster` | Needs `make load-images`. |
| **k3d** | `brew install k3d && k3d cluster create finance` | Needs `make load-images`. |
| **minikube** | `brew install minikube && minikube start` | Needs `make load-images`. |
| **Colima** | `brew install colima && colima start --kubernetes` | Needs `make load-images`. |
| **AWS EKS** | AWS CLI ≥ 2.x + SSO profile (`aws configure sso`) | See [Run on AWS EKS](#run-on-aws-eks). |

**Datadog account** (needed from [Instrument the code](#instrument-the-code) onward — not for the first local run):

```bash
cp .env.example .env     # git-ignored — set DD_API_KEY and DD_APP_KEY
```

- API key: https://app.datadoghq.com/organization-settings/api-keys
- App key: https://app.datadoghq.com/organization-settings/application-keys

> If you have issue compiling with `make build` on a mac feel free to install buildx with `brew install buildx`

> ⚠️ **Use the Application Key value, not the Key ID.** The Application Keys list shows the **Key ID**. Click into the key (or use the copy icon on a newly created key) to get the **value**. The Key ID causes `401 Unauthorized` on every Terraform apply.

---

## Run locally

No Datadog key is needed for this step.

```bash
make build            # build all service images
make load-images      # kind / k3d / minikube / Colima only — no-op on Docker Desktop / Rancher Desktop
make deploy-k8s       # deploy the app + in-cluster traffic generator
```

**Check it works:**

```bash
kubectl get pods -n finance                           # all 12 pods Running
kubectl logs -n finance deploy/traffic-generator -f   # 200/201 responses, no 401 storms
```

Open **http://localhost:30080** and log in as `carol.admin` / `Finance@2025!`. See [Credentials](#credentials) for all users and URLs.

> **First login fails until you accept Keycloak's self-signed certificate.** Visit `https://localhost:30443` once, accept the browser warning (**Advanced → Proceed** in Chrome, **Advanced → Accept the Risk** in Firefox). Once per browser profile. See [Identity provider](#identity-provider).

> `401` / `invalid_client_credentials` in the traffic-generator logs? See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md).

### Stop locally

```bash
make undeploy-k8s     # remove the Finance app namespaces only
make teardown         # full reset — K8s resources, PVCs, Datadog Operator Helm release
```

Start fresh after `make teardown` 
```
make build && make deploy-k8s
```

### Traffic generator

The in-cluster `traffic-generator` starts with the app and runs continuously.

```bash
kubectl logs -n finance deploy/traffic-generator -f                       # watch
kubectl scale deployment traffic-generator --replicas=0 -n finance        # pause
kubectl scale deployment traffic-generator --replicas=1 -n finance        # resume
kubectl set env deployment/traffic-generator TRAFFIC_RATE=5 -n finance    # rate (req/s)
```

| Scenario | Weight | Path |
|---|---|---|
| Balance check (JWT) | 30 % | gateway-api → account-service |
| Payment initiation (JWT) | 25 % | gateway-api → transaction-service → ActiveMQ |
| Account lookup (direct) | 20 % | account-service → PostgreSQL |
| Health checks | 10 % | all three HTTP services |
| Error cases (404 / 401 / 422) | 15 % | various |

---

## Instrument the code

Instrumentation is layered and reversible. Everything is **commented out by default** — a fresh `make deploy-k8s` deploys the app with no Datadog signals. Full guide: **[INSTRUMENTATION.md](./INSTRUMENTATION.md)**.

### 1. Install the Agent

Needs `DD_API_KEY` / `DD_APP_KEY` in `.env`.

```bash
make deploy-k8s-dd    # Datadog Operator + Agent + Cluster Agent
```

```bash
kubectl get pods -n datadog    # Agent DaemonSet + datadog-cluster-agent Running
```

### 2. Enable stages

Run in this order (`make tags` **before** `make instrument`):

| Stage | Command | Adds | Undo |
|---|---|---|---|
| 1 | `make tags` | Unified Service Tagging + log–trace correlation | `make untag` |
| 2 | `make dbm` | Database Monitoring for PostgreSQL *(optional)* | `make undbm` |
| 3 | `make instrument` | APM custom spans, Single Step Instrumentation, Continuous Profiler, DSM/DJM | `make uninstrument` |
| 4 | `make dem` | Browser RUM + Session Replay *(optional)* | `make undem` |
| 5 | `make security` | ASM, CWS, CSPM *(optional)* | `make unsecurity` |
| any time | `make tf-apply-dd` | Monitors, SLOs, dashboard, synthetics, log pipeline | `make tf-destroy-dd` |

`make tf-apply-dd` needs only the `.env` keys and can run at any point. It is required before the Module 7 diagnosis lab.

### 3. Redeploy after a stage

A stage patches source files or manifests. **Nothing takes effect until you redeploy.**

| What changed | Local | EKS |
|---|---|---|
| App code / manifest env vars / labels (`tags`, `instrument`, `security`) | `make build && make load-images && make deploy-k8s` | `make build-ecr && make deploy-k8s-eks` |
| Agent-side config (`dbm`, `security`'s Agent half) | `kubectl apply -k deploy/kubernetes/datadog/agent && kubectl rollout restart daemonset/datadog-agent -n datadog` | same, with the EKS Agent overlay |
| Frontend only (`dem`) | Recreate the `frontend-dashboard` ConfigMap from `frontend-stub/index.html`, then `kubectl rollout restart deployment/frontend -n finance` | same, after patching the Keycloak public URL — see [AWS-KEYCLOAK.md](./AWS-KEYCLOAK.md) |
| Datadog resources (`tf-apply-dd`) | none — Terraform applies directly | none |

> Do not hand-edit patched files (`package.json`, manifests, source). Patches use `patch --forward` and silently skip hunks that no longer match. Reset with `make un<stage>` or `git checkout <file>`.

### 4. Check it works

```bash
kubectl exec -n datadog daemonset/datadog-agent -c trace-agent -- agent status | grep "Traces received"
```

Then open **APM > Services** in Datadog. All 6 services should appear within ~2 minutes, with a connected flame graph.

### Remove instrumentation

```bash
make tf-destroy-dd    # Datadog Terraform resources
make un<stage>        # each stage, see table above
```

> **Local log-index note:** the log index from `make tf-apply-dd` filters on `kube_cluster_name:finance-app`. A local cluster usually reports a different name, so local logs may not land in that index. APM, monitors, dashboard and synthetics work regardless.

> **Synthetics** cannot reach a local cluster unless you configure a private location.

---

## Run on AWS EKS

Same app, same Datadog stages. Only the cluster and image registry change.

### 1. Log in and configure

```bash
aws sso login --profile <profile>
cp deploy/terraform/aws/staging.tfvars.example deploy/terraform/aws/staging.tfvars
# edit aws_profile / region / cluster_name
```

### 2. Choose a Keycloak certificate

Decide **before** the first apply. It lives in `staging.tfvars` and cannot change without a re-apply.

| | **A — self-signed** (default) | **B — custom domain, Route 53 in this account** | **C — custom domain, DNS elsewhere** |
|---|---|---|---|
| `staging.tfvars` | leave `domain_name` empty | set `domain_name` + `route53_zone_id` | set `domain_name`, leave `route53_zone_id` empty |
| Extra setup | none | none — automated | DNS records, see [AWS-KEYCLOAK.md](./AWS-KEYCLOAK.md#option-c--custom-domain-dns-managed-elsewhere) |
| Result | Keycloak on `:8443`, self-signed — accept the browser warning once | Keycloak on `:9443`, trusted ACM cert | Keycloak on `:9443`, trusted ACM cert |

`domain_name` must be a domain you own. AWS cannot issue a public cert for its own `*.elb.<region>.amazonaws.com` hostname.

### 3. Create the cluster

```bash
make tf-plan-aws
make tf-apply-aws     # EKS, VPC, ECR, IAM, NLB — ~15–20 min
make tf-configure-kubectl && kubectl get nodes
```

Option C: this apply pauses on DNS validation — follow [AWS-KEYCLOAK.md](./AWS-KEYCLOAK.md#option-c--custom-domain-dns-managed-elsewhere), then re-run it.

### 4. Deploy the app

Export Keycloak's public URL **before** deploying, so login works on the first boot:

```bash
# Option A (self-signed)
export FE_URL=$(cd deploy/terraform/aws && terraform output -raw frontend_keycloak_https_url)
# Option B or C (custom domain) — use this line instead
# export FE_URL=$(cd deploy/terraform/aws && terraform output -raw frontend_keycloak_acm_url)

export DASH_URL=$(cd deploy/terraform/aws && terraform output -raw frontend_url)

eval "$(cd deploy/terraform/aws && terraform output -raw ecr_login_command)"
make build-ecr && make deploy-k8s-eks
```

Then open `$DASH_URL` and log in as in [Credentials](#credentials). On Option A, accept the self-signed certificate warning first.

> Login fails with `NetworkError when attempting to fetch resource`? You deployed without `FE_URL` / `DASH_URL`. Fix: [AWS-KEYCLOAK.md](./AWS-KEYCLOAK.md#fix-you-forgot-to-export-fe_url--dash_url).

### 5. Add Datadog

Same targets as local. `DD_API_KEY` / `DD_APP_KEY` are read from `.env`.

```bash
make deploy-k8s-dd
make tf-apply-dd
```

Then enable stages as in [Instrument the code](#instrument-the-code), using the EKS column of the redeploy table.

### Stop AWS

```bash
make tf-destroy-dd    # Datadog resources
make tf-destroy-aws   # EKS — single-pass destroy, handles EKS/ECR/Secrets Manager ordering
```

---

## Reference

### Architecture

```
                     ┌──────────────────────────────────────────────────────┐
                     │              traffic-generator (in-cluster)           │
                     │    Continuous realistic load — always running         │
                     └────────────────────────┬─────────────────────────────┘
                                              │
                     ┌────────────────────────▼─────────────────────────────┐
                     │                  NGINX (reverse proxy)                │
                     └────────────────────────┬─────────────────────────────┘
                                              │
                     ┌────────────────────────▼─────────────────────────────┐
                     │            gateway-api  (Python / FastAPI)            │
                     │          REST API · OIDC auth middleware · :8080      │
                     └──────────────────┬───────────────────┬───────────────┘
                                        │                   │
          ┌─────────────────────────────▼──┐   ┌───────────▼────────────────────┐
          │  account-service               │   │  transaction-service            │
          │  Java / Spring Boot · :8081    │   │  Node.js / Express · :8082      │
          │  Account CRUD · balance        │   │  Payment initiation · ledger    │
          └────────────────┬───────────────┘   └──────────┬─────────────────────┘
                           │  JMS → fraud.score.queue,     │  JMS → fraud.score.queue
                           │  alert.queue                  │
                           │                               │
                     ┌─────▼───────────────────────────────▼───────────────┐
                     │           ActiveMQ Artemis  (JMS 2.0 broker)         │
                     └────────────────┬──────────────────────┬──────────────┘
                                      │                      │
               ┌──────────────────────▼────┐    ┌───────────▼──────────────────┐
               │  fraud-detection (Python)  │    │  notification-service (Go)   │
               │  Async scoring consumer    │    │  Email / SMS stub consumer   │
               └───────────────────────────┘    └──────────────────────────────┘

                     ┌──────────────────────────────────────────────────────┐
                     │      batch-processor  (Java / Spring Batch)          │
                     │  Nightly reconciliation · end-of-day settlement       │
                     └──────────────────────────┬───────────────────────────┘
                                                │
                     ┌──────────────────────────▼───────────────────────────┐
                     │     PostgreSQL  (ledger DB)   Redis  (session cache)  │
                     └──────────────────────────────────────────────────────┘
```

![Meridian Financial sample app architecture](./docs/architecture-overview.png)

### Services

| Service | Language | Port | Role |
|---|---|---|---|
| `gateway-api` | Python (FastAPI) | 8080 | Public REST API, OIDC auth, request routing |
| `account-service` | Java (Spring Boot) | 8081 | Account CRUD, balance enquiry, JMS producer |
| `transaction-service` | Node.js (Express) | 8082 | Payment initiation, ledger write, JMS producer |
| `fraud-detection` | Python | — | Async fraud scoring, JMS consumer |
| `notification-service` | Go | — | Async email/SMS stubs, JMS consumer |
| `batch-processor` | Java (Spring Batch) | — | Nightly reconciliation and settlement |
| `traffic-generator` | Python | — | In-cluster continuous load generator |

| Component | Image | Purpose |
|---|---|---|
| PostgreSQL 15 | `postgres:15` | Primary ledger database |
| Redis 7 | `redis:7` | Session store and cache |
| ActiveMQ Artemis | `apache/activemq-artemis` | JMS 2.0 broker (mirrors IBM MQ / TIBCO patterns) |
| Keycloak 26 | `quay.io/keycloak/keycloak:26.0` | OIDC for gateway-api · SAML SSO for Datadog |
| NGINX | `nginx:1.25` | Reverse proxy · frontend dashboard |

### Directory layout

```
deploy/
  kubernetes/
    base/          K8s manifests shared by all targets
    datadog/       Datadog Agent overlay (Operator CRD, checks, secrets)
    overlays/eks/  Kustomize patches for EKS (ECR images, LoadBalancer)
  terraform/
    aws/           EKS + ECR + VPC + IAM + Secrets Manager
    datadog/       Monitors, SLOs, dashboard, synthetic tests
```

### Credentials

> **Development-only values.** Public sample defaults, set in `deploy/kubernetes/base/02-secrets.yaml`. No substitution is needed for the first run. Rotate everything before any staging or production use.

| Component | What | Value | Used by |
|---|---|---|---|
| PostgreSQL | database | `ledger` | account-service, batch-processor |
| PostgreSQL | user | `finance` | account-service, batch-processor |
| PostgreSQL | password | `finance_dev_password` | account-service, batch-processor |
| ActiveMQ Artemis | user | `admin` | all JMS producers/consumers |
| ActiveMQ Artemis | password | `artemis_dev_password` | all JMS producers/consumers |
| Keycloak | admin user | `admin` | Keycloak admin console |
| Keycloak | admin password | `Finance@Admin2025!` | Keycloak admin console |
| Keycloak | finance realm client | `finance-gateway` | gateway-api, frontend dashboard |
| Keycloak | client secret | `FuX1ZIddFs02LzJT-s5MZufplT7SzGmflb42_6P8VcI` | gateway-api, frontend dashboard |

**Datadog credentials** — set in `.env`, read by `make create-dd-secret`:

| Key | Where to get it |
|---|---|
| `DD_API_KEY` | https://app.datadoghq.com/organization-settings/api-keys |
| `DD_APP_KEY` | https://app.datadoghq.com/organization-settings/application-keys |
| `DATADOG_DBM_PASSWORD` | Password you choose for the PostgreSQL `datadog` monitoring user — see [`make dbm`](./INSTRUMENTATION.md#make-dbm) |

The `datadog-secret` K8s Secret (`datadog` namespace) is created by `make deploy-k8s-dd` — locally from `.env`, on EKS from AWS Secrets Manager. For GitOps, use the External Secrets Operator (manifest: `deploy/kubernetes/datadog/secrets/datadog-secrets.yaml`, docs: https://external-secrets.io/).

**Access URLs**

| What | URL | Notes |
|---|---|---|
| **Finance dashboard** | `http://localhost:30080` | Log in with a finance realm user below |
| **Keycloak admin console** | `https://localhost:30443/admin/master/console/#/finance` | `admin` / `Finance@Admin2025!` |
| **Keycloak account page** | `https://localhost:30443/realms/finance/account/` | Self-service page for realm users |
| **ActiveMQ console** | `kubectl port-forward svc/activemq-artemis 8161:8161 -n finance`, then `http://localhost:8161` | Not proxied through nginx |

On EKS, use `$DASH_URL` and `$FE_URL` from [step 4](#4-deploy-the-app) instead of `localhost`.

**Finance realm users** — all share the password **`Finance@2025!`**. Login redirects to Keycloak automatically.

| Username | Role | Dashboard capabilities |
|---|---|---|
| `alice.analyst` | `finance-analyst` | View accounts · Check balances · Read-only |
| `bob.trader` | `finance-trader` | Analyst + **Initiate payments / transfers** |
| `carol.admin` | `finance-admin` | Trader + **Make deposits** · **Approve/reject payments** · Create accounts |
| `dave.auditor` | `finance-auditor` | View accounts · Check balances · Read-only |
| `eve.compliance` | `finance-compliance` | View accounts · **Approve or reject pending payments** |

| Dashboard card | analyst | trader | admin | auditor | compliance |
|---|---|---|---|---|---|
| Account list | ✅ | ✅ | ✅ | ✅ | ✅ |
| Balance check | ✅ | ✅ | ✅ | ✅ | ✅ |
| Initiate payment | ❌ | ✅ | ✅ | ❌ | ❌ |
| Initiate transfer | ❌ | ✅ | ✅ | ❌ | ❌ |
| Make deposit | ❌ | ❌ | ✅ | ❌ | ❌ |
| Payment validation | ❌ | ❌ | ✅ | ❌ | ✅ |

### Identity provider

Keycloak 26 provides OIDC for `gateway-api` and SAML 2.0 SSO for Datadog (mirroring Okta / Azure AD / PingFederate), with the finance roles above. Wiring SAML SSO into a real Datadog org is out of scope — see the [Datadog SAML SSO docs](https://docs.datadoghq.com/account_management/saml/). Full guide: `identity-provider/README.md`.

> ⚠️ **Self-signed certificate.** Locally, Keycloak is proxied through nginx on `https://localhost:30443` with a self-signed cert. Before your first dashboard login, visit that URL and accept the browser warning, once per browser profile. Skipping this makes login fail with `NetworkError` / "Failed to fetch". The in-cluster traffic generator is not affected (it uses plain HTTP internally). EKS uses a real ACM certificate on Options B and C.

### Security notes

- `DD_API_KEY` / `DD_APP_KEY` are never committed — local: `.env` (git-ignored); EKS: AWS Secrets Manager.
- `datadog-secret` (namespace `datadog`) holds `api-key`, `app-key`, `dbm-password`.
- Financial data (card numbers, IBANs, balances) must never appear in trace tags or log messages. Configure `obfuscation_config` / `replace_tags` in the Agent for production.
- The DBM monitoring user is read-only (`pg_monitor` only). Setup SQL is in the header of `deploy/kubernetes/datadog/checks/postgres-check.yaml`.
- RUM Session Replay uses `defaultPrivacyLevel: 'mask-user-input'`. Do not disable it where real financial data is involved.
- Keycloak sample passwords (`identity-provider/realm-export/`) are dev-only.

### Key Datadog documentation

| Topic | URL |
|---|---|
| Unified Service Tagging | https://docs.datadoghq.com/getting_started/tagging/unified_service_tagging/ |
| Single-step instrumentation | https://docs.datadoghq.com/tracing/trace_collection/automatic_instrumentation/single-step-apm/ |
| Admission Controller | https://docs.datadoghq.com/containers/cluster_agent/admission_controller/ |
| APM setup | https://docs.datadoghq.com/tracing/trace_collection/ |
| Custom instrumentation | https://docs.datadoghq.com/tracing/trace_collection/custom_instrumentation/ |
| Log correlation | https://docs.datadoghq.com/tracing/other_telemetry/connect_logs_and_traces/ |
| Generate metrics from spans | https://docs.datadoghq.com/tracing/trace_pipeline/generate_metrics/ |
| Continuous Profiler | https://docs.datadoghq.com/profiler/ |
| Database Monitoring | https://docs.datadoghq.com/database_monitoring/ |
| DBM — PostgreSQL self-hosted | https://docs.datadoghq.com/database_monitoring/setup_postgres/selfhosted/ |
| DBM + APM correlation | https://docs.datadoghq.com/database_monitoring/connect_dbm_and_apm/ |
| Data Streams Monitoring | https://docs.datadoghq.com/data_streams/ |
| Data Jobs Monitoring | https://docs.datadoghq.com/data_jobs/ |
| ActiveMQ integration | https://docs.datadoghq.com/integrations/activemq/ |
| Browser RUM | https://docs.datadoghq.com/real_user_monitoring/browser/ |
| RUM Session Replay | https://docs.datadoghq.com/real_user_monitoring/session_replay/ |
| RUM Privacy / PII masking | https://docs.datadoghq.com/real_user_monitoring/session_replay/privacy_options/ |
| Synthetic Monitoring | https://docs.datadoghq.com/synthetics/ |
| Synthetic API tests | https://docs.datadoghq.com/synthetics/api_tests/ |
| Synthetic → APM correlation | https://docs.datadoghq.com/synthetics/apm/ |
| Continuous Testing (CI/CD) | https://docs.datadoghq.com/continuous_testing/cicd_integrations/ |
| Application Security (ASM) | https://docs.datadoghq.com/security/application_security/ |
| Datadog SAML SSO | https://docs.datadoghq.com/account_management/saml/ |
