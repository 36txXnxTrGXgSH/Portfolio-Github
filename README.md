# Portfolio Github

Page qui regroupe mes projets publics GitHub, classés par catégorie (Android, Windows, Navigateur, Autre), avec une description, une image, les compteurs stars / watching et un lien de téléchargement.

👉 **https://36txxnxtrgxgsh.github.io/Portfolio-Github/**

## Mise à jour de la liste

La page lit `projects.json`, généré par [`scripts/build_projects.py`](scripts/build_projects.py). Les visiteurs n'interrogent donc jamais l'API GitHub.

La GitHub Action [`Liste des projets`](.github/workflows/projects.yml) régénère ce fichier :
- chaque jour, vers 4 h UTC ;
- à chaque modification de ce dépôt ;
- à la demande : onglet **Actions** → **Liste des projets** → **Run workflow**, ou `gh workflow run projects.yml -R 36txXnxTrGXgSH/Portfolio-Github`.

## Règles

- **Catégories** : selon les topics du dépôt (`android`, `windows`, `browser-extension`…), plus chaque plateforme pour laquelle un fichier est téléchargeable. Un projet multiplateforme (ex. 36Note) apparaît dans chacune de ses catégories.
- **Fichiers à télécharger** : un installable par plateforme (`.exe`/`.msi` pour Windows, `.apk` pour Android, `.crx`/`.xpi` pour le navigateur), pris dans la release publiée la plus récente qui en contient un. Chaque plateforme peut donc avoir sa propre série de releases (ex. 36Note : `v1.26` pour Android, `windows-v0.1.1` pour Windows). L'installateur passe avant le portable. Sans release : le code source en `.zip`.
- **Image** : `preview.png` à la racine du dépôt, sinon `docs/images/01-accueil.png`, sinon l'aperçu GitHub.

## Licence

**Tous droits réservés** : voir [LICENSE](LICENSE). Modifier, redistribuer ou réutiliser cette page ou son
code demande l'accord écrit de l'auteur. Chaque projet présenté garde sa propre licence.
