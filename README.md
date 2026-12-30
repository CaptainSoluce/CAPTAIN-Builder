# CAPTAIN-Builder

Éditeur en ligne de CAPTAIN, la mascotte de [Captain Soluce](https://www.captainsoluce.fr) : dessinez-la pixel par pixel, partez d'un des modèles proposés, puis téléchargez votre création en SVG.

- Sur le site : https://www.captainsoluce.fr/captain-builder
- Version seule : https://captainsoluce.github.io/CAPTAIN-Builder/

## Fichiers

- `index.html` : l'outil complet (style, structure et script), sans dépendance extérieure.
- `integration-odoo.html` : le code à coller dans un bloc « Embed Code » d'Odoo pour afficher l'outil.

## Mise à jour

GitHub Pages publie la branche `main`. Toute modification de `index.html` sur cette branche apparaît sur le site en quelques minutes, sans toucher à Odoo.

Les modèles sont dans la constante `PRESETS` : `n` nom, `k` catégorie (`e` émotion, `s` situation, `c` compétence), `b` arrière-plan, `f` contour, `v` visage, `dx` et `dy` décalage du visage.

## Données

Le dessin en cours est gardé dans le navigateur du visiteur. L'outil n'envoie rien. Comme pour tout site hébergé sur GitHub Pages, GitHub reçoit l'adresse IP des visiteurs.

## Crédits

Logo d'origine : Jean-Christophe Quensière, alias BOB. Aucune licence de réutilisation n'est accordée à ce jour sur le code, le logo et la mascotte.
