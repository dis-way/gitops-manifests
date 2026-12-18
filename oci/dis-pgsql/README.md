# DIS PostgreSQL Operator

Deploys the DIS PostgreSQL Operator for managing PostgreSQL database resources in Azure.

## Variables

| Variable | Default | Required | Description |
|----------|---------|----------|-------------|
| `DISPG_AZURE_SUBSCRIPTION_ID` | - | Yes | Azure Subscription ID where PostgreSQL resources reside |
| `DISPG_AZURE_TENANT_ID` | - | Yes | Azure Tenant ID for authentication |
| `DISPG_DB_RESOURCE_GROUP` | - | Yes | Azure Resource Group containing PostgreSQL databases |
| `DISPG_DB_VNET_NAME` | - | Yes | Virtual network name for the database subnet |
| `DISPG_AKS_VNET_NAME` | - | Yes | Virtual network name for the AKS cluster |
| `DISPG_AKS_RESOURCE_GROUP` | - | Yes | Azure Resource Group containing the AKS cluster |
| `DISPG_WORKLOAD_IDENTITY_CLIENT_ID` | - | Yes | Client ID of the Azure Workload Identity used by the operator |
| `DISPG_CLUSTER_ID` | - | Yes | Identifier of the cluster that runs the operator |
| `DISPG_BACKUP_POLICY_ID` | `""` | No | ARM ID of the Azure Backup policy for the long-term backup of `prod` servers. An empty value means that the operator creates no long-term backup |

A cluster can read the required variables from the dis-system Key Vault instead of inline values. The `secrets` layer syncs them into the `dis-pgsql-vars` Secret in `flux-system`. The Flux Kustomization for `.` reads that Secret with `postBuild.substituteFrom`.

The only source of `DISPG_BACKUP_POLICY_ID` is the dis-system Key Vault. Inline values do not reach the operator. The `secrets` layer syncs it into the `dis-pgsql-optional-vars` Secret in `flux-system`. The Flux Kustomization `dis-pgsql-operator` reads that Secret with `postBuild.substituteFrom` and `optional: true`. On a cluster without that Secret, the operator gets an empty value. No layer writes the Secret in `platform-system`, so the operator of the `multitenancy` layer always gets an empty value.

| Key Vault secret | Variable | Secret | Must exist |
|------------------|----------|--------|------------|
| `dis-pgsql-azure-subscription-id` | `DISPG_AZURE_SUBSCRIPTION_ID` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-azure-tenant-id` | `DISPG_AZURE_TENANT_ID` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-db-resource-group` | `DISPG_DB_RESOURCE_GROUP` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-db-vnet-name` | `DISPG_DB_VNET_NAME` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-aks-vnet-name` | `DISPG_AKS_VNET_NAME` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-aks-resource-group` | `DISPG_AKS_RESOURCE_GROUP` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-workload-identity-client-id` | `DISPG_WORKLOAD_IDENTITY_CLIENT_ID` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-cluster-id` | `DISPG_CLUSTER_ID` | `dis-pgsql-vars` | Yes |
| `dis-pgsql-dispg-backup-policy-id` | `DISPG_BACKUP_POLICY_ID` | `dis-pgsql-optional-vars` | No |

Every Key Vault secret for `dis-pgsql-vars` must exist, or its `ExternalSecret` fails to sync. Terraform writes no Key Vault secret for an empty value, so the optional secret is missing on a cluster that does not set it. The `ExternalSecret` for `dis-pgsql-optional-vars` has `deletionPolicy: Merge`, so a missing Key Vault secret is not an error. The Secret then has no key for that variable, and the operator gets an empty value. A Key Vault secret with a wrong name has the same result, with no error: check the name. A value that is not a backup policy ID stops the operator at start.

## Layers

| Path | Description |
|------|-------------|
| `.` | The operator OCIRepository and its Flux Kustomization, in `flux-system` |
| `apps` | Same resources as `.` |
| `multitenancy` | Same resources as `.`, moved to `platform-system` |
| `secrets` | Two `ExternalSecret`s in `flux-system` that write the `dis-pgsql-vars` and `dis-pgsql-optional-vars` Secrets from `dis-system-store` (`oci/external-secrets-operator` `adminservices/post-deploy` or `apps/post-deploy`). The Flux Kustomization for `.` reads `dis-pgsql-vars`, and the Flux Kustomization `dis-pgsql-operator` reads `dis-pgsql-optional-vars`. Apply this layer first. A cluster that sets `DISPG_BACKUP_POLICY_ID` needs this layer, and then also needs every Key Vault secret of `dis-pgsql-vars` |
