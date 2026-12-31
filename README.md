# CAPTAIN-Builder

Éditeur en ligne de CAPTAIN, la mascotte de [Captain Soluce](https://www.captainsoluce.fr) : dessinez-la pixel par pixel, partez d'un des modèles proposés, puis téléchargez votre création en SVG.

- Sur le site : https://www.captainsoluce.fr/captain-builder

## Fichiers

- `index.html` : l'outil complet (style, structure et script), sans dépendance extérieure.
- `integration-odoo.html` : le code à coller dans un bloc « Embed Code » d'Odoo pour afficher l'outil.

## Mise à jour

À chaque chargement, la page du site lit `index.html` sur la branche `main` et l'affiche dans un cadre isolé. Une modification de ce fichier apparaît donc sur le site sans toucher à Odoo, après quelques minutes de cache.

Les modèles sont dans la constante `PRESETS` : `n` nom, `k` catégorie (`e` émotion, `s` situation, `c` compétence), `b` arrière-plan, `f` contour, `v` visage, `dx` et `dy` décalage du visage.

## Données

L'outil n'envoie rien. Le code est chargé depuis GitHub, qui reçoit donc l'adresse IP des visiteurs. Sur le site, le dessin en cours n'est pas conservé après un rechargement : il faut télécharger le SVG.

## Droits

Auteur : Vincent Pleux. © 2026 Vincent Pleux et CAPTAIN SOLUCE. Code sous licence [PolyForm Noncommercial 1.0.0](LICENSE) : vous pouvez l'utiliser, le modifier et le partager à des fins non commerciales, en conservant la mention « Required Notice » du fichier `LICENSE`. L'usage commercial demande un accord : voir [USAGE-COMMERCIAL.md](USAGE-COMMERCIAL.md).

Le logo et la mascotte, y compris leurs tracés présents dans le code, ne sont pas couverts par cette licence : tous droits réservés. Logo d'origine : Jean-Christophe Quensière, alias BOB.
