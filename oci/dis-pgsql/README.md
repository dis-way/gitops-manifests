# DIS PostgreSQL Operator

This package deploys the DIS PostgreSQL Operator. The operator controls PostgreSQL database resources in Azure.

## Variables

| Variable | Default | Required | Description |
|----------|---------|----------|-------------|
| `DISPG_AZURE_SUBSCRIPTION_ID` | - | Yes | The ID of the Azure subscription that has the PostgreSQL resources |
| `DISPG_AZURE_TENANT_ID` | - | Yes | The ID of the Azure tenant for authentication |
| `DISPG_DB_RESOURCE_GROUP` | - | Yes | The Azure resource group that has the PostgreSQL databases |
| `DISPG_DB_VNET_NAME` | - | Yes | The name of the virtual network for the database subnet |
| `DISPG_AKS_VNET_NAME` | - | Yes | The name of the virtual network for the AKS cluster |
| `DISPG_AKS_RESOURCE_GROUP` | - | Yes | The Azure resource group that has the AKS cluster |
| `DISPG_WORKLOAD_IDENTITY_CLIENT_ID` | - | Yes | The client ID of the Azure Workload Identity that the operator uses |
| `DISPG_CLUSTER_ID` | - | Yes | The ID of the cluster that has the operator |
| `DISPG_BACKUP_POLICY_ID` | `""` | No | The ARM ID of the Azure Backup policy for the long-term backup of `prod` servers. If the value is empty, the operator makes no long-term backup |

A cluster gives the eight necessary variables in one of two ways:

- As inline values in `postBuild.substitute`.
- From the Key Vault behind `dis-system-store`. The `secrets` layer writes the values to the Secret `dis-pgsql-vars` in `flux-system`. The Flux Kustomization for `.` reads this Secret with `postBuild.substituteFrom`.

`DISPG_BACKUP_POLICY_ID` has only one source: the Key Vault behind `dis-system-store`. An inline value of this variable has no effect. The `secrets` layer writes the value to the Secret `dis-pgsql-optional-vars` in `flux-system`. The Flux Kustomization `dis-pgsql-operator` reads this Secret with `postBuild.substituteFrom` and `optional: true`. If a cluster does not have this Secret, the operator uses an empty value. Because no layer writes this Secret in `platform-system`, the operator of the `multitenancy` layer always uses an empty value.

| Key Vault secret | Variable | Secret | Necessary |
|------------------|----------|--------|-----------|
| `dis-pgsql-azure-subscription-id` | `DISPG_AZURE_SUBSCRIPTION_ID` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-azure-tenant-id` | `DISPG_AZURE_TENANT_ID` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-db-resource-group` | `DISPG_DB_RESOURCE_GROUP` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-db-vnet-name` | `DISPG_DB_VNET_NAME` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-aks-vnet-name` | `DISPG_AKS_VNET_NAME` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-aks-resource-group` | `DISPG_AKS_RESOURCE_GROUP` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-workload-identity-client-id` | `DISPG_WORKLOAD_IDENTITY_CLIENT_ID` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-cluster-id` | `DISPG_CLUSTER_ID` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-dispg-backup-policy-id` | `DISPG_BACKUP_POLICY_ID` | `dis-pgsql-optional-vars` | No |

### Why the `secrets` layer has two ExternalSecrets

On a cluster without a backup policy, the Key Vault does not have the secret `dis-pgsql-dispg-backup-policy-id`. Terraform does not write a Key Vault secret for an empty value, because the azurerm provider cannot write an empty secret.

External Secrets Operator has no `optional` field for one key. The `deletionPolicy` field is for all keys of an ExternalSecret. For this reason, the two ExternalSecrets have different values of `deletionPolicy`:

| ExternalSecret | Variables | `deletionPolicy` | If the Key Vault does not have a secret |
|----------------|-----------|------------------|-----------------------------------------|
| `dis-pgsql-vars` | The eight necessary variables | `Retain`, the default | The ExternalSecret shows an error. It does not write or change the Secret |
| `dis-pgsql-optional-vars` | `DISPG_BACKUP_POLICY_ID` | `Merge` | The ExternalSecret writes the Secret without this key and shows no error. The operator uses an empty value |

One ExternalSecret for all nine variables causes one of two problems:

- With `Retain`, the ExternalSecret shows an error on each cluster without a backup policy.
- With `Merge`, the ExternalSecret shows no error for an incorrect name of a necessary Key Vault secret. The problem shows only later. For example, with an empty subscription ID, the operator does not start.

The package `oci/dis-blob` has the same two ExternalSecrets for the same reason.

CAUTION: Make sure that the name of the Key Vault secret is `dis-pgsql-dispg-backup-policy-id`. If the name is incorrect, there is no error, and the operator makes no long-term backup.

CAUTION: Make sure that the value is the ARM ID of a backup policy. If the value is not empty and not a backup policy ID, the operator does not start.

CAUTION: Make sure that the cluster has the `dataprotection.azure.com` CRDs of Azure Service Operator before you give a value to `DISPG_BACKUP_POLICY_ID`. If these CRDs are not there, the operator does not start.

## Layers

| Path | Description |
|------|-------------|
| `.` | The OCIRepository and the Flux Kustomization of the operator, in `flux-system` |
| `apps` | The same resources as `.` |
| `multitenancy` | The same resources as `.`, in `platform-system` |
| `secrets` | Two ExternalSecrets in `flux-system`. They read the Key Vault through `dis-system-store` (`oci/external-secrets-operator` `adminservices/post-deploy` or `apps/post-deploy`) and write the Secrets `dis-pgsql-vars` and `dis-pgsql-optional-vars`. Apply this layer before the `.` layer. A cluster must apply this layer to give a value to `DISPG_BACKUP_POLICY_ID`. Because this layer also writes `dis-pgsql-vars`, the Key Vault must also have all secrets of `dis-pgsql-vars` |
