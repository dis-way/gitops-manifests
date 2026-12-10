# DIS Blob Operator

Deploys the DIS Blob Operator, which manages Azure Blob Storage accounts and containers for DIS products (RFC 0024).

## Variables

| Variable | Default | Required | Description |
|----------|---------|----------|-------------|
| `DISBLOB_AZURE_SUBSCRIPTION_ID` | - | Yes | Azure subscription ID of the storage accounts |
| `DISBLOB_AZURE_TENANT_ID` | - | Yes | Azure tenant ID of that subscription |
| `DISBLOB_RESOURCE_GROUP` | - | Yes | Azure resource group of the storage accounts |
| `DISBLOB_LOCATION` | - | Yes | Azure location of the storage accounts |
| `DISBLOB_ENV` | - | Yes | DIS environment of the cluster, part of the generated names, for example `at22` |
| `DISBLOB_AKS_SUBNET_IDS` | - | Yes | Comma-separated AKS subnet ARM IDs that the storage account firewall allows |
| `DISBLOB_VPN_EXIT_NODE_SUBNET_ID` | `""` | No | Subnet ARM ID of the VPN exit node that the storage account firewall allows. Empty when the cluster has no VPN exit node subnet |
| `DISBLOB_BASE_TAGS` | - | Yes | Platform tags for the Azure resources, as a JSON object, for example `{}` |
| `DISBLOB_DEFAULT_REDUNDANCY` | `""` | No | Default of `spec.redundancy`. An empty value means that the operator uses its built-in default |
| `DISBLOB_MAX_ACCOUNTS_PER_NAMESPACE` | `""` | No | Limit of storage accounts in one product namespace. An empty value means that the operator uses its built-in default |

The Flux Kustomization `dis-blob-operator` reads the seven required variables from the `dis-blob-vars` Secret with `postBuild.substituteFrom`. The `secrets` layer, or `multitenancy/secrets` on DIS core clusters, syncs that Secret from the dis-system Key Vault. Without the Secret, the Flux Kustomization fails. Every Key Vault secret in the table must exist, or the `ExternalSecret` fails to sync.

| Key Vault secret | Variable |
|------------------|----------|
| `dis-blob-disblob-azure-subscription-id` | `DISBLOB_AZURE_SUBSCRIPTION_ID` |
| `dis-blob-disblob-azure-tenant-id` | `DISBLOB_AZURE_TENANT_ID` |
| `dis-blob-disblob-resource-group` | `DISBLOB_RESOURCE_GROUP` |
| `dis-blob-disblob-location` | `DISBLOB_LOCATION` |
| `dis-blob-disblob-env` | `DISBLOB_ENV` |
| `dis-blob-disblob-aks-subnet-ids` | `DISBLOB_AKS_SUBNET_IDS` |
| `dis-blob-disblob-base-tags` | `DISBLOB_BASE_TAGS` |

The Secret does not hold `DISBLOB_VPN_EXIT_NODE_SUBNET_ID`, `DISBLOB_DEFAULT_REDUNDANCY` or `DISBLOB_MAX_ACCOUNTS_PER_NAMESPACE`. Terraform writes no Key Vault secret for an empty value, so these secrets are missing on a cluster that does not set them, and one missing secret stops the whole `ExternalSecret`. Set them with `postBuild.substitute` on the Flux Kustomization that applies this package. That Kustomization must set at least one variable. With no variables, Flux substitutes nothing, and the three defaults stay in the manifest as text.

These three values are YAML block scalars in `base/flux-kustomize.yaml`. Flux substitutes variables as text, so a plain number or empty value is not a string, and the Kustomization CRD refuses it. Flux removes the newline of the block scalar before the operator gets the value.

## Layers

| Path | Description |
|------|-------------|
| `.` | The operator OCIRepository and its Flux Kustomization, in `flux-system` |
| `multitenancy` | Same resources as `.`, moved to `platform-system` |
| `secrets` | `ExternalSecret` in `flux-system` that writes the `dis-blob-vars` Secret from `dis-system-store` (`oci/external-secrets-operator` `adminservices/post-deploy` or `apps/post-deploy`). The Flux Kustomization in `.` reads that Secret. Apply this layer first |
| `multitenancy/secrets` | Same `ExternalSecret` as `secrets`, moved to `platform-system`, where `dis-system-store` is on DIS core clusters (`oci/external-secrets-operator` `multitenancy/post-deploy`). The Flux Kustomization in `multitenancy` reads that Secret. Apply this layer first |
