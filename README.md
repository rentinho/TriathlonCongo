# Triathlon Congo

Jeu de course 3D en WebGL (Three.js r128) : nage, moto et course à pied à travers la RDC.
Quentin Remacle doit sauver Quentiana. Personnages et obstacles en GLB réalistes, boutique avec essayage 3D, histoire en scènes 3D.

## Lancer le jeu
- En local : ouvre `index.html` dans Chrome ou Safari (internet requis pour charger Three.js).
- En ligne : active GitHub Pages (Settings > Pages > Deploy from a branch > `main` / root).

## Contenu
- `index.html` : tout le jeu (code, interface, portraits).
- `data/models.js` : les 5 personnages et le pack d'obstacles GLB, en base64 (textures JPEG 2048x2048).

## Qualité graphique
Bouton « Qualité » dans le menu : Normale, Haute, Ultra (résolution, ombres, densité d'herbe). La résolution s'adapte automatiquement si l'appareil ralentit.

## Dépendance
- [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) chargé depuis cdnjs.
