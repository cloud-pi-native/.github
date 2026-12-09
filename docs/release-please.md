# Configs release-please — pattern par repo

Les configs release-please ne sont PAS héritées du dépôt `.github` de l'organisation. Elles doivent être copiées dans le `.github/` de chaque repo concerné.

## Fichiers source (depuis console)

| Fichier | Usage |
|---|---|
| `release-please-config.json` | Release standard (always-bump-minor) |
| `release-please-manifest.json` | Version courante |
| `hotfix-release-please-config.json` | Hotfix (always-bump-patch) |
| `prerelease-please-config.json` | RC (prerelease-type: rc) |
| `prerelease-please-manifest.json` | Version RC |

## Adoption dans un repo

1. Copier les fichiers depuis `cloud-pi-native/console/.github/`
2. Adapter la version initiale dans le manifest
3. Créer le workflow `job-release-please.yml` (voir console)

## Repos concernés

console (référence), console-plugin-gravitee, console-plugin-kibana, pod-explorer
