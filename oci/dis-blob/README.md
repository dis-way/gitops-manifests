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
| `DISBLOB_VPN_EXIT_NODE_SUBNET_ID` | - | Yes | Subnet ARM ID of the VPN exit node that the storage account firewall allows |
| `DISBLOB_BASE_TAGS` | - | Yes | Platform tags for the Azure resources, as a JSON object |
| `DISBLOB_DEFAULT_REDUNDANCY` | - | No | Default of `spec.redundancy`. An empty value means that the operator uses its built-in default |
| `DISBLOB_MAX_ACCOUNTS_PER_NAMESPACE` | - | No | Limit of storage accounts in one product namespace. An empty value means that the operator uses its built-in default |

## Layers

| Path | Description |
|------|-------------|
| `.` | The operator OCIRepository and its Flux Kustomization, in `flux-system` |
| `multitenancy` | Same resources as `.`, moved to `platform-system` |
