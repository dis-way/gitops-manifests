# Envoy Listener Set

Deploys a platform-owned `ListenerSet` on the `eg` Gateway for one hostname, with its TLS certificate from Key Vault and a `:80` to HTTPS redirect, so a new domain does not need a change to `oci/envoy-gateway`.

## Variables

| Variable | Default | Required | Description |
|----------|---------|----------|-------------|
| `LISTENER_NAME` | - | Yes | Name of the `ListenerSet`. Also prefixes the TLS Secret (`<LISTENER_NAME>-tls-cert`) and the redirect route (`<LISTENER_NAME>-http-to-https`). Must be unique per cluster and must not be `studio` or `dis`, which `oci/envoy-gateway` already uses |
| `LISTENER_HOSTNAME` | - | Yes | Hostname served on `:443` and `:80`, e.g. `app.platform.at22.altinn.cloud` or `*.at22.example.altinn.cloud` |
| `LISTENER_TLS_KV_SECRET_PREFIX` | - | Yes | Key Vault secret name prefix for the certificate. The certificate is read from `<prefix>-crt` and `<prefix>-key`, the naming `oci/dis-tls-cert` uses, e.g. `studio-platform-at22-altinn-cloud` |

Pass the variables with `postBuild.substituteFrom` from a Secret that the deploying Flux setup creates with its own ExternalSecret, not with `postBuild.substitute`.

## Layers

| Path | Description |
|------|-------------|
| `base` | In `envoy-gateway-system`: the `ListenerSet` with HTTPS and HTTP listeners for `LISTENER_HOSTNAME`, an ExternalSecret syncing `<LISTENER_NAME>-tls-cert` through `dis-tls-cert-store`, and an HTTPRoute redirecting `:80` to HTTPS. Depends on `oci/envoy-gateway` `default-gateway` (or `edge`), which provides the `eg` Gateway and the SecretStore |
| `edge` | Entry point for the dis-edge clusters; same as `base` |

## Notes

- Deploy it once per hostname, each with its own `LISTENER_NAME`.
- The certificate must already be in the Key Vault behind `dis-tls-cert-store`, normally issued by `oci/dis-tls-cert`. Until it syncs, the listener reports `ResolvedRefs=False`.
- Listeners are unique on `(port, protocol, hostname)` across the Gateway and every ListenerSet. A hostname that is already served is rejected, not merged. A wildcard hostname such as `*.example.com` matches `a.example.com` and `a.b.example.com` but not `example.com`. A wildcard certificate only covers one label, so deeper names reach the listener and then fail TLS.
- Only `HTTPRoute`s can attach, because `edge-route-guard` does not check other route kinds. Routes attach with `parentRefs: [{group: gateway.networking.k8s.io, kind: ListenerSet, name: <LISTENER_NAME>, namespace: envoy-gateway-system, sectionName: https}]` and must set `spec.hostnames`. Without `sectionName: https` the route also attaches to `:80`, where a longer path match wins over the redirect and the path is served over plain HTTP. Teams get access through `edge-route-guard` by annotating their namespace with `<hostname>/edge-allowed-paths`. The redirect route lives in `envoy-gateway-system`, which `edge-route-guard` exempts.
- The Gateway-level ClientTrafficPolicy and BackendTrafficPolicy also apply to these listeners.
