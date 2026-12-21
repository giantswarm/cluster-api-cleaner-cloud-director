# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Read the `nextPage` link relation case-insensitively. Since `github.com/peterhellberg/link` v1.3.0 lowercases it, the DNAT cleaner read only the first page of rules.
- Update `k8s.io/client-go` to v0.37.4 and `golang.org/x/net` to v0.64.0 to fix CVE-2026-124275 and the `x/net` findings of nancy.
- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

### Added

- Add integration tests.

### Changed

- Remove superfluous build steps from the Dockerfile.
- Add a Dockerfile for local development and testing.
- Fixed Renovate syntax.
- chore(deps): update golang docker tag to v1.26.5
- Bump Kubernetes libraries to v0.36.2, controller-runtime to v0.24.1 and cluster-api to v1.13.4 (Go 1.26). Pins CAPVCD to a patched giantswarm fork so its archived webhook/api code compiles against the new controller-runtime and cluster-api API layout.
- Run integration tests in CI.
- Update architect to v10.12.2 (giantswarm/cluster-api-cleaner-cloud-director#196)
- Update architect to v10.18.0 (giantswarm/cluster-api-cleaner-cloud-director#222)

### Removed

- Removed `PodSecurityPolicy`.
- Removed `global.podSecurityStandards.enforced` helm value.

### Fixed

- fix(deps): update module github.com/go-logr/logr to v1.4.3
- fix(deps): update module github.com/vmware/cluster-api-provider-cloud-director to v1.3.2
- fix(deps): update module github.com/vmware/go-vcloud-director/v2 to v2.26.2
- fix(deps): update module github.com/go-logr/logr to v1.4.4
- fix(deps): update module go.uber.org/zap to v1.28.0

## [0.5.4] - 2026-04-23

### Changed

- Bump `kube-rbac-proxy` sidecar from `v0.5.0` to `v0.19.1` to fix CVE-2023-44487 (HTTP/2 Rapid Reset).

## [0.5.3] - 2026-02-17

### Chanaged

- Calculate image tag from appVersion field.
- Switch labels to opencontainers format.

## [0.5.2] - 2026-01-30

### Changed
- Build with up-to-date pipelines.
- Migrate to App Build Suite (ABS).

## [0.5.1] - 2025-05-13

### Changed

- Updated dependency `github.com/vmware/cloud-provider-for-cloud-director` to `1.6.0`

## [0.5.0] - 2024-07-25

### Changed

- Update renovate to json5 config.
- Upgrade `k8s.io/api`, `k8s.io/client-go` and `k8s.io/apimachinery` from `0.24.1` to `0.29.3`
- Upgrade `sigs.k8s.io/cluster-api` from `1.1.4` to `1.6.5`
- Upgrade `sigs.k8s.io/cluster-api-provider-cloud-director` from `0.0.0-20221214193317-51dffb617a19` to `1.3.0`
- Upgrade `sigs.k8s.io/controller-runtime` from `0.12.1` to `0.17.3`

## [0.4.2] - 2024-03-12

### Changed

- Remove finalizers if Status.InfraId is empty.

## [0.4.1] - 2024-03-08

### Changed

- Ignore CVE-2024-24786 until 2024-07-01 (low risk CVE).

## [0.4.0] - 2024-03-08

### Added

- PSS compliancy

### Changed

- Configure `gsoci.azurecr.io` as the default container image registry.

## [0.3.1] - 2023-08-24

### Changed

- Extend ignore for CVE-2020-8561.
- Ignore CVE-2023-3978 & CVE-2023-32731.

## [0.3.0] - 2023-05-02

### Added

- Add cleaner for Application Port Profiles.
- Add `compatibleProviders` to `Chart.yaml`.
- Add use of runtime/default seccomp profile.
- Add cleaner for NamedDisks(Volumes).

## [0.2.0] - 2022-11-24

### Added

- Add cleaner for Load Balancer Pools.
- Add cleaner for DNAT rules.

## [0.1.0] - 2022-11-21


[Unreleased]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.5.4...HEAD
[0.5.4]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.4.2...v0.5.0
[0.4.2]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/cluster-api-cleaner-cloud-director/releases/tag/v0.1.0
