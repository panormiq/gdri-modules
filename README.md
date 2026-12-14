# Modules GDRI

Source des modules métier, extraite de [panormiq/gdri](https://github.com/panormiq/gdri).

| Branche | Site |
|---|---|
| `develop` | Test (`gdri-dev`, test.gdri.fr) |
| `master` | Production (`gdri`) |

Chaque site clone ce dépôt dans son dossier `modules/`. La mise à jour est faite par `demarrage/Sync-Modules.ps1` du CMS, après le pull du cœur.

Les pages PHP des modules restent dans le dépôt CMS (`frontend/pages/modules/`).

Un chantier part de `develop` et y revient par merge. `master` reçoit ce merge quand les modules concernés sont prêts pour la production.
