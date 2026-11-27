# argocd-azure-ws2

Kubernetes manifests for the Animal Shelter app, deployed by Argo CD onto the AKS cluster built by the [`ws2-azure-infra`](../ws2-azure-infra) Terraform. Git is the source of truth: Argo CD keeps the cluster identical to `apps/shelter`.

> This repository is public. It holds names and identifiers only. Passwords and keys live in Azure Key Vault and reach pods through the Key Vault CSI driver.

## Layout

```
apps/shelter/        what Argo CD syncs
  serviceaccount.yaml      pod identity, tied to an Azure identity (Workload Identity)
  secretproviderclass.yaml which Key Vault secrets to fetch, and the Secret they become
  configmap.yaml           non-secret settings (hosts, database names, TLS CA path)
  deployment.yaml          nginx + php-fpm pod
  scheduler.yaml           Laravel scheduler
  service.yaml             internal service (reach it with kubectl port-forward)
bootstrap/           applied once by hand: the Argo CD Application
jobs/                manual, never auto-synced: database reset and seed
```

## Deploy

```bash
kubectl apply -f bootstrap/shelter-application.yaml     # once
```

Argo CD then creates everything in `apps/shelter`. To deploy a new version, change the image tag in `deployment.yaml` and `scheduler.yaml`, and push.

## First-time database setup

Destructive: drops all tables in all five databases, then migrates and seeds.

```bash
kubectl apply -f jobs/db-fresh-all.yaml
kubectl logs -n shelter job/db-fresh-all -f
```

## Not set up yet

- **Cloudinary** (animal image uploads): add the credential to Key Vault, list it in `secretproviderclass.yaml`, then set `FILESYSTEM_DISK: cloudinary`. Until then uploads fail.
- **ToyyibPay** key and category (payments): same approach.
- **TLS and a hostname** for the public address.
- **Nightly backup** (`db:backup`) needs `mysqldump` and `pg_dump`, which the image does not contain.
