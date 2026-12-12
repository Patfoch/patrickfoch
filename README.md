# Patrick Foch

Portfolio de Patrick Foch : films, documentaires, galeries et projets visuels. Le site utilise HTML, CSS et JavaScript natifs. Les contenus sont chargés depuis `site/data/site.json`.

## Développement local

Depuis la racine du projet, lancez `python3 -m http.server 8000 --directory site`, puis ouvrez `http://localhost:8000`. Un serveur HTTP est nécessaire pour le chargement du JSON.

## Publication et contenu

Netlify publie `site/` directement, sans commande de compilation. La page `/admin.html` permet de prévisualiser les modifications dans le navigateur et d’exporter un JSON. Pour publier les modifications, remplacez `site/data/site.json` par le fichier exporté. Les modifications effectuées dans le navigateur ne sont pas enregistrées sur Netlify.

Le contenu initial a été importé depuis la branche `main` de `Patfoch/patrickfoch-site`, au commit `305e6299fb4beacdc7743584d7ba3ccdc1e6b6cf`. Cet import ne synchronise pas automatiquement les futures modifications du dépôt GitHub.
