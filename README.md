# discord-pfp-banner-sync

Découpe un GIF en **photo de profil** et **bannière** Discord qui se raccordent parfaitement, avec compression automatique qui remplit la limite de 10 Mo sans perdre de frames.

Tout tourne dans le navigateur : aucun upload, aucun serveur.

## Utilisation

1. Ouvre `index.html` dans ton navigateur (ou la version GitHub Pages si elle est activée).
2. Dépose ton GIF (PNG, JPG et WebP marchent aussi).
3. Cadre le sur l'aperçu du profil : glisser pour déplacer, molette ou curseur pour zoomer.
4. Clique sur **Générer les GIF** puis télécharge `banniere.gif` et `pdp.gif`.
5. Sur Discord, mets les deux fichiers et **valide le recadrage sans le toucher** : ils sont déjà au bon ratio.

## Ce que ça fait

**Raccord pixel près**
La géométrie du popout de profil est mesurée sur le client Discord actuel : carte 300 px, bannière 105 px, PDP 80 px avec anneau de 6 px, coin intérieur de la PDP à (14, 59). Tout est réglable si Discord change sa mise en page.

**Ratio Discord**
La bannière sort en 17:6 (680×240 minimum), le ratio exact du cadre de recadrage de Discord. La PDP sort carrée.

**Zéro perte de FPS**
Toutes les frames sont gardées avec leurs délais d'origine, à l'identique.

**Compression qui remplit 10 Mo**
- Une palette de 256 couleurs par frame, calculée sur les pixels qui bougent
- Pixels inchangés encodés en transparent
- Choix du pixel le plus fidèle entre l'ancien et le nouveau (pas de points parasites)
- Recherche par dichotomie de la plus grande résolution qui tient dans le poids cible, puis affinage de la fidélité des couleurs
- Option pour compléter jusqu'à 10 000 000 octets pile (bloc de commentaire GIF invisible)

**Aperçu final**
Les deux fichiers compressés sont affichés sur une maquette du profil, comme Discord les affichera.

## Limites

- Discord charge la PDP et la bannière séparément : chacune démarre sa boucle quand elle a fini de charger. Les fichiers ont exactement les mêmes frames et la même durée, mais un léger décalage au démarrage est possible. Un GIF sans coupes de plan le rend invisible.
- Au delà de la résolution réelle de la source, la qualité n'augmente plus : les octets en plus ne font qu'agrandir les pixels.

## Dépendances

Chargées depuis jsDelivr :
- [gifuct-js](https://github.com/matt-way/gifuct-js) pour décoder le GIF
- [gifenc](https://github.com/mattdesl/gifenc) pour encoder les sorties
