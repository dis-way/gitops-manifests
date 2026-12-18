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
| `DISBLOB_WRITER_ROLE_DEFINITION_ID` | - | Yes | GUID of the custom Azure role for the `writer` role on a container: Storage Blob Data Contributor without the action `containers/delete`. Lower-case GUID, not the ARM ID. A later operator release will use this value. Until that release, the operator does not use it |
| `DISBLOB_DEFAULT_REDUNDANCY` | `""` | No | Default of `spec.redundancy`. An empty value means that the operator uses its built-in default |
| `DISBLOB_MAX_ACCOUNTS_PER_NAMESPACE` | `""` | No | Limit of storage accounts in one product namespace. An empty value means that the operator uses its built-in default |

The Flux Kustomization `dis-blob-operator` reads every variable from two Secrets with `postBuild.substituteFrom`. The `secrets` layer, or `multitenancy/secrets` on DIS core clusters, syncs both Secrets from the dis-system Key Vault. Without the Secrets, the Flux Kustomization fails. No variable goes through `postBuild.substitute`.

| Key Vault secret | Variable | Secret | Must exist |
|------------------|----------|--------|------------|
| `dis-blob-disblob-azure-subscription-id` | `DISBLOB_AZURE_SUBSCRIPTION_ID` | `dis-blob-vars` | Yes |
| `dis-blob-disblob-azure-tenant-id` | `DISBLOB_AZURE_TENANT_ID` | `dis-blob-vars` | Yes |
| `dis-blob-disblob-resource-group` | `DISBLOB_RESOURCE_GROUP` | `dis-blob-vars` | Yes |
| `dis-blob-disblob-location` | `DISBLOB_LOCATION` | `dis-blob-vars` | Yes |
| `dis-blob-disblob-env` | `DISBLOB_ENV` | `dis-blob-vars` | Yes |
| `dis-blob-disblob-aks-subnet-ids` | `DISBLOB_AKS_SUBNET_IDS` | `dis-blob-vars` | Yes |
| `dis-blob-disblob-base-tags` | `DISBLOB_BASE_TAGS` | `dis-blob-vars` | Yes |
| `dis-blob-disblob-writer-role-definition-id` | `DISBLOB_WRITER_ROLE_DEFINITION_ID` | `dis-blob-vars` | Yes |
| `dis-blob-disblob-vpn-exit-node-subnet-id` | `DISBLOB_VPN_EXIT_NODE_SUBNET_ID` | `dis-blob-optional-vars` | No |
| `dis-blob-disblob-default-redundancy` | `DISBLOB_DEFAULT_REDUNDANCY` | `dis-blob-optional-vars` | No |
| `dis-blob-disblob-max-accounts-per-namespace` | `DISBLOB_MAX_ACCOUNTS_PER_NAMESPACE` | `dis-blob-optional-vars` | No |

Every Key Vault secret for `dis-blob-vars` must exist, or its `ExternalSecret` fails to sync. Terraform writes no Key Vault secret for an empty value, so the three optional secrets are missing on a cluster that does not set them. The `ExternalSecret` for `dis-blob-optional-vars` has `deletionPolicy: Merge`, so a missing Key Vault secret is not an error. The Secret then has no key for that variable, and the operator gets an empty value.

## Layers

| Path | Description |
|------|-------------|
| `.` | The operator OCIRepository and its Flux Kustomization, in `flux-system` |
| `multitenancy` | Same resources as `.`, moved to `platform-system` |
| `secrets` | Two `ExternalSecret`s in `flux-system` that write the `dis-blob-vars` and `dis-blob-optional-vars` Secrets from `dis-system-store` (`oci/external-secrets-operator` `adminservices/post-deploy` or `apps/post-deploy`). The Flux Kustomization in `.` reads those Secrets. Apply this layer first |
| `multitenancy/secrets` | Same `ExternalSecret`s as `secrets`, moved to `platform-system`, where `dis-system-store` is on DIS core clusters (`oci/external-secrets-operator` `multitenancy/post-deploy`). The Flux Kustomization in `multitenancy` reads those Secrets. Apply this layer first |
