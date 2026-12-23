# Kyverno Policies

Deploys the Pod Security Standards `baseline` policies from the upstream `kyverno-policies` chart, and the exceptions our platform components need. On multitenancy clusters it also deploys `flux-tenant-guard`. Requires the `kyverno` package.

## Variables

This package has no variables.

## Layers

| Path | Description |
|------|-------------|
| `base` | The policies in `Audit` mode, and the exceptions |
| `apps` | Same as `base` |
| `multitenancy` | Flux resources in `platform-system`, the policies in `Enforce` mode, and `flux-tenant-guard` in `Audit` mode |

The policies are not enforced in `kube-system`, `kube-public`, `kube-node-lease`, `flux-system`, `linkerd` and `kyverno`. New exceptions go in `base/exceptions` and must use the `policies.kyverno.io/v1` API.

## Flux tenant guard

The `ValidatingPolicy` `flux-tenant-guard` (`multitenancy`) makes Flux apply every `Kustomization` and `HelmRelease` in a `product-*` namespace as the product's own ServiceAccount. There, each of them must set `spec.serviceAccountName`, must not set `spec.kubeConfig`, and must take its source from its own namespace, and a Kustomization with `spec.decryption` must set `spec.decryption.serviceAccountName`, so that SOPS does not authenticate to a cloud KMS with the controller's identity. The dis-edge clusters get the same rules as a ValidatingAdmissionPolicy from the package `oci/flux-tenant-guard`, added in [#2872](https://github.com/dis-way/gitops-manifests/pull/2872); keep the two in sync.

- It runs in `Audit` mode, unlike the `baseline` policies. Switch `spec.validationActions` to `Deny` when the policy reports show no failure for `flux-tenant-guard`.
- Every requester is checked, cluster admins included, because the identity that applies a product's syncroot may itself be cluster-admin or a controller. The one exemption: at admission, the `flux-system` `kustomize-controller` and `helm-controller` may update an object without changing its `spec`, so that they can still write finalizers and annotations on objects that predate the policy. The background scan has no requester, so it reports those objects too. To break glass, add a `PolicyException`.
- Source kinds are not checked. A source with `provider: azure` and no `serviceAccountName` pulls with the controller's identity, but products use that to pull their own artifacts, and it gives read access to registries, not write access to the cluster.
- Before `Deny`, check that products that use SOPS have `spec.decryption.serviceAccountName` working. Flux accepts it only with object-level workload identity enabled in the controllers (feature gate `ObjectLevelWorkloadIdentity`). Without it, `Deny` leaves products no way to use SOPS.
- `flux-tenant-guard-rbac.yaml` lets the Kyverno reports controller read Kustomizations and HelmReleases, which the background scan needs.
- The policy matches the versions `v1` (Kustomization) and `v2` (HelmRelease). The reports controller cannot resolve the wildcard version `*`.

## Checking policy results

Kyverno writes a `PolicyReport` for each resource it checks:

```sh
kubectl get policyreport -A --context <ctx>
```

List only the violations (result, policy, kind, namespace, name):

```sh
kubectl get policyreport -A -o json --context <ctx> | jq -r '.items[] | . as $r | .results[]? |
  select(.result=="fail" or .result=="error") |
  [.result, .policy, $r.scope.kind, $r.metadata.namespace, $r.scope.name] | @tsv'
```

Reports only cover resources that exist. In `Enforce` mode, a rejected resource has no report: check the status of the Flux Kustomization or HelmRelease, and the events on the ReplicaSet or Job.
