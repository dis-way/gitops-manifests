# Changelog

## [3.0.2](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v3.0.1...oci-grafana-operator-v3.0.2) (2026-12-02)


### Dependency Updates

* update helm release grafana-operator to v5.26.0 ([#2557](https://github.com/dis-way/gitops-manifests/issues/2557)) ([d43fb97](https://github.com/dis-way/gitops-manifests/commit/d43fb97ef10a0a23aaecd003d891a6fed09b93bb))

## [3.0.1](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v3.0.0...oci-grafana-operator-v3.0.1) (2026-10-08)


### Dependency Updates

* update helm release grafana-operator to v5.25.0 ([#1199](https://github.com/dis-way/gitops-manifests/issues/1199)) ([c150ddd](https://github.com/dis-way/gitops-manifests/commit/c150ddd2aec749093897b51c0b1b770f01145625))

## [3.0.0](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.5.0...oci-grafana-operator-v3.0.0) (2026-10-08)


### ⚠ BREAKING CHANGES

* **grafana-operator:** removed layers grafana-manifests, grafana-redirect, fqdn-to-azure-grafana and adminservices/post-deploy (use post-deploy). Consumers must move first:
    - grafana-content: apply oci://altinncr.azurecr.io/monitoring/grafana
      directly (adminservices only; the artifact targets dis-grafana-prod).
    - /monitor and FQDN redirects: use oci/http-redirect.
    A flux config still pointing at a removed path fails to build and prunes
    nothing, but do not move a ring to this version until all are migrated.

### Features

* **grafana-operator:** ship only the operator and its Grafana connection ([#1904](https://github.com/dis-way/gitops-manifests/issues/1904)) ([6d7a50c](https://github.com/dis-way/gitops-manifests/commit/6d7a50c1668798e87422aeeb3e5403d179977ff1))

## [2.5.0](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.4.0...oci-grafana-operator-v2.5.0) (2026-08-21)


### Features

* Add TLS certificate to grafana FQDN redirect ([#1398](https://github.com/dis-way/gitops-manifests/issues/1398)) ([8f8d0d9](https://github.com/dis-way/gitops-manifests/commit/8f8d0d9cf5cbf775781f7b1486f2f731f1e7ddc1))

## [2.4.0](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.3.1...oci-grafana-operator-v2.4.0) (2026-06-19)


### Features

* **grafana-operator:** track grafana-content main tag instead of release ([#1222](https://github.com/dis-way/gitops-manifests/issues/1222)) ([36c2951](https://github.com/dis-way/gitops-manifests/commit/36c29514d55005af01a8387716b9c874fdb804a4))

## [2.3.1](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.3.0...oci-grafana-operator-v2.3.1) (2026-06-18)


### Bug Fixes

* **grafana-operator:** deploy grafana-manifests to adminservices ([#1211](https://github.com/dis-way/gitops-manifests/issues/1211)) ([c6913fd](https://github.com/dis-way/gitops-manifests/commit/c6913fdd5999dc4c70b2248422b7068308091763))

## [2.3.0](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.2.0...oci-grafana-operator-v2.3.0) (2026-06-17)


### Features

* **grafana:** consume unified Grafana OCI artifact from altinn-dashboards-grafana ([#1194](https://github.com/dis-way/gitops-manifests/issues/1194)) ([e0771a3](https://github.com/dis-way/gitops-manifests/commit/e0771a3fd51f5fd6a2dfafebaf4e7a6e1d2de8b8))

## [2.2.0](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.1.5...oci-grafana-operator-v2.2.0) (2026-06-05)


### Features

* **grafana-operator:** new layers ([#1166](https://github.com/dis-way/gitops-manifests/issues/1166)) ([0c9256b](https://github.com/dis-way/gitops-manifests/commit/0c9256bd2ba62eda78e5b7a2d795634b0de8f837))

## [2.1.5](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.1.4...oci-grafana-operator-v2.1.5) (2026-05-27)


### Dependency Updates

* update helm release grafana-operator to v5.23.0 ([#1102](https://github.com/dis-way/gitops-manifests/issues/1102)) ([f2b4764](https://github.com/dis-way/gitops-manifests/commit/f2b47642d98cfb3f4ed0b6f26c814eb6b3de617b))

## [2.1.4](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.1.3...oci-grafana-operator-v2.1.4) (2026-03-24)


### Dependency Updates

* update helm release grafana-operator to v5.22.2 ([#776](https://github.com/dis-way/gitops-manifests/issues/776)) ([c8ef00a](https://github.com/dis-way/gitops-manifests/commit/c8ef00a1817c41ee53689d32883c5d7b6887adea))

## [2.1.3](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.1.2...oci-grafana-operator-v2.1.3) (2026-03-18)


### Dependency Updates

* update helm release grafana-operator to v5.22.1 ([#724](https://github.com/dis-way/gitops-manifests/issues/724)) ([4eaf35f](https://github.com/dis-way/gitops-manifests/commit/4eaf35f9b99fe6f555c23800b73e4798771d14df))

## [2.1.2](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.1.1...oci-grafana-operator-v2.1.2) (2026-03-02)


### Dependency Updates

* update helm release grafana-operator to v5.22.0 ([#631](https://github.com/dis-way/gitops-manifests/issues/631)) ([f11d8fc](https://github.com/dis-way/gitops-manifests/commit/f11d8fccb143559093069a6054f22285a9efe8e6))

## [2.1.1](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.1.0...oci-grafana-operator-v2.1.1) (2026-02-26)


### Bug Fixes

* **grafana-operator:** add pod annotations ([#608](https://github.com/dis-way/gitops-manifests/issues/608)) ([42eda7c](https://github.com/dis-way/gitops-manifests/commit/42eda7c478e53680a41e3a4b07b958ae886bc066))

## [2.1.0](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v2.0.0...oci-grafana-operator-v2.1.0) (2026-02-25)


### Features

* remove operators from linkerd mesh and move them to syspool ([#552](https://github.com/dis-way/gitops-manifests/issues/552)) ([66f1a91](https://github.com/dis-way/gitops-manifests/commit/66f1a91fad196c980fb2dbd63ed8b42d3d7c8867))

## [2.0.0](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v1.4.0...oci-grafana-operator-v2.0.0) (2026-01-15)


### ⚠ BREAKING CHANGES

* update helm release grafana-operator to v5.21.4 ([#47](https://github.com/dis-way/gitops-manifests/issues/47))

### Features

* update helm release grafana-operator to v5.21.4 ([#47](https://github.com/dis-way/gitops-manifests/issues/47)) ([de92a8b](https://github.com/dis-way/gitops-manifests/commit/de92a8b169e856f32280ffdf0db9f0ff9991e229))

## [1.4.0](https://github.com/dis-way/gitops-manifests/compare/oci-grafana-operator-v1.3.0...oci-grafana-operator-v1.4.0) (2026-01-15)


### Features

* Add Grafana Operator and blackbox-exporter ([#45](https://github.com/dis-way/gitops-manifests/issues/45)) ([f6a48a4](https://github.com/dis-way/gitops-manifests/commit/f6a48a440a4dc053d1caf20c0ac868b9d80be20a))
