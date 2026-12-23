# Changelog

## [3.21.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.20.1...oci-traefik-v3.21.0) (2026-12-23)


### Features

* **traefik:** set the apps' security headers in the default hsts-header ([#2851](https://github.com/dis-way/gitops-manifests/issues/2851)) ([1a1a4a5](https://github.com/dis-way/gitops-manifests/commit/1a1a4a51b3d0eb8442f4ef1405daf501516fc809))

## [3.20.1](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.20.0...oci-traefik-v3.20.1) (2026-12-22)


### Bug Fixes

* **traefik:** pin the Traefik image to v3.7.23 ([#2841](https://github.com/dis-way/gitops-manifests/issues/2841)) ([40c3350](https://github.com/dis-way/gitops-manifests/commit/40c3350e79df66470d07cecbe3b2810530c095d3))

## [3.20.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.19.0...oci-traefik-v3.20.0) (2026-12-02)


### Features

* **traefik:** upgrade Traefik Helm chart to 42.4.3 ([#2551](https://github.com/dis-way/gitops-manifests/issues/2551)) ([a8d0750](https://github.com/dis-way/gitops-manifests/commit/a8d075080ae8ef164dabfd487488ff4cb073d643))

## [3.19.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.18.0...oci-traefik-v3.19.0) (2026-11-26)


### Features

* **traefik:** admit the legacy-platform ranges on the multitenancy shared Service ([#2466](https://github.com/dis-way/gitops-manifests/issues/2466)) ([e243f11](https://github.com/dis-way/gitops-manifests/commit/e243f11f7e07b4ec9373c4539dd02c07267526ec))


### Dependency Updates

* update helm release traefik to v41.7.1 ([#2002](https://github.com/dis-way/gitops-manifests/issues/2002)) ([05c8632](https://github.com/dis-way/gitops-manifests/commit/05c8632ff8dc2cb3860b41cc840d6eaf660c2633))

## [3.18.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.17.3...oci-traefik-v3.18.0) (2026-10-21)


### Features

* **traefik:** add the multitenancy-flux-webhook layer ([#2138](https://github.com/dis-way/gitops-manifests/issues/2138)) ([4f64722](https://github.com/dis-way/gitops-manifests/commit/4f64722373fea183463cb666857b6b2574762b18))

## [3.17.3](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.17.2...oci-traefik-v3.17.3) (2026-10-13)


### Bug Fixes

* **traefik:** remove extraObjects in platform-aks and eformidling-aks ([#2023](https://github.com/dis-way/gitops-manifests/issues/2023)) ([7bddb52](https://github.com/dis-way/gitops-manifests/commit/7bddb5237f6c6dc0b5de3c783526cc0886469548))

## [3.17.2](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.17.1...oci-traefik-v3.17.2) (2026-10-13)


### Bug Fixes

* **traefik:** remove extraObjects in apps and adminservices ([#2016](https://github.com/dis-way/gitops-manifests/issues/2016)) ([3fc3037](https://github.com/dis-way/gitops-manifests/commit/3fc3037af5b36f382a171694d2cf2b8563bca56c))

## [3.17.1](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.17.0...oci-traefik-v3.17.1) (2026-10-13)


### Bug Fixes

* **traefik:** set keep on post-deploy objects before removing extraObjects ([#2010](https://github.com/dis-way/gitops-manifests/issues/2010)) ([13ab67e](https://github.com/dis-way/gitops-manifests/commit/13ab67ea5d29745f7ec7ca6184b67b934eb6171f))

## [3.17.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.16.1...oci-traefik-v3.17.0) (2026-10-12)


### Features

* **traefik:** enable the Gateway API provider with http/https listeners in base ([#2006](https://github.com/dis-way/gitops-manifests/issues/2006)) ([a3d3375](https://github.com/dis-way/gitops-manifests/commit/a3d33754de8d06aa2e6c2ba67cae6094c6168bf6))

## [3.16.1](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.16.0...oci-traefik-v3.16.1) (2026-10-06)


### Dependency Updates

* update helm release traefik to v41.6.1 ([#1803](https://github.com/dis-way/gitops-manifests/issues/1803)) ([60b2e1a](https://github.com/dis-way/gitops-manifests/commit/60b2e1a5779f32896e59ff54b761738e894c27c6))

## [3.16.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.15.0...oci-traefik-v3.16.0) (2026-10-05)


### Features

* **traefik:** add private https-internal entrypoint for adminservices ([#1677](https://github.com/dis-way/gitops-manifests/issues/1677)) ([4259deb](https://github.com/dis-way/gitops-manifests/commit/4259debbe88fa077712e681cd8524615e0920853))

## [3.15.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.14.0...oci-traefik-v3.15.0) (2026-09-29)


### Features

* **traefik:** prepare for externalTrafficPolicy Local ([#1740](https://github.com/dis-way/gitops-manifests/issues/1740)) ([6cec6fa](https://github.com/dis-way/gitops-manifests/commit/6cec6fa61e16663781220a5fadd1d0fa66bdf7e2))

## [3.14.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.13.1...oci-traefik-v3.14.0) (2026-09-29)


### Features

* **traefik:** improve availability of the ingress pods ([#1720](https://github.com/dis-way/gitops-manifests/issues/1720)) ([46e1662](https://github.com/dis-way/gitops-manifests/commit/46e16628e63cef388677c05a1f0400a0a5d0e12f))

## [3.13.1](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.13.0...oci-traefik-v3.13.1) (2026-09-29)


### Dependency Updates

* update helm release traefik to v41.6.0 ([#1711](https://github.com/dis-way/gitops-manifests/issues/1711)) ([7b674e4](https://github.com/dis-way/gitops-manifests/commit/7b674e42a906be19eadcde82ed2642bed13dedd1))

## [3.13.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.12.0...oci-traefik-v3.13.0) (2026-09-28)


### Features

* **traefik:** enable Gateway API provider in the apps overlay ([#1692](https://github.com/dis-way/gitops-manifests/issues/1692)) ([9e666d1](https://github.com/dis-way/gitops-manifests/commit/9e666d16379c218a488105bb41ee0e60da10559d))

## [3.12.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.11.0...oci-traefik-v3.12.0) (2026-09-22)


### Features

* update load balancer source ranges and trusted IPs for DIS core and edge clusters ([#1656](https://github.com/dis-way/gitops-manifests/issues/1656)) ([4b4ee84](https://github.com/dis-way/gitops-manifests/commit/4b4ee84ded27c5cd4b4dbe3031a0cd2d448140ae))

## [3.11.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.10.1...oci-traefik-v3.11.0) (2026-09-10)


### Features

* **traefik:** update traefik chart to 41.5.0 ([#1488](https://github.com/dis-way/gitops-manifests/issues/1488)) ([1abe155](https://github.com/dis-way/gitops-manifests/commit/1abe1551e1723a8ce5e660466626048c21ccc265))

## [3.10.1](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.10.0...oci-traefik-v3.10.1) (2026-09-10)


### Bug Fixes

* **traefik:** remove completed ssl-cert type migration ([#1481](https://github.com/dis-way/gitops-manifests/issues/1481)) ([70192fa](https://github.com/dis-way/gitops-manifests/commit/70192fa685f3de96e1072e3c38cee90e94a82222))

## [3.10.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.9.0...oci-traefik-v3.10.0) (2026-06-26)


### Features

* **traefik:** Add migration job to convert legacy ssl-cert secret type ([#1235](https://github.com/dis-way/gitops-manifests/issues/1235)) ([63652ae](https://github.com/dis-way/gitops-manifests/commit/63652aebaa44e6d599b60b811f57ed66f543f144))

## [3.9.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.8.0...oci-traefik-v3.9.0) (2026-06-26)


### Features

* **traefik:** Add ExternalSecret for TLS cert/key from Azure Key Vault ([#1229](https://github.com/dis-way/gitops-manifests/issues/1229)) ([bde06a5](https://github.com/dis-way/gitops-manifests/commit/bde06a500bfac982b0881135774773825ebe5f3d))

## [3.8.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.7.0...oci-traefik-v3.8.0) (2026-05-12)


### Features

* **traefik:** automate Cloudflare IP range updates ([#1029](https://github.com/dis-way/gitops-manifests/issues/1029)) ([f2bfd07](https://github.com/dis-way/gitops-manifests/commit/f2bfd0783f7857db7516a6675614284227945fab))

## [3.7.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.6.0...oci-traefik-v3.7.0) (2026-05-12)


### Features

* move HSTS middleware and ingress routes to post-deploy ([#1018](https://github.com/dis-way/gitops-manifests/issues/1018)) ([edd21b1](https://github.com/dis-way/gitops-manifests/commit/edd21b13aaee8bbddbf88c30136e1711951793e7))

## [3.6.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.5.0...oci-traefik-v3.6.0) (2026-04-30)


### Features

* **traefik:** add helm.sh/resource-policy keep before extraObjects removal ([#1007](https://github.com/dis-way/gitops-manifests/issues/1007)) ([237d0a2](https://github.com/dis-way/gitops-manifests/commit/237d0a2f94af9b2cc4de4842e372e349aa0f5286))

## [3.5.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.4.0...oci-traefik-v3.5.0) (2026-04-30)


### Features

* **traefik:** remove extraObjects patches in favour of Flux-managed manifests ([#1002](https://github.com/dis-way/gitops-manifests/issues/1002)) ([7c3060b](https://github.com/dis-way/gitops-manifests/commit/7c3060bf79210e4200c8538fcc90df352846adea))

## [3.4.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.3.0...oci-traefik-v3.4.0) (2026-04-29)


### Features

* **traefik:** Add HSTS middleware and root ingress route ([#997](https://github.com/dis-way/gitops-manifests/issues/997)) ([e63f5ce](https://github.com/dis-way/gitops-manifests/commit/e63f5ced3545829a1697d8df14e1bbf2e917e02f))

## [3.3.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.2.2...oci-traefik-v3.3.0) (2026-04-23)


### Features

* Add eformidling-aks overlays for cert-manager and traefik ([#977](https://github.com/dis-way/gitops-manifests/issues/977)) ([636dccf](https://github.com/dis-way/gitops-manifests/commit/636dccf8912deeaec6d07a2264d340739a2169d0))

## [3.2.2](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.2.1...oci-traefik-v3.2.2) (2026-04-21)


### Dependency Updates

* update helm release traefik to v39.0.8 ([#943](https://github.com/dis-way/gitops-manifests/issues/943)) ([884f49e](https://github.com/dis-way/gitops-manifests/commit/884f49e0dd6b28e4604de5a085c8361f565b570b))

## [3.2.1](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.2.0...oci-traefik-v3.2.1) (2026-04-20)


### Dependency Updates

* update helm release traefik to v39.0.7 ([#844](https://github.com/dis-way/gitops-manifests/issues/844)) ([3f861a7](https://github.com/dis-way/gitops-manifests/commit/3f861a76471c31c2cf5849695dcc98fd6775d168))

## [3.2.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.1.0...oci-traefik-v3.2.0) (2026-03-26)


### Features

* Add AKS subnet CIDRs to Traefik trusted list ([#828](https://github.com/dis-way/gitops-manifests/issues/828)) ([3a0dd6c](https://github.com/dis-way/gitops-manifests/commit/3a0dd6cf44d44b69ef85edebd6709cb91ea1b2b5))

## [3.1.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.0.1...oci-traefik-v3.1.0) (2026-03-25)


### Features

* add platform-aks overlay ([#811](https://github.com/dis-way/gitops-manifests/issues/811)) ([26353dd](https://github.com/dis-way/gitops-manifests/commit/26353ddd8f6627d2c71fb010d42fda091f7ee73c))

## [3.1.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.0.1...oci-traefik-v3.1.0) (2026-03-25)


### Features

* add platform-aks overlay ([#811](https://github.com/dis-way/gitops-manifests/issues/811)) ([26353dd](https://github.com/dis-way/gitops-manifests/commit/26353ddd8f6627d2c71fb010d42fda091f7ee73c))

## [3.0.1](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v3.0.0...oci-traefik-v3.0.1) (2026-03-23)


### Dependency Updates

* update helm release traefik to v39.0.6 ([#789](https://github.com/dis-way/gitops-manifests/issues/789)) ([71a87b6](https://github.com/dis-way/gitops-manifests/commit/71a87b660b44818b9590bf4a756c8c180b9443b5))

## [3.0.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v2.4.0...oci-traefik-v3.0.0) (2026-03-20)


### ⚠ BREAKING CHANGES

* migrate from traefik crds chart and bump version ([#772](https://github.com/dis-way/gitops-manifests/issues/772))

### Features

* migrate from traefik crds chart and bump version ([#772](https://github.com/dis-way/gitops-manifests/issues/772)) ([2c64575](https://github.com/dis-way/gitops-manifests/commit/2c6457523044659607a9c4143129115d6bc068f6))

## [2.4.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v2.3.2...oci-traefik-v2.4.0) (2026-03-11)


### Features

* **headscale:** Expose DERP via LoadBalancer ([#696](https://github.com/dis-way/gitops-manifests/issues/696)) ([b3b9c6d](https://github.com/dis-way/gitops-manifests/commit/b3b9c6dec2d4606fae2b916575aa09b3d215ea84))

## [2.3.2](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v2.3.1...oci-traefik-v2.3.2) (2026-02-19)


### Features

* **traefik:** Add adminservices kustomization ([#497](https://github.com/dis-way/gitops-manifests/issues/497)) ([529664f](https://github.com/dis-way/gitops-manifests/commit/529664f6e8f0f2bfb1b854d57a4f164199ef7eee))

## [2.3.1](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v2.3.0...oci-traefik-v2.3.1) (2026-02-17)


### Bug Fixes

* add releaseName to multitenancy HelmReleases ([#446](https://github.com/dis-way/gitops-manifests/issues/446)) ([85a1182](https://github.com/dis-way/gitops-manifests/commit/85a1182e4c1cba6db327bbf4a9fe5d174f0a5b0c))

## [2.3.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v2.2.1...oci-traefik-v2.3.0) (2026-02-17)


### Features

* **traefik:** Include AKS pod CIDRs in policies ([#433](https://github.com/dis-way/gitops-manifests/issues/433)) ([36c86b2](https://github.com/dis-way/gitops-manifests/commit/36c86b2711173686e0ea97b5fdc2b32d90103bc7))

## [2.2.1](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v2.2.0...oci-traefik-v2.2.1) (2026-02-12)


### Bug Fixes

* **oci/traefik:** unquote DEFAULT_GATEWAY_HOSTNAME ([#364](https://github.com/dis-way/gitops-manifests/issues/364)) ([e947e7a](https://github.com/dis-way/gitops-manifests/commit/e947e7a5aebbd96cf57f027c558bdd4c2fa65d44))

## [2.2.0](https://github.com/dis-way/gitops-manifests/compare/oci-traefik-v2.1.0...oci-traefik-v2.2.0) (2026-02-06)


### Features

* add gateway and linkerd polices for multitenancy ([#292](https://github.com/dis-way/gitops-manifests/issues/292)) ([a519de8](https://github.com/dis-way/gitops-manifests/commit/a519de857a47755a051916504a80444824e699b9))
* traefik trusts all IP from the AKS Vnet. ([#301](https://github.com/dis-way/gitops-manifests/issues/301)) ([ca087d2](https://github.com/dis-way/gitops-manifests/commit/ca087d29307897b63e8aac03527d0851aa31173c))
* **traefik:** support for deployment to multitenancy clusters ([#290](https://github.com/dis-way/gitops-manifests/issues/290)) ([1ded16d](https://github.com/dis-way/gitops-manifests/commit/1ded16d2e0c76a7ddc696faba875b4b44abe9079))


### Bug Fixes

* path patch removes nulled sections ([#311](https://github.com/dis-way/gitops-manifests/issues/311)) ([008aecb](https://github.com/dis-way/gitops-manifests/commit/008aecb503d5b1a0ff3b9219abbe294a75e5c30b))
* **traefik:** reduce metrics push interval from 10s to 60s ([#312](https://github.com/dis-way/gitops-manifests/issues/312)) ([ea0d92f](https://github.com/dis-way/gitops-manifests/commit/ea0d92f37d6e897668d46dea26ab32fc4aad177d))

## [2.1.0](https://github.com/Altinn/altinn-platform/compare/flux-oci-traefik-v2.0.0...flux-oci-traefik-v2.1.0) (2026-01-15)


### Features

* enable otlp for traefik ([#2915](https://github.com/Altinn/altinn-platform/issues/2915)) ([449aced](https://github.com/Altinn/altinn-platform/commit/449aced1b381d08fd48b23d499aa85385a74be9d))

## [2.0.0](https://github.com/Altinn/altinn-platform/compare/flux-oci-traefik-v1.5.0...flux-oci-traefik-v2.0.0) (2026-01-09)


### Dependency Updates

* update helm release traefik to v38 ([#2865](https://github.com/Altinn/altinn-platform/issues/2865)) ([d579e5c](https://github.com/Altinn/altinn-platform/commit/d579e5c5dcd185d77ac40c46c849874ee580008a))
