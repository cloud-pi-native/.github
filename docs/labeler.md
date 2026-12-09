# Config labeler — pattern par repo

La config labeler n'est PAS héritée du dépôt `.github` de l'organisation. Elle doit être copiée dans le `.github/labeler/` de chaque repo.

## Fichier source (depuis console)

```yaml
# .github/labeler/build.yml
built:
  - changed-files:
      - any-glob-to-any-file: "**"
```

## Adoption dans un repo

1. Créer `.github/labeler/build.yml` avec le contenu ci-dessus
2. Ajouter le workflow `job-label.yml` (voir `console/.github/workflows/job-label.yml`)
3. Créer le label `built` dans le repo si inexistant

Source : `cloud-pi-native/console/.github/labeler/build.yml`
