# Flux Tenant Guard

Deploys a ValidatingAdmissionPolicy that makes Flux apply every `Kustomization` and `HelmRelease` in a `product-*` namespace as the product's own ServiceAccount, never as a controller identity or the global `flux-applier`.

In a `product-*` namespace, a `Kustomization` or `HelmRelease` must:

- set `spec.serviceAccountName`, normally `flux-applier`. Without it, the controller uses its `--default-service-account`, or, without that flag, its own identity, which is cluster-admin.
- not set `spec.kubeConfig`. With a kubeconfig, Flux applies with the kubeconfig's credentials, or the controller's cloud identity, instead of impersonating the ServiceAccount.
- take its source from its own namespace: `spec.sourceRef.namespace` (Kustomization), and `spec.chart.spec.sourceRef.namespace` and `spec.chartRef.namespace` (HelmRelease) are empty or the object's namespace.

The binding runs with `Audit` and `Warn`: requests are admitted, the applier gets a warning and the audit log an annotation for `flux-tenant-guard`. Switch it to `Deny` when the audit log shows no failure. The `flux-system` `kustomize-controller` and `helm-controller`, and subjects that may delete the binding (cluster admins), are exempt, so the controllers can still write finalizers on objects that predate the policy.

The dis-core clusters get the same rules from the Kyverno `ValidatingPolicy` `flux-tenant-guard` in `oci/kyverno-policies` (`multitenancy`), added in [#2871](https://github.com/dis-way/gitops-manifests/pull/2871). Keep the two in sync.

## Variables

None.

## Layers

| Path | Description |
|------|-------------|
| `base` | `ValidatingAdmissionPolicy` and `ValidatingAdmissionPolicyBinding` (cluster-scoped, matches `product-*` namespaces) |
| `edge` | Entry point for the dis-edge clusters; same as `base` |
