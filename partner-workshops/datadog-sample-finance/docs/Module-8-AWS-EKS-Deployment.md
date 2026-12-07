# Module 8 — AWS/EKS Deployment

## Overview

Everything in Modules 1–7 runs identically on a local Kubernetes cluster or on AWS EKS — the
`make` targets are the same, just with an `-eks`/`-ecr` suffix at the deploy/build steps. This
module is the AWS-specific path: provisioning EKS via Terraform, telling the app's identity
provider its real public URL, and tearing everything down cleanly afterward. It follows the
README's [Run on AWS EKS](../README.md#run-on-aws-eks) section step by step.

**Learning Objectives**
- Provision EKS/VPC/ECR/IAM via Terraform and confirm the cluster is reachable
- Understand why Keycloak's public URL must be known before deploying, and how the
  certificate option (self-signed vs. custom domain) changes it
- Tear down AWS resources in the correct order without leaving orphaned infrastructure

**Recommended Duration:** 1–1.5 hours (provisioning alone takes ~15–20 minutes)

**Prerequisites:** AWS CLI ≥ 2.x, an SSO profile (`aws configure sso`), Terraform ≥ 1.5.

> **RUM validation status:** Module 5's Browser RUM was validated locally in this curriculum's
> development. **It has not been validated end-to-end on AWS EKS** — if you enable `make dem` on
> an EKS deployment, treat it as untested territory rather than a confirmed working path, and
> verify it yourself before relying on it in front of a customer.

## Section 1 — Log In and Configure

```bash
aws sso login --profile <profile>
cp deploy/terraform/aws/staging.tfvars.example deploy/terraform/aws/staging.tfvars
# edit aws_profile / region / cluster_name in staging.tfvars
```

## Section 2 — Choose a Keycloak Certificate

Decide **before** the first apply — it lives in `staging.tfvars`:

| Option | `staging.tfvars` | Result |
|---|---|---|
| **A — self-signed** (default) | leave `domain_name` empty | Keycloak on `:8443`, accept the browser warning once |
| **B — custom domain, Route 53 in this account** | set `domain_name` + `route53_zone_id` | Keycloak on `:9443`, trusted ACM cert, fully automated |
| **C — custom domain, DNS elsewhere** | set `domain_name` only | Keycloak on `:9443`, trusted ACM cert, manual DNS records — see [`AWS-KEYCLOAK.md`](../AWS-KEYCLOAK.md#option-c--custom-domain-dns-managed-elsewhere) |

## Section 3 — Create the Cluster

```bash
make tf-plan-aws
make tf-apply-aws                                # EKS, VPC, ECR, IAM, NLB — ~15–20 min
make tf-configure-kubectl && kubectl get nodes
```

## Section 4 — Deploy the App

Keycloak's Service is ClusterIP-only, so the app must know Keycloak's public URL. Export it
**before** deploying — `make deploy-k8s-eks` then writes it into `app-config` and the Keycloak
realm import, and login works on the first boot:

```bash
export FE_URL=$(cd deploy/terraform/aws && terraform output -raw frontend_keycloak_https_url)   # Option A
# export FE_URL=$(cd deploy/terraform/aws && terraform output -raw frontend_keycloak_acm_url)  # Option B or C
export DASH_URL=$(cd deploy/terraform/aws && terraform output -raw frontend_url)

eval "$(cd deploy/terraform/aws && terraform output -raw ecr_login_command)"
make build-ecr && make deploy-k8s-eks
```

Every instrumentation stage from Modules 2–7 applies identically here — use `make build-ecr`
instead of `make build`, and `make deploy-k8s-eks` instead of `make deploy-k8s`.

> Login fails with `NetworkError when attempting to fetch resource`? You deployed without
> `FE_URL` / `DASH_URL`. The live-patch fix (and why it is lost on every Keycloak restart) is in
> [`AWS-KEYCLOAK.md`](../AWS-KEYCLOAK.md#fix-you-forgot-to-export-fe_url--dash_url).

## Section 5 — Add Datadog

Same targets as local — `DD_API_KEY` / `DD_APP_KEY` are read from `.env`:

```bash
make deploy-k8s-dd
make tf-apply-dd
```

## Section 6 — Teardown

Destroy Datadog's resources before the AWS infrastructure, and always use the single-pass target:

```bash
make tf-destroy-dd     # Datadog Terraform resources (monitors, dashboard, synthetics, log pipeline)
make tf-destroy-aws    # single-pass destroy — handles EKS/ECR/Secrets Manager ordering
```

## Practical Exercise

**Goal:** Provision, deploy, log in, and tear down a full EKS-hosted Meridian Financial
deployment.

**Time:** 45–60 minutes (dominated by provisioning/deprovisioning wait time)

**Steps:**
1. `make tf-plan-aws && make tf-apply-aws`, confirm `kubectl get nodes` returns healthy nodes.
2. Export `FE_URL` / `DASH_URL`, then `make build-ecr && make deploy-k8s-eks`.
3. Log into the Finance dashboard at `$DASH_URL`.
4. `make deploy-k8s-dd && make tf-apply-dd` — confirm the dashboard and at least one monitor
   appear in Datadog.
5. Tear down: `make tf-destroy-dd` then `make tf-destroy-aws`.

**Expected outcome:** A working EKS deployment reachable over the network load balancer, with
Datadog resources applied and confirmed, followed by a clean, complete teardown with no orphaned
AWS resources.

## Resources & Next Steps

- AWS Integration: https://docs.datadoghq.com/integrations/amazon_web_services/
- Datadog on Kubernetes (Operator/Helm, Cluster Agent): https://docs.datadoghq.com/containers/kubernetes/
- Datadog Operator: https://github.com/DataDog/datadog-operator
- Terraform provider (Datadog resources): https://registry.terraform.io/providers/DataDog/datadog/latest/docs
- `README.md` — Run on AWS EKS section, full reference for every command above; `AWS-KEYCLOAK.md` — custom domains and Keycloak fixes
- `deploy/terraform/aws/variables.tf` — custom domain / ACM certificate reference
- `TROUBLESHOOTING.md` — layer-by-layer diagnostic model if the EKS path doesn't
  come up clean

This is the last module in the curriculum — from here, the deployment is fully instrumented and
diagnosable end-to-end, whether run locally (Modules 1–7) or on AWS (this module layered on top).
