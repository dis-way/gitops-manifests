# Changelog

## [1.15.2](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.15.1...oci-external-secrets-operator-v1.15.2) (2026-12-22)


### Dependency Updates

* update helm release external-secrets to v3 ([#2827](https://github.com/dis-way/gitops-manifests/issues/2827)) ([aa42942](https://github.com/dis-way/gitops-manifests/commit/aa42942607dc7eeb8ccf0e6e3ce9741fa10052e1))

## [1.15.1](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.15.0...oci-external-secrets-operator-v1.15.1) (2026-12-02)


### Dependency Updates

* update helm release external-secrets to v2.15.0 ([#2556](https://github.com/dis-way/gitops-manifests/issues/2556)) ([41da15c](https://github.com/dis-way/gitops-manifests/commit/41da15c57e0998e680b632d04ee1af8db09e7c5e))

## [1.15.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.14.0...oci-external-secrets-operator-v1.15.0) (2026-11-09)


### Features

* **external-secrets-operator:** add repository-scoped GitHub tokens for Flux dispatch ([#2424](https://github.com/dis-way/gitops-manifests/issues/2424)) ([94dbe4a](https://github.com/dis-way/gitops-manifests/commit/94dbe4a2a4c3e290339f1ca4884a6f970d93e222))

## [1.14.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.13.1...oci-external-secrets-operator-v1.14.0) (2026-11-05)


### Features

* **external-secrets-operator:** allow central-accesstoken-store in product- namespaces  ([#2425](https://github.com/dis-way/gitops-manifests/issues/2425)) ([288c6c0](https://github.com/dis-way/gitops-manifests/commit/288c6c065b5b1407d53ad8142eeb20be7b2453e3))

## [1.13.1](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.13.0...oci-external-secrets-operator-v1.13.1) (2026-11-03)


### Dependency Updates

* update helm release external-secrets to v2.14.0 ([#2328](https://github.com/dis-way/gitops-manifests/issues/2328)) ([4e6962a](https://github.com/dis-way/gitops-manifests/commit/4e6962a243a573dfdacb3b69304b663da4c368a0))

## [1.13.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.12.0...oci-external-secrets-operator-v1.13.0) (2026-11-03)


### Features

* add central access token ClusterSecretStore for multitenancy ([#2362](https://github.com/dis-way/gitops-manifests/issues/2362)) ([175509d](https://github.com/dis-way/gitops-manifests/commit/175509d5bd7716889301605db0f029257ec2013a))

## [1.12.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.11.0...oci-external-secrets-operator-v1.12.0) (2026-10-30)


### Features

* add kustomization for external-secrets-operator with HelmRepository and HelmRelease patches ([#2342](https://github.com/dis-way/gitops-manifests/issues/2342)) ([c3c7ec9](https://github.com/dis-way/gitops-manifests/commit/c3c7ec978e223fe554b8d659f729ddad267ba798))

## [1.11.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.10.1...oci-external-secrets-operator-v1.11.0) (2026-10-30)


### Features

* **external-secrets-operator:** add dis-system-store to multitenancy ([#2343](https://github.com/dis-way/gitops-manifests/issues/2343)) ([f371298](https://github.com/dis-way/gitops-manifests/commit/f371298317c542f0536cb706758f334cd6463842))

## [1.10.1](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.10.0...oci-external-secrets-operator-v1.10.1) (2026-10-26)


### Dependency Updates

* update helm release external-secrets to v2.13.0 ([#1888](https://github.com/dis-way/gitops-manifests/issues/1888)) ([2aaa349](https://github.com/dis-way/gitops-manifests/commit/2aaa349db6d2d1afbd9132ce9628b9c6c4e14d48))

## [1.10.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.9.1...oci-external-secrets-operator-v1.10.0) (2026-10-15)


### Features

* **external-secrets-operator:** dis-system-store on apps clusters, protect stores from pruning ([#2004](https://github.com/dis-way/gitops-manifests/issues/2004)) ([ad60077](https://github.com/dis-way/gitops-manifests/commit/ad60077e782b2e448b552d81d21376616bbd4ffb))

## [1.9.1](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.9.0...oci-external-secrets-operator-v1.9.1) (2026-10-05)


### Dependency Updates

* update helm release external-secrets to v2.11.0 ([#1490](https://github.com/dis-way/gitops-manifests/issues/1490)) ([fa32173](https://github.com/dis-way/gitops-manifests/commit/fa32173c26e6d041f776849b91cd1d8b7fa48375))

## [1.9.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.8.0...oci-external-secrets-operator-v1.9.0) (2026-09-30)


### Features

* **external-secrets-operator:** add adminservices overlay with dis-system SecretStore ([#1747](https://github.com/dis-way/gitops-manifests/issues/1747)) ([25abcb4](https://github.com/dis-way/gitops-manifests/commit/25abcb4358eb587b315ae08e2755cccddb7828d6))

## [1.8.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.7.0...oci-external-secrets-operator-v1.8.0) (2026-09-16)


### Features

* **external-secrets-operator:** add platform-aks layer ([#1598](https://github.com/dis-way/gitops-manifests/issues/1598)) ([de6d486](https://github.com/dis-way/gitops-manifests/commit/de6d486b4b2147193428a61a84c42ff8b215fe8b))

## [1.7.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.10...oci-external-secrets-operator-v1.7.0) (2026-09-14)


### Features

* **oci/external-secrets-operator:** add Key Vault ClusterSecretStores ([#1555](https://github.com/dis-way/gitops-manifests/issues/1555)) ([4c7bd5a](https://github.com/dis-way/gitops-manifests/commit/4c7bd5ac7193860a23a6e6424674b455768c6f32))

## [1.6.10](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.9...oci-external-secrets-operator-v1.6.10) (2026-09-09)


### Bug Fixes

* external secret operator was unmeshed so no linker policies needed ([#1465](https://github.com/dis-way/gitops-manifests/issues/1465)) ([283bed9](https://github.com/dis-way/gitops-manifests/commit/283bed9e526df2ba4f49dd3714a0ce76e1f47cbb))

## [1.6.9](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.8...oci-external-secrets-operator-v1.6.9) (2026-08-18)


### Dependency Updates

* update helm release external-secrets to v2.9.0 ([#1357](https://github.com/dis-way/gitops-manifests/issues/1357)) ([12b36f5](https://github.com/dis-way/gitops-manifests/commit/12b36f5bb657292a24842d4ed2c80c1c5cd52227))

## [1.6.8](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.7...oci-external-secrets-operator-v1.6.8) (2026-07-10)


### Dependency Updates

* update helm release external-secrets to v2.7.0 ([#1177](https://github.com/dis-way/gitops-manifests/issues/1177)) ([51517af](https://github.com/dis-way/gitops-manifests/commit/51517af106e874bab5cbc7688760f53738f4c8b1))

## [1.6.7](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.6...oci-external-secrets-operator-v1.6.7) (2026-05-22)


### Dependency Updates

* update helm release external-secrets to v2.5.0 ([#1062](https://github.com/dis-way/gitops-manifests/issues/1062)) ([5ddb1ef](https://github.com/dis-way/gitops-manifests/commit/5ddb1ef3cefad188c308a02508c93a54b8b86e6e))

## [1.6.6](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.5...oci-external-secrets-operator-v1.6.6) (2026-05-13)


### Dependency Updates

* update helm release external-secrets to v2.4.1 ([#1011](https://github.com/dis-way/gitops-manifests/issues/1011)) ([b225030](https://github.com/dis-way/gitops-manifests/commit/b225030815bcc71893e42baa8eda33b9f1d983d7))

## [1.6.5](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.4...oci-external-secrets-operator-v1.6.5) (2026-04-28)


### Dependency Updates

* update helm release external-secrets to v2.4.0 ([#987](https://github.com/dis-way/gitops-manifests/issues/987)) ([324be85](https://github.com/dis-way/gitops-manifests/commit/324be85c066a600d8d3c5d05e4ce047c17c2df4a))

## [1.6.4](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.3...oci-external-secrets-operator-v1.6.4) (2026-04-15)


### Dependency Updates

* update helm release external-secrets to v2.3.0 ([#883](https://github.com/dis-way/gitops-manifests/issues/883)) ([f84c7db](https://github.com/dis-way/gitops-manifests/commit/f84c7dbb5945fbf5dad3f1c77b097d62665acc83))

## [1.6.3](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.2...oci-external-secrets-operator-v1.6.3) (2026-03-24)


### Dependency Updates

* update helm release external-secrets to v2.2.0 ([#798](https://github.com/dis-way/gitops-manifests/issues/798)) ([81856a2](https://github.com/dis-way/gitops-manifests/commit/81856a23ed6c6432de4ee2cb056d21f6dc5a631d))

## [1.6.2](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.1...oci-external-secrets-operator-v1.6.2) (2026-03-11)


### Dependency Updates

* update helm release external-secrets to v2.1.0 ([#697](https://github.com/dis-way/gitops-manifests/issues/697)) ([cd65ddd](https://github.com/dis-way/gitops-manifests/commit/cd65ddd2eb2c47ba00526babd30c9b2080fd2727))

## [1.6.1](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.6.0...oci-external-secrets-operator-v1.6.1) (2026-02-25)


### Dependency Updates

* update helm release external-secrets to v2.0.1 ([#548](https://github.com/dis-way/gitops-manifests/issues/548)) ([ba43a3b](https://github.com/dis-way/gitops-manifests/commit/ba43a3bd7e62c46474a1d97736d41e2474113cd0))

## [1.6.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.5.4...oci-external-secrets-operator-v1.6.0) (2026-02-25)


### Features

* remove operators from linkerd mesh and move them to syspool ([#552](https://github.com/dis-way/gitops-manifests/issues/552)) ([66f1a91](https://github.com/dis-way/gitops-manifests/commit/66f1a91fad196c980fb2dbd63ed8b42d3d7c8867))

## [1.5.4](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.5.3...oci-external-secrets-operator-v1.5.4) (2026-02-17)


### Bug Fixes

* add releaseName to multitenancy HelmReleases ([#446](https://github.com/dis-way/gitops-manifests/issues/446)) ([85a1182](https://github.com/dis-way/gitops-manifests/commit/85a1182e4c1cba6db327bbf4a9fe5d174f0a5b0c))

## [1.5.3](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.5.2...oci-external-secrets-operator-v1.5.3) (2026-02-16)


### Bug Fixes

* fix correct placement of podAnnotations ([#394](https://github.com/dis-way/gitops-manifests/issues/394)) ([e07c5ca](https://github.com/dis-way/gitops-manifests/commit/e07c5ca1cf162af0cec8a12e654fccb0ae123f3d))

## [1.5.2](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.5.1...oci-external-secrets-operator-v1.5.2) (2026-02-16)


### Bug Fixes

* add safe-to-evict to pods to signal autoscaler can evict pods ([#379](https://github.com/dis-way/gitops-manifests/issues/379)) ([767c697](https://github.com/dis-way/gitops-manifests/commit/767c697dfec081e78dc5525661296bb896a77a30))

## [1.5.1](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.5.0...oci-external-secrets-operator-v1.5.1) (2026-02-10)


### Dependency Updates

* update helm release external-secrets to v2 ([#329](https://github.com/dis-way/gitops-manifests/issues/329)) ([9044422](https://github.com/dis-way/gitops-manifests/commit/90444221fbb3dc299c5a3750915e04567534670d))

## [1.5.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.4.0...oci-external-secrets-operator-v1.5.0) (2026-02-04)


### Features

* **policies:** Add Linkerd policies and READMEs ([#262](https://github.com/dis-way/gitops-manifests/issues/262)) ([a088422](https://github.com/dis-way/gitops-manifests/commit/a0884220f04e3bc94dc88705b05b102d5366c201))

## [1.4.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.3.0...oci-external-secrets-operator-v1.4.0) (2026-02-03)


### Features

* add Linkerd policies for external-secrets ([#237](https://github.com/dis-way/gitops-manifests/issues/237)) ([a5af53a](https://github.com/dis-way/gitops-manifests/commit/a5af53a6d6c1dbe90871db6ae340b8e8d2a91c9e))

## [1.3.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.2.1...oci-external-secrets-operator-v1.3.0) (2026-02-02)


### Features

* **external-secrets:** add linkerd policy for webhook ([#208](https://github.com/dis-way/gitops-manifests/issues/208)) ([e1a62a8](https://github.com/dis-way/gitops-manifests/commit/e1a62a86ff116c37ad04a73173a4350a0fb5dafe))

## [1.2.1](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.2.0...oci-external-secrets-operator-v1.2.1) (2026-02-02)


### Dependency Updates

* update helm release external-secrets to v1.3.1 ([#126](https://github.com/dis-way/gitops-manifests/issues/126)) ([25d76c3](https://github.com/dis-way/gitops-manifests/commit/25d76c3f16489876520ad92ad3eca60f86f9a25a))

## [1.2.1](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.2.0...oci-external-secrets-operator-v1.2.1) (2026-02-02)


### Dependency Updates

* update helm release external-secrets to v1.3.1 ([#126](https://github.com/dis-way/gitops-manifests/issues/126)) ([25d76c3](https://github.com/dis-way/gitops-manifests/commit/25d76c3f16489876520ad92ad3eca60f86f9a25a))

## [1.2.0](https://github.com/dis-way/gitops-manifests/compare/oci-external-secrets-operator-v1.1.1...oci-external-secrets-operator-v1.2.0) (2026-01-29)


### Features

* add external secrets operator ([#121](https://github.com/dis-way/gitops-manifests/issues/121)) ([1a983b3](https://github.com/dis-way/gitops-manifests/commit/1a983b380f5a71e65e245e1b6d9c8949efbcc6e1))

## [1.1.1](https://github.com/Altinn/altinn-platform/compare/flux-oci-external-secrets-operator-v1.1.0...flux-oci-external-secrets-operator-v1.1.1) (2026-01-22)


### Dependency Updates

* update helm release external-secrets to v1.2.1 ([#2986](https://github.com/Altinn/altinn-platform/issues/2986)) ([bbcf451](https://github.com/Altinn/altinn-platform/commit/bbcf451e046fdfe43ee8e11ece78cd0916931e18))

## [1.1.1](https://github.com/Altinn/altinn-platform/compare/flux-oci-external-secrets-operator-v1.1.0...flux-oci-external-secrets-operator-v1.1.1) (2026-01-22)


### Dependency Updates

* update helm release external-secrets to v1.2.1 ([#2986](https://github.com/Altinn/altinn-platform/issues/2986)) ([bbcf451](https://github.com/Altinn/altinn-platform/commit/bbcf451e046fdfe43ee8e11ece78cd0916931e18))
