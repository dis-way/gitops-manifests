# Changelog

## [2.0.7](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v2.0.6...oci-tailscale-subnet-router-v2.0.7) (2026-12-21)


### Dependency Updates

* update tailscale/tailscale docker tag to v1.106.6 ([#2803](https://github.com/dis-way/gitops-manifests/issues/2803)) ([c0a109a](https://github.com/dis-way/gitops-manifests/commit/c0a109aa407906d85f53037df1b53ecc3e0225c8))

## [2.0.6](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v2.0.5...oci-tailscale-subnet-router-v2.0.6) (2026-12-15)


### Dependency Updates

* update tailscale/tailscale docker tag to v1.106.5 ([#2716](https://github.com/dis-way/gitops-manifests/issues/2716)) ([1fcd67b](https://github.com/dis-way/gitops-manifests/commit/1fcd67b19d9d54c1602cc22bc51c20e3c665a423))

## [2.0.5](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v2.0.4...oci-tailscale-subnet-router-v2.0.5) (2026-12-07)


### Dependency Updates

* update tailscale/tailscale docker tag to v1.106.4 ([#2656](https://github.com/dis-way/gitops-manifests/issues/2656)) ([89ecbf5](https://github.com/dis-way/gitops-manifests/commit/89ecbf54e6e02f22782fef3b09990649c22bcf3f))

## [2.0.4](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v2.0.3...oci-tailscale-subnet-router-v2.0.4) (2026-12-01)


### Dependency Updates

* update tailscale/tailscale docker tag to v1.104.7 ([#2534](https://github.com/dis-way/gitops-manifests/issues/2534)) ([7087d04](https://github.com/dis-way/gitops-manifests/commit/7087d045a9e21259b1770c25309d7167d99661b9))

## [2.0.3](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v2.0.2...oci-tailscale-subnet-router-v2.0.3) (2026-10-30)


### Dependency Updates

* update tailscale/tailscale docker tag to v1.104.4 ([#2354](https://github.com/dis-way/gitops-manifests/issues/2354)) ([2bfb505](https://github.com/dis-way/gitops-manifests/commit/2bfb505758fe516e86d63a6b25b4cd889ecce68b))

## [2.0.2](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v2.0.1...oci-tailscale-subnet-router-v2.0.2) (2026-10-29)


### Dependency Updates

* update tailscale/tailscale docker tag to v1.104.2 ([#2340](https://github.com/dis-way/gitops-manifests/issues/2340)) ([d0655dd](https://github.com/dis-way/gitops-manifests/commit/d0655ddc24236f112cf85011dfd0dd724834905e))

## [2.0.1](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v2.0.0...oci-tailscale-subnet-router-v2.0.1) (2026-10-21)


### Bug Fixes

* **tailscale-subnet-router:** allow STUN to headscale and derper in the same cluster ([#2158](https://github.com/dis-way/gitops-manifests/issues/2158)) ([bb1744b](https://github.com/dis-way/gitops-manifests/commit/bb1744b74a49e9f6f52bf25a8e8778856dcbb0c9))

## [2.0.0](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v1.3.2...oci-tailscale-subnet-router-v2.0.0) (2026-10-17)


### ⚠ BREAKING CHANGES

* **tailscale-subnet-router:** TS_ADVERTISE_ROUTES is now required and has no default. A subnet router without advertised routes has no purpose.

### Features

* **tailscale-subnet-router:** add secrets layer for input variables ([#2100](https://github.com/dis-way/gitops-manifests/issues/2100)) ([3a56643](https://github.com/dis-way/gitops-manifests/commit/3a56643746577062972a2db01e228bdbc338e046))

## [1.3.2](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v1.3.1...oci-tailscale-subnet-router-v1.3.2) (2026-10-14)


### Bug Fixes

* **tailscale-subnet-router:** allow egress to internal Traefik entrypoint ([#2040](https://github.com/dis-way/gitops-manifests/issues/2040)) ([000fbc7](https://github.com/dis-way/gitops-manifests/commit/000fbc7858c71e6c4743f5f3625e4297e7540486))

## [1.3.1](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v1.3.0...oci-tailscale-subnet-router-v1.3.1) (2026-10-07)


### Bug Fixes

* **tailscale-subnet-router:** allow egress to in-cluster Traefik ([#1927](https://github.com/dis-way/gitops-manifests/issues/1927)) ([523be48](https://github.com/dis-way/gitops-manifests/commit/523be484da1181a456f12d4a63c9fa842680d859))

## [1.3.0](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v1.2.4...oci-tailscale-subnet-router-v1.3.0) (2026-10-07)


### Features

* **tailscale-subnet-router:** add network policies and harden pod ([#1878](https://github.com/dis-way/gitops-manifests/issues/1878)) ([15e064e](https://github.com/dis-way/gitops-manifests/commit/15e064e4df7e72ee556bc2616e8a9e9cf3099c25))

## [1.2.4](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v1.2.3...oci-tailscale-subnet-router-v1.2.4) (2026-09-29)


### Dependency Updates

* update tailscale/tailscale docker tag to v1.102.5 ([#1708](https://github.com/dis-way/gitops-manifests/issues/1708)) ([1e60faa](https://github.com/dis-way/gitops-manifests/commit/1e60faa871beef4fbb8d2158070cc08da79352dd))

## [1.2.3](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v1.2.2...oci-tailscale-subnet-router-v1.2.3) (2026-09-01)


### Bug Fixes

* **tailscale-subnet-router:** add missing get verb to events RBAC rule ([#1440](https://github.com/dis-way/gitops-manifests/issues/1440)) ([3e451c0](https://github.com/dis-way/gitops-manifests/commit/3e451c0d0a48ab3aa423e1574e96ad32d39f4452))

## [1.2.2](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v1.2.1...oci-tailscale-subnet-router-v1.2.2) (2026-08-26)


### Dependency Updates

* update tailscale/tailscale docker tag to v1.102.3 ([#1427](https://github.com/dis-way/gitops-manifests/issues/1427)) ([08712ff](https://github.com/dis-way/gitops-manifests/commit/08712ff821094ef5bf2fc5fadbbb25cb8acbdc18))

## [1.2.1](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v1.2.0...oci-tailscale-subnet-router-v1.2.1) (2026-08-21)


### Dependency Updates

* update tailscale/tailscale docker tag to v1.102.2 ([#1405](https://github.com/dis-way/gitops-manifests/issues/1405)) ([c5a080f](https://github.com/dis-way/gitops-manifests/commit/c5a080fe6a4206d5b49a04b639dfe15a18ff2296))

## [1.2.0](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v1.1.0...oci-tailscale-subnet-router-v1.2.0) (2026-04-10)


### Features

* Refactor TS_ADVERTISE_ROUTES into separate env var ([#868](https://github.com/dis-way/gitops-manifests/issues/868)) ([bf51987](https://github.com/dis-way/gitops-manifests/commit/bf51987087a268618dfbef8f930e7b5eadd4f591))

## [1.1.0](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v1.0.0...oci-tailscale-subnet-router-v1.1.0) (2026-03-24)


### Features

* Enable Auth-Once and raise memory request ([#795](https://github.com/dis-way/gitops-manifests/issues/795)) ([f48bcd7](https://github.com/dis-way/gitops-manifests/commit/f48bcd7bf2ce99e105dd443166fafc818c19fe62))

## [1.0.0](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v0.3.0...oci-tailscale-subnet-router-v1.0.0) (2026-03-18)


### Features

* **tailscale:** Use Recreate strategy and RBAC ([#761](https://github.com/dis-way/gitops-manifests/issues/761)) ([fb60ac2](https://github.com/dis-way/gitops-manifests/commit/fb60ac29486ee8892adf44275aaf3d53c67a8e50))

## [0.3.0](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v0.2.2...oci-tailscale-subnet-router-v0.3.0) (2026-03-18)


### ⚠ BREAKING CHANGES

* **tailscale:** stable release of tailscale-subnet-router ([#751](https://github.com/dis-way/gitops-manifests/issues/751))

### Features

* **tailscale:** stable release of tailscale-subnet-router ([#751](https://github.com/dis-way/gitops-manifests/issues/751)) ([7db0077](https://github.com/dis-way/gitops-manifests/commit/7db007797819b836be5e1bd9154b0d7c53781046))

## [0.2.2](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v0.2.1...oci-tailscale-subnet-router-v0.2.2) (2026-03-18)


### Bug Fixes

* **tailscale-subnet-router:** Add /var/run mount ([#746](https://github.com/dis-way/gitops-manifests/issues/746)) ([74d4b07](https://github.com/dis-way/gitops-manifests/commit/74d4b074d3b04d386e5873de7173c7184712b59e))

## [0.2.1](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v0.2.0...oci-tailscale-subnet-router-v0.2.1) (2026-03-18)


### Bug Fixes

* **tailscale-subnet-router:** Mount /root/.cache ([#739](https://github.com/dis-way/gitops-manifests/issues/739)) ([e0deba5](https://github.com/dis-way/gitops-manifests/commit/e0deba582883c98a7e4778832621ae22af0b1f51))

## [0.2.0](https://github.com/dis-way/gitops-manifests/compare/oci-tailscale-subnet-router-v0.1.0...oci-tailscale-subnet-router-v0.2.0) (2026-03-18)


### Features

* **oci:** Add tailscale-subnet-router package ([#731](https://github.com/dis-way/gitops-manifests/issues/731)) ([dc78258](https://github.com/dis-way/gitops-manifests/commit/dc782581ef3c10ba40bbe46b6e5b81810911c37d))
