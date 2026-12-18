# Nautobot Helm Chart Version 3.x

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 3.2.1 - 2026-12-18

### Added

* [#788](https://github.com/nautobot/helm-charts/pull/788) Added pdb.unhealthyPodEvictionPolicy for the Nautobot and Celery PodDisruptionBudgets, so a pod that is not ready can be evicted even when the budget is used up.

### Changed

* [#790](https://github.com/nautobot/helm-charts/pull/790) Updated Nginx image to the new official dockerhub repository.

## 3.2.1 - 2026-12-11

### Added

* [#783](https://github.com/nautobot/helm-charts/pull/783) Added nautobot.uwsgi.httpTimeout to set uWSGI's http-timeout option. A router timeout shorter than harakiri returns HTTP 502 for slow requests.

### Changed

* [#781](https://github.com/nautobot/helm-charts/pull/781) Updated Redis subchart from 18.19.4 to 28.3.16.
* [#781](https://github.com/nautobot/helm-charts/pull/781) Updated PostgreSQL subchart from 12.12.10 to 18.12.27.
* [#779](github.com/nautobot/helm-charts/pull/779) Changed remote JSON schemas in values.schema.json to inline, so Helm no longer downloads them from GitHub during validation.

## 3.2.0 - 2026-10-15

### Added

* [#761](https://github.com/nautobot/helm-charts/pull/761) Added `nautobot.uwsgi.maxFd` to limit uWSGI file descriptors, preventing multi-GB startup allocations.
* [#768](https://github.com/nautobot/helm-charts/pull/768) Added support for end-to-end TLS with the Gateway API.

### Changed

* [#768](https://github.com/nautobot/helm-charts/pull/768) Moved `route.gateway.*` to `gateway.*` and moved the `tls` key under `route.tls`.
* [#756](https://github.com/nautobot/helm-charts/pull/756) Updated nginx-prometheus-exporter image from 1.5.1 to 1.5.3.

## 3.1.2 - 2026-05-29

### Added

* [#748](https://github.com/nautobot/helm-charts/pull/748) Added startup probes for Celery workers.
* [#733](https://github.com/nautobot/helm-charts/pull/733) Added option to override settings for kubernetes jobs.

### Fixed

* [#745](https://github.com/nautobot/helm-charts/pull/745) Fixed statement evaluating always true for startup probes in Nautobot deployment.
* [#742](https://github.com/nautobot/helm-charts/pull/742) Fixed missing namespace for Horizontal Pod Autoscaling resource.
* [#747](https://github.com/nautobot/helm-charts/pull/747) Fixed uwsgi-exporter sidecar using 127.0.0.1 instead of localhost to avoid IPv6 resolution failures.

## 3.1.1 - 2026-04-03

### Added

* [#735](https://github.com/nautobot/helm-charts/pull/735) Added the kubernetes job manifest to the celery beat pod.
* [#733](https://github.com/nautobot/helm-charts/pull/733) Added option to override settings for kubernetes jobs.

### Fixed

* [#732](https://github.com/nautobot/helm-charts/pull/732) Fixed allowing configuration of scrape protocols for Service Monitor.
* [#726](https://github.com/nautobot/helm-charts/pull/726) Fixed removing pdb config for the Celery Beat if enabled for workers.

## 3.1.0 - 2026-03-20

### Added

* [#707](https://github.com/nautobot/helm-charts/pull/707) Added support for mounting k8s manifests for Nautobot Jobs.
* [#708](https://github.com/nautobot/helm-charts/pull/708) Added beta support for Kubernetes Gateway API.

## 3.0.4 - 2026-03-06

### Added

* [#702](https://github.com/nautobot/helm-charts/pull/702) Added RBAC roles for k8s jobs.

### Changed

* [#710](https://github.com/nautobot/helm-charts/pull/710) Removed validation for DB password.

## 3.0.3 - 2026-01-27

### Fixed

* [#692](https://github.com/nautobot/helm-charts/pull/692) Fix spacing for the uwsgi.ini template when uwsgi_exporter is enabled.

## 3.0.2 - 2026-01-23

### Added

* [#682](https://github.com/nautobot/helm-charts/pull/682) Add support for existing TLS certificates.

### Changed

* [#675](https://github.com/nautobot/helm-charts/pull/675) Update documentation for Openshift deployments.

### Fixed

* [#684](https://github.com/nautobot/helm-charts/pull/684) Fix issues with `lookup` function.

## 3.0.1 - 2025-12-17

### Added

* [#676](https://github.com/nautobot/helm-charts/pull/676) Add custom Nginx configuration file and certificates path.

## 3.0.0 - 2025-12-12

* The `postgresql` and `redis` subcharts are no longer deployed by default. They must be explicitly enabled if used.
* The `rabbitmq` subchart was removed.
* The `mariadb` subchart was removed.
* The `postgresqlha` subchart was removed.
* The username field is now required in the existing secret if `nautobot.db.existingSecret` is used.
* The default image was changed to 3.x.
* Changed the default Docker registry.
* The Nautobot Celery readiness and liveness probes were changed to use files instead of celery pings.
* Changed Nautobot Celery defaults.
* Ability to point to an existing `ConfigMap` for Nautobot config.
