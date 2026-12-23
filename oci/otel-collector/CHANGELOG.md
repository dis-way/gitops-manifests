# Changelog

## [2.5.0](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v2.4.0...oci-otel-collector-v2.5.0) (2026-12-23)


### Features

* **otel-collector:** read the metrics of the DIS DB servers on admin clusters ([#2855](https://github.com/dis-way/gitops-manifests/issues/2855)) ([f990177](https://github.com/dis-way/gitops-manifests/commit/f990177897ee1a96b3fa85d4c4da005b410ad133))

## [2.4.0](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v2.3.1...oci-otel-collector-v2.4.0) (2026-12-11)


### Features

* **otel-collector:** forward Traefik metrics to Altinn Studio in apps clusters ([#2696](https://github.com/dis-way/gitops-manifests/issues/2696)) ([8a75379](https://github.com/dis-way/gitops-manifests/commit/8a753791023e2575baf890c6dbe27b81948de073))


### Dependency Updates

* update ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-contrib docker tag to v0.167.0 ([#2697](https://github.com/dis-way/gitops-manifests/issues/2697)) ([f79981a](https://github.com/dis-way/gitops-manifests/commit/f79981acd7079e6123aad6969e65982c00bfe5b1))

## [2.3.1](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v2.3.0...oci-otel-collector-v2.3.1) (2026-12-01)


### Dependency Updates

* update ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-contrib docker tag to v0.166.0 ([#2318](https://github.com/dis-way/gitops-manifests/issues/2318)) ([09630ee](https://github.com/dis-way/gitops-manifests/commit/09630eead5426104c3ca59c3af04e84783fb025e))

## [2.3.0](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v2.2.1...oci-otel-collector-v2.3.0) (2026-11-09)


### Features

* **otel-collector:** forward Traefik traces to Altinn Studio in apps clusters ([#2444](https://github.com/dis-way/gitops-manifests/issues/2444)) ([e5a2900](https://github.com/dis-way/gitops-manifests/commit/e5a2900cfc777b39b350041e373358294fc39343))

## [2.2.1](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v2.2.0...oci-otel-collector-v2.2.1) (2026-11-05)


### Bug Fixes

* **otel-collector:** read the flux-system connection string via a ClusterSecretStore ([#2421](https://github.com/dis-way/gitops-manifests/issues/2421)) ([839ea72](https://github.com/dis-way/gitops-manifests/commit/839ea7283ba92b759d623051f581bfb46af7dc94))

## [2.2.0](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v2.1.3...oci-otel-collector-v2.2.0) (2026-11-05)


### Features

* **otel-collector:** lower default trace sampling ([#2416](https://github.com/dis-way/gitops-manifests/issues/2416)) ([94ef7ab](https://github.com/dis-way/gitops-manifests/commit/94ef7ab787832718406a76afae097848eea20d45))
* **otel-collector:** sync the App Insights connection string into flux-system ([#2417](https://github.com/dis-way/gitops-manifests/issues/2417)) ([83c5efc](https://github.com/dis-way/gitops-manifests/commit/83c5efca35de72d874d23abc3f842c5c2dc3b1a5))

## [2.1.3](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v2.1.2...oci-otel-collector-v2.1.3) (2026-10-26)


### Dependency Updates

* update ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-contrib docker tag to v0.163.2 ([#1890](https://github.com/dis-way/gitops-manifests/issues/1890)) ([9e13218](https://github.com/dis-way/gitops-manifests/commit/9e1321890d267565525963cc9086ba6d0464c287))

## [2.1.2](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v2.1.1...oci-otel-collector-v2.1.2) (2026-10-21)


### Bug Fixes

* **otel-collector:** sample envoy 4xx traces and drop duplicate span attributes ([#2171](https://github.com/dis-way/gitops-manifests/issues/2171)) ([71b9419](https://github.com/dis-way/gitops-manifests/commit/71b94194880c2b2b2f25c1cbbebc487534cd035e))

## [2.1.1](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v2.1.0...oci-otel-collector-v2.1.1) (2026-10-15)


### Bug Fixes

* **otel-collector:** stop dropping traces under load ([#2053](https://github.com/dis-way/gitops-manifests/issues/2053)) ([9469706](https://github.com/dis-way/gitops-manifests/commit/94697068b77133c69a1579c7224b6e1328dcfe28))

## [2.1.0](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v2.0.0...oci-otel-collector-v2.1.0) (2026-10-07)


### Features

* **otel-collector:** scrape the Valkey pods of every Cache ([#1914](https://github.com/dis-way/gitops-manifests/issues/1914)) ([548558a](https://github.com/dis-way/gitops-manifests/commit/548558a2868e9649501e24732b11fd355211da1c))

## [2.0.0](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.5.1...oci-otel-collector-v2.0.0) (2026-10-07)


### ⚠ BREAKING CHANGES

* OTel SDK auto-instrumentation via operator annotations ([#1664](https://github.com/dis-way/gitops-manifests/issues/1664))

### Features

* OTel SDK auto-instrumentation via operator annotations ([#1664](https://github.com/dis-way/gitops-manifests/issues/1664)) ([d99bfa4](https://github.com/dis-way/gitops-manifests/commit/d99bfa42b69fc6f84ba840bbeb93b6647cfbb484))


### Bug Fixes

* **otel-collector:** give log records a message so App Insights keeps them ([#1896](https://github.com/dis-way/gitops-manifests/issues/1896)) ([3fe24bf](https://github.com/dis-way/gitops-manifests/commit/3fe24bfad9a688d3e1ce016cebac6aba51c231da))
* **otel-collector:** stop key-not-found warnings when splitting envoy URLs ([#1893](https://github.com/dis-way/gitops-manifests/issues/1893)) ([f2b47be](https://github.com/dis-way/gitops-manifests/commit/f2b47be06f8a5e6815ad8336bf866d5cb0b8f4f7))

## [1.5.1](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.5.0...oci-otel-collector-v1.5.1) (2026-10-06)


### Dependency Updates

* update opentelemetry-collector-contrib docker tag to v0.161.0 ([#1886](https://github.com/dis-way/gitops-manifests/issues/1886)) ([291fffd](https://github.com/dis-way/gitops-manifests/commit/291fffd159a500e13135d5fe8235f0de8a4e503a))

## [1.5.0](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.4.2...oci-otel-collector-v1.5.0) (2026-10-06)


### Features

* **otel-collector:** route envoy access logs through their own pipeline ([#1871](https://github.com/dis-way/gitops-manifests/issues/1871)) ([50b3736](https://github.com/dis-way/gitops-manifests/commit/50b373673809075f131b3d4c81380f16d4af6cc3))
* **otel-collector:** scrape pods that opt in with the dis.otel/scrape label ([#1797](https://github.com/dis-way/gitops-manifests/issues/1797)) ([273c79c](https://github.com/dis-way/gitops-manifests/commit/273c79c1b29a67e1a4ea0939e6b3b9eaec965b1b))

## [1.4.2](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.4.1...oci-otel-collector-v1.4.2) (2026-09-15)


### Bug Fixes

* **otel-collector:** transform envoy traces to make them display correctly in azure ([#1582](https://github.com/dis-way/gitops-manifests/issues/1582)) ([e7455e4](https://github.com/dis-way/gitops-manifests/commit/e7455e4559ed163bd5fa10f1fb6512d86dfdaeac))

## [1.4.1](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.4.0...oci-otel-collector-v1.4.1) (2026-03-18)


### Bug Fixes

* allow all pods to send otel data ([#755](https://github.com/dis-way/gitops-manifests/issues/755)) ([a8a0f79](https://github.com/dis-way/gitops-manifests/commit/a8a0f79a575c6b7810217a2d56c0e7fe753ae752))

## [1.4.0](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.3.3...oci-otel-collector-v1.4.0) (2026-02-18)


### Features

* **oci/headscale:** add Headscale package ([#477](https://github.com/dis-way/gitops-manifests/issues/477)) ([ce2d252](https://github.com/dis-way/gitops-manifests/commit/ce2d25252810e7884e9eb293c1e22d1901dcdda3))

## [1.3.3](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.3.2...oci-otel-collector-v1.3.3) (2026-02-16)


### Bug Fixes

* add safe-to-evict to pods to signal autoscaler can evict pods ([#379](https://github.com/dis-way/gitops-manifests/issues/379)) ([767c697](https://github.com/dis-way/gitops-manifests/commit/767c697dfec081e78dc5525661296bb896a77a30))

## [1.3.2](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.3.1...oci-otel-collector-v1.3.2) (2026-02-05)


### Bug Fixes

* **otel-collector:** reduce sampling rate and remove unused attributes ([#293](https://github.com/dis-way/gitops-manifests/issues/293)) ([e83e2de](https://github.com/dis-way/gitops-manifests/commit/e83e2de086820bad73598b574b7ba7ee84445de6))

## [1.3.1](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.3.0...oci-otel-collector-v1.3.1) (2026-02-02)


### Bug Fixes

* **otel-collector:** set proxyProtocol to unknown for OTLP HTTP port ([#220](https://github.com/dis-way/gitops-manifests/issues/220)) ([eb97f9e](https://github.com/dis-way/gitops-manifests/commit/eb97f9e7523f835033e437ab66d06195834ffd37))

## [1.3.0](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.2.1...oci-otel-collector-v1.3.0) (2026-02-02)


### Features

* **otel-collector:** allow ingress from all meshed pods ([#212](https://github.com/dis-way/gitops-manifests/issues/212)) ([ec356c5](https://github.com/dis-way/gitops-manifests/commit/ec356c5c26dfce553080e7df24b93fb2d4a61661))

## [1.2.1](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.2.0...oci-otel-collector-v1.2.1) (2026-01-30)


### Bug Fixes

* filter noisy traefik ssl-cert error logs ([#161](https://github.com/dis-way/gitops-manifests/issues/161)) ([3c5e797](https://github.com/dis-way/gitops-manifests/commit/3c5e797501118f6153963d9c0d74fac7a92c0273))

## [1.2.0](https://github.com/dis-way/gitops-manifests/compare/oci-otel-collector-v1.1.3...oci-otel-collector-v1.2.0) (2026-01-29)


### Features

* default sampling rate is set to 10 percent ([#135](https://github.com/dis-way/gitops-manifests/issues/135)) ([e8e8fa1](https://github.com/dis-way/gitops-manifests/commit/e8e8fa1173500b5a511fcdf05d34ffcae2dbe23c))
* restructure otel manifests with base and overlays ([#132](https://github.com/dis-way/gitops-manifests/issues/132)) ([2946a6e](https://github.com/dis-way/gitops-manifests/commit/2946a6ebcfabd340ecf419a24ecd243bdcb52234))

## [1.1.3](https://github.com/Altinn/altinn-platform/compare/flux-oci-otel-collector-v1.1.2...flux-oci-otel-collector-v1.1.3) (2026-01-15)


### Bug Fixes

* add kuberneteswrapper to heavy sampling rule ([#2939](https://github.com/Altinn/altinn-platform/issues/2939)) ([29a037e](https://github.com/Altinn/altinn-platform/commit/29a037e042764e8201be4e0e7baa81388af6bc49))

## [1.1.2](https://github.com/Altinn/altinn-platform/compare/flux-oci-otel-collector-v1.1.1...flux-oci-otel-collector-v1.1.2) (2026-01-09)


### Bug Fixes

* add missing file sa-rbac.yaml to kustomization.yaml ([#2886](https://github.com/Altinn/altinn-platform/issues/2886)) ([cca844a](https://github.com/Altinn/altinn-platform/commit/cca844aa1198904c71c93a38ac49edb7f7d76d8c))

## [1.1.1](https://github.com/Altinn/altinn-platform/compare/flux-oci-otel-collector-v1.1.0...flux-oci-otel-collector-v1.1.1) (2026-01-09)


### Bug Fixes

* postbuild subsctitute replaces workload identity setup. Double $$ should result in no replace and correct value after substitute ([#2882](https://github.com/Altinn/altinn-platform/issues/2882)) ([569918b](https://github.com/Altinn/altinn-platform/commit/569918b8ef01cf7b6d3935061a7e96120338c38e))

## [1.1.0](https://github.com/Altinn/altinn-platform/compare/flux-oci-otel-collector-v1.0.1...flux-oci-otel-collector-v1.1.0) (2026-01-09)


### Features

* enable metrics service for otel collector ([#2830](https://github.com/Altinn/altinn-platform/issues/2830)) ([563ed10](https://github.com/Altinn/altinn-platform/commit/563ed105eb38e5d6b90a1a265cb8828eaaff50a4))

## [1.0.1](https://github.com/Altinn/altinn-platform/compare/flux-oci-otel-collector-v1.0.0...flux-oci-otel-collector-v1.0.1) (2025-11-27)


### Bug Fixes

* Point OpenTelemetry images to altinncr GHCR ([#2469](https://github.com/Altinn/altinn-platform/issues/2469)) ([32fd188](https://github.com/Altinn/altinn-platform/commit/32fd188f3c1604204639aceabcca9cb5256a4ca5))
