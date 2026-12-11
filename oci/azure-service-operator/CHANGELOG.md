# Changelog

## [1.6.0](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.5.2...oci-azure-service-operator-v1.6.0) (2026-12-11)


### Features

* **azure-service-operator:** cover storage.azure.com and admit dis-blob-operator in the ASO write policy ([#2684](https://github.com/dis-way/gitops-manifests/issues/2684)) ([8adce09](https://github.com/dis-way/gitops-manifests/commit/8adce09943a74e6e7b155e9950531b0d2b6ddb2c))

## [1.5.2](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.5.1...oci-azure-service-operator-v1.5.2) (2026-12-03)


### Dependency Updates

* update helm release azure-service-operator to v2.23.0 ([#2637](https://github.com/dis-way/gitops-manifests/issues/2637)) ([4405850](https://github.com/dis-way/gitops-manifests/commit/4405850a5a05d6f66f8c3123d1491918cab3cfd0))

## [1.5.1](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.5.0...oci-azure-service-operator-v1.5.1) (2026-11-25)


### Dependency Updates

* update helm release azure-service-operator to v2.22.0 ([#2461](https://github.com/dis-way/gitops-manifests/issues/2461)) ([cdc5d28](https://github.com/dis-way/gitops-manifests/commit/cdc5d284aedca540c0a06adfcb53da5215bd3a7d))
* update helm release azure-service-operator to v2.22.0 ([#2461](https://github.com/dis-way/gitops-manifests/issues/2461)) ([71cb2ec](https://github.com/dis-way/gitops-manifests/commit/71cb2ec4c765ec1ffd8f54dfa9f9282eb87e463b))

## [1.5.0](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.4.5...oci-azure-service-operator-v1.5.0) (2026-11-06)


### Features

* **azure-service-operator:** restrict ASO writes in product namespaces to the platform operators ([#2414](https://github.com/dis-way/gitops-manifests/issues/2414)) ([6a989fa](https://github.com/dis-way/gitops-manifests/commit/6a989fa3cfb00f02c4fc81e0e2ddd1d054ec117c))

## [1.4.5](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.4.4...oci-azure-service-operator-v1.4.5) (2026-10-05)


### Dependency Updates

* update helm release azure-service-operator to v2.21.1 ([#1441](https://github.com/dis-way/gitops-manifests/issues/1441)) ([1eea2cb](https://github.com/dis-way/gitops-manifests/commit/1eea2cb30600bc67ee39e9b9a148888048f744f2))

## [1.4.4](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.4.3...oci-azure-service-operator-v1.4.4) (2026-08-19)


### Dependency Updates

* update helm release azure-service-operator to v2.20.0 ([#1307](https://github.com/dis-way/gitops-manifests/issues/1307)) ([83632ed](https://github.com/dis-way/gitops-manifests/commit/83632edb0e27bffc33872d9cdee89a3554fb26d8))

## [1.4.3](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.4.2...oci-azure-service-operator-v1.4.3) (2026-05-22)


### Dependency Updates

* update helm release azure-service-operator to v2.19.0 ([#986](https://github.com/dis-way/gitops-manifests/issues/986)) ([b406d5b](https://github.com/dis-way/gitops-manifests/commit/b406d5b3ca2ea528c6ede3868740abfd703ff98e))

## [1.4.2](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.4.1...oci-azure-service-operator-v1.4.2) (2026-03-02)


### Dependency Updates

* update helm release azure-service-operator to v2.18.0 ([#621](https://github.com/dis-way/gitops-manifests/issues/621)) ([44844fe](https://github.com/dis-way/gitops-manifests/commit/44844fe6bb9c1e9fcacf39e2b5ded0afa55782a7))

## [1.4.1](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.4.0...oci-azure-service-operator-v1.4.1) (2026-02-17)


### Bug Fixes

* add releaseName to multitenancy HelmReleases ([#446](https://github.com/dis-way/gitops-manifests/issues/446)) ([85a1182](https://github.com/dis-way/gitops-manifests/commit/85a1182e4c1cba6db327bbf4a9fe5d174f0a5b0c))

## [1.4.0](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.3.1...oci-azure-service-operator-v1.4.0) (2026-02-04)


### Features

* **policies:** Add Linkerd policies and READMEs ([#262](https://github.com/dis-way/gitops-manifests/issues/262)) ([a088422](https://github.com/dis-way/gitops-manifests/commit/a0884220f04e3bc94dc88705b05b102d5366c201))

## [1.3.1](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.3.0...oci-azure-service-operator-v1.3.1) (2026-02-03)


### Features

* linkerd policy allow health check aso ([#236](https://github.com/dis-way/gitops-manifests/issues/236)) ([0c6ff52](https://github.com/dis-way/gitops-manifests/commit/0c6ff52a04f79aa0eed6397a8d491fa88129a11c))

## [1.3.0](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.2.0...oci-azure-service-operator-v1.3.0) (2026-02-03)


### Features

* Fix dependsOn namespace in multitenancy ([#230](https://github.com/dis-way/gitops-manifests/issues/230)) ([41b89ad](https://github.com/dis-way/gitops-manifests/commit/41b89ad8b67635331549136fb4370739e05b2f1f))

## [1.2.0](https://github.com/dis-way/gitops-manifests/compare/oci-azure-service-operator-v1.1.1...oci-azure-service-operator-v1.2.0) (2026-01-30)


### Features

* restructure azure service operator manifest with overlays for apps, multitenancy and base ([#148](https://github.com/dis-way/gitops-manifests/issues/148)) ([3458c33](https://github.com/dis-way/gitops-manifests/commit/3458c3311dfed8d70c94a2acd2538ba96f2e6e81))

## [1.1.1](https://github.com/Altinn/altinn-platform/compare/flux-oci-azure-service-operator-v1.1.0...flux-oci-azure-service-operator-v1.1.1) (2026-01-23)


### Dependency Updates

* update ASO Helm chart version to v2.17.0 ([#3011](https://github.com/Altinn/altinn-platform/issues/3011)) ([a8e3119](https://github.com/Altinn/altinn-platform/commit/a8e3119685d254556ef9bf6abed277001a9060a3))
