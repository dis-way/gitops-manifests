# Kyverno Policies

Deploys the Pod Security Standards `baseline` policies from the upstream `kyverno-policies` chart, and the exceptions our platform components need. Requires the `kyverno` package.

## Variables

This package has no variables.

## Layers

| Path | Description |
|------|-------------|
| `base` | The policies in `Audit` mode, and the exceptions |
| `apps` | Same as `base` |
| `multitenancy` | Flux resources in `platform-system`, and the policies in `Enforce` mode |

The policies are not enforced in `kube-system`, `kube-public`, `kube-node-lease`, `flux-system`, `linkerd` and `kyverno`. New exceptions go in `base/exceptions` and must use the `policies.kyverno.io/v1` API.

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
