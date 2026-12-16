# Changelog

## [1.3.8](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.3.7...oci-kyverno-v1.3.8) (2026-12-16)


### Bug Fixes

* **kyverno:** apply the webhook namespace exclusions ([#2763](https://github.com/dis-way/gitops-manifests/issues/2763)) ([9e1ba1f](https://github.com/dis-way/gitops-manifests/commit/9e1ba1facd2c87f055096bcec4f6b45af3aeea40))

## [1.3.7](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.3.6...oci-kyverno-v1.3.7) (2026-12-02)


### Dependency Updates

* update kyverno helm charts to v3.10.0 ([#2573](https://github.com/dis-way/gitops-manifests/issues/2573)) ([735d657](https://github.com/dis-way/gitops-manifests/commit/735d6573f27ea2f9a592bfe0eee3b71724a41387))

## [1.3.6](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.3.5...oci-kyverno-v1.3.6) (2026-10-29)


### Bug Fixes

* **kyverno:** run the admission controller with 3 replicas ([#2332](https://github.com/dis-way/gitops-manifests/issues/2332)) ([117e865](https://github.com/dis-way/gitops-manifests/commit/117e865155058a3b6f53a133c796bc178ffccdd3))


### Dependency Updates

* update kyverno helm charts to v3.9.2 ([#2299](https://github.com/dis-way/gitops-manifests/issues/2299)) ([1ccc466](https://github.com/dis-way/gitops-manifests/commit/1ccc4664293e99e950a99bdfbc3e1023a536ccc9))

## [1.3.5](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.3.4...oci-kyverno-v1.3.5) (2026-10-05)


### Dependency Updates

* update kyverno helm charts to v3.9.1 ([#1261](https://github.com/dis-way/gitops-manifests/issues/1261)) ([53d6802](https://github.com/dis-way/gitops-manifests/commit/53d6802962ac53154882f78dcb4cdf92377f3842))

## [1.3.4](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.3.3...oci-kyverno-v1.3.4) (2026-05-28)


### Bug Fixes

* **kyverno:** exclude kyverno namespace from Linkerd proxy injector webhook ([#1119](https://github.com/dis-way/gitops-manifests/issues/1119)) ([8fea260](https://github.com/dis-way/gitops-manifests/commit/8fea2609e57290f814c01ee9c1b364379830f9ae))

## [1.3.3](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.3.2...oci-kyverno-v1.3.3) (2026-05-22)


### Dependency Updates

* update kyverno helm charts ([#985](https://github.com/dis-way/gitops-manifests/issues/985)) ([19d5c65](https://github.com/dis-way/gitops-manifests/commit/19d5c6530d2494723025c77c789286b9fcc02343))

## [1.3.2](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.3.1...oci-kyverno-v1.3.2) (2026-03-19)


### Bug Fixes

* kyverno should ignore linkerd namespace ([#767](https://github.com/dis-way/gitops-manifests/issues/767)) ([ca634f7](https://github.com/dis-way/gitops-manifests/commit/ca634f7ed9293dc86f571ba3e5a356dce59a0513))

## [1.3.1](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.3.0...oci-kyverno-v1.3.1) (2026-02-26)


### Dependency Updates

* update kyverno helm charts to v3.7.1 ([#545](https://github.com/dis-way/gitops-manifests/issues/545)) ([cbe8f55](https://github.com/dis-way/gitops-manifests/commit/cbe8f55bc7ee5e586bff4f86ee5346beced60a25))

## [1.3.0](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.2.2...oci-kyverno-v1.3.0) (2026-02-19)


### Features

* kyverno policy exceptions for linkerd ([#490](https://github.com/dis-way/gitops-manifests/issues/490)) ([e6a261f](https://github.com/dis-way/gitops-manifests/commit/e6a261f5add0ec0f941f5c9759434e4651efcf77))

## [1.2.2](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.2.1...oci-kyverno-v1.2.2) (2026-02-17)


### Bug Fixes

* add releaseName to multitenancy HelmReleases ([#446](https://github.com/dis-way/gitops-manifests/issues/446)) ([85a1182](https://github.com/dis-way/gitops-manifests/commit/85a1182e4c1cba6db327bbf4a9fe5d174f0a5b0c))

## [1.2.1](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.2.0...oci-kyverno-v1.2.1) (2026-02-05)


### Dependency Updates

* update kyverno helm charts to v3.7.0 ([#294](https://github.com/dis-way/gitops-manifests/issues/294)) ([48b0209](https://github.com/dis-way/gitops-manifests/commit/48b02092789556182e0dc1fae224a370fb3d8e48))

## [1.2.0](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.1.1...oci-kyverno-v1.2.0) (2026-02-03)


### Features

* **kyverno:** enable metering with otel ([#239](https://github.com/dis-way/gitops-manifests/issues/239)) ([3f8b08f](https://github.com/dis-way/gitops-manifests/commit/3f8b08fbc859f4c711c7ef2c41327dbd4eb23454))

## [1.1.1](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.1.0...oci-kyverno-v1.1.1) (2026-01-30)


### Bug Fixes

* Point HelmReleases to kyverno repo ([#181](https://github.com/dis-way/gitops-manifests/issues/181)) ([f77fe26](https://github.com/dis-way/gitops-manifests/commit/f77fe26648b1f6b882623d4c5914d8557ce3547a))

## [1.1.0](https://github.com/dis-way/gitops-manifests/compare/oci-kyverno-v1.0.0...oci-kyverno-v1.1.0) (2026-01-30)


### Features

* Add Kyverno and Kyverno-policies ([#158](https://github.com/dis-way/gitops-manifests/issues/158)) ([e62260b](https://github.com/dis-way/gitops-manifests/commit/e62260b3f339b210ecc5778c8ea2d5b3a14b0d13))
