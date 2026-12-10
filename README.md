# Fadil Site

Version compilée d’un site personnel, à servir avec un serveur statique. Cette branche contient les fichiers générés par Create React App, pas le projet React source.

## Voir le site en local

Depuis la racine du dépôt, lancez `python -m http.server 8000` puis ouvrez `http://localhost:8000/`. Servez la racine du dépôt : les liens du bundle utilisent des chemins absolus comme `/static/`.

`index.html` est le point d’entrée, `static/` contient les fichiers JavaScript et CSS compilés et `manifest.json` décrit les icônes et les captures. Les aperçus [ordinateur](desktop-screenshot1.png) et [mobile](mobile-screenshot2.png) sont inclus.

Pour modifier le site, utilisez le projet React source et générez un nouveau build au lieu de modifier les fichiers minifiés directement.
