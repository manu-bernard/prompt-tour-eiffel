# Prompt — Tour Eiffel en Three.js

Un prompt de benchmark pour comparer la qualité de génération de code entre différents modèles / IA.

L'idée : donner **exactement le même brief** à plusieurs modèles, puis comparer les rendus 3D côte à côte. Le prompt est volontairement détaillé (fidélité de la silhouette, ambiance, contraintes techniques) pour départager les modèles sur autre chose que « qui devine le mieux ce que je veux ».

## Le prompt

Copie-colle tel quel dans l'IA de ton choix.

````markdown
Crée une scène 3D interactive de la Tour Eiffel avec Three.js, dans un SEUL fichier HTML autonome.

## Contraintes techniques
- Un seul fichier `index.html` autonome (HTML + CSS + JS inline). Aucune dépendance locale.
- Three.js chargé via CDN avec un `<script type="importmap">` pointant sur `https://unpkg.com/three@0.160.0/build/three.module.js` et les addons (`https://unpkg.com/three@0.160.0/examples/jsm/`).
- Utilise `OrbitControls` pour que l'utilisateur puisse tourner / zoomer / se déplacer autour de la tour.
- La scène doit tourner directement en ouvrant le fichier dans un navigateur (double-clic), sans build ni serveur. Attention au piège classique : les modules ES via `file://` fonctionnent avec un importmap + unpkg, teste ce raisonnement.
- Responsive : la scène occupe tout le viewport, resize géré.

## Ce qu'on attend de la Tour Eiffel (sois fidèle à la vraie silhouette)
- La forme caractéristique : 4 piliers courbés vers l'intérieur (courbe exponentielle), qui se rejoignent, avec les 3 étages/plateformes classiques et le sommet effilé avec l'antenne.
- Un minimum de structure en treillis (lattice) plutôt qu'une simple pyramide pleine — c'est ce qui fait le charme de la tour. Trouve un bon compromis entre fidélité et performance.
- Les 4 grandes arches de la base entre les piliers.
- Proportions crédibles (la tour est élancée, ~324 m, base ~125 m).

## Ambiance / rendu (soigne le rendu, c'est un test de qualité)
- Éclairage travaillé (lumière directionnelle type soleil + ambiance + éventuellement ciel), ombres si le budget perf le permet.
- Un sol / une esplanade, un ciel ou un fond dégradé agréable.
- Matériau métallique crédible pour la tour (le fameux "brun Tour Eiffel").
- Bonus appréciés si le temps le permet : léger éclairage nocturne / scintillement, petit HUD avec le nom, animation douce (rotation lente optionnelle togglable), antialiasing.
- Une légende discrète en overlay HTML avec les contrôles (clic-glisser pour tourner, molette pour zoomer).

## Objectif
C'est un benchmark de qualité de génération. Vise le meilleur rendu possible, du code propre et lisible. Prends des initiatives esthétiques. Ne me pose pas de questions, produis le fichier complet et fonctionnel.
````

## Comment tester

1. Colle le prompt dans le modèle à évaluer.
2. Récupère le `index.html` produit et ouvre-le dans un navigateur (double-clic suffit).
3. Compare les rendus entre modèles : fidélité de la silhouette, densité du treillis, qualité de l'éclairage, fluidité.

## Licence

Domaine public / CC0 — fais-en ce que tu veux.
