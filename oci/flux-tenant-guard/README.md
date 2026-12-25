# Flux Tenant Guard

Deploys a ValidatingAdmissionPolicy that makes Flux apply every `Kustomization` and `HelmRelease` in a `product-*` namespace as the product's own ServiceAccount, never as a controller identity or the global `flux-applier`.

In a `product-*` namespace, a `Kustomization` or `HelmRelease` must:

- set `spec.serviceAccountName`, normally `flux-applier`. Without it, the controller uses its `--default-service-account`, or, without that flag, its own identity, which is cluster-admin.
- not set `spec.kubeConfig`. With a kubeconfig, Flux applies with the kubeconfig's credentials, or the controller's cloud identity, instead of impersonating the ServiceAccount.
- take its source from its own namespace: `spec.sourceRef.namespace` (Kustomization), and `spec.chart.spec.sourceRef.namespace` and `spec.chartRef.namespace` (HelmRelease) are empty or the object's namespace.
- (Kustomization) set `spec.decryption.serviceAccountName` when it sets `spec.decryption`. Without it, SOPS authenticates to a cloud KMS such as Azure Key Vault with the controller's identity. A `secretRef` does not prevent that: SOPS uses static cloud credentials from the Secret only if it has them.

Every requester is checked, cluster admins included, because the identity that applies a product's syncroot may itself be cluster-admin or a controller. The one exemption: the `flux-system` `kustomize-controller` and `helm-controller` may update an object without changing its `spec`, so that they can still write finalizers and annotations on objects that predate the policy. To break glass, change the binding.

Source kinds are not checked. A source with `provider: azure` and no `serviceAccountName` pulls with the controller's identity, but products use that to pull their own artifacts, and it gives read access to registries, not write access to the cluster.

The binding runs with `Audit` and `Warn`: requests are admitted, the applier gets a warning and the audit log an annotation for `flux-tenant-guard`. Switch it to `Deny` when:

- the audit log shows no failure for `flux-tenant-guard`;
- products that use SOPS have `spec.decryption.serviceAccountName` working. Flux accepts it only with object-level workload identity enabled in the controllers (feature gate `ObjectLevelWorkloadIdentity`). Without it, `Deny` leaves products no way to use SOPS.

The policy admits an object that is unchanged since before the policy, when a controller writes it. A syncroot that applies as a controller identity therefore leaves no failure in the audit log for objects that already exist, only for new and changed ones. Check which identity applies each product syncroot (the syncroot's own `spec.serviceAccountName`) before you rely on an empty audit log.

The dis-core clusters get the same rules from the Kyverno `ValidatingPolicy` `flux-tenant-guard` in `oci/kyverno-policies` (`multitenancy`), added in [#2871](https://github.com/dis-way/gitops-manifests/pull/2871). Keep the two in sync.

## Variables

None.

## Layers

| Path | Description |
|------|-------------|
| `base` | `ValidatingAdmissionPolicy` and `ValidatingAdmissionPolicyBinding` (cluster-scoped, matches `product-*` namespaces) |
| `edge` | Entry point for the dis-edge clusters; same as `base` |
