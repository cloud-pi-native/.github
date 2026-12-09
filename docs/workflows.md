# Patterns de workflows réutilisables — cloud-pi-native

## CI / Tests
- **console** : `workflow-continuous-integration.yml` + jobs modulaires (build, lint, npm, tests-unit, playwright, scan)
- **socle** : `ci.yml`, `lint.yml`
- **helm-charts** : `ci.yaml`
- **documentation** : `test.yml`

## Release
- **console** : `workflow-handle-releases.yml`, `workflow-handle-hotfix.yml`, `job-release-please*.yml` + 5 configs
- **socle** : `release.yml`
- **helm-charts** : `release.yaml`
- **console-plugin-*** : `release.yml`

## CD / Déploiement
- **socle** : `cd.yml`, `cache.yml`
- **git-sync** : `docker-publish.yml`
- **console** : `workflow-post-merge.yml`, `workflow-handle-main.yml`

## Maintenance
- **console** : `workflow-clean-cache.yml`, `workflow-merge-queue.yml`, `workflow-create-preview-comment.yml`
- **documentation** : `mirror.yml`
- **helm-charts** : `update-chart.yaml`
- **pod-explorer** : `sync.yaml`
