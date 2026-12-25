<div align="center">
  <picture><source media="(max-width: 600px)" srcset="assets/readme/banner-mobile.svg"><img src="assets/readme/banner.svg" alt="PDP et bannière raccord: Un GIF découpé en photo de profil et bannière Discord" width="100%"></picture>
</div>

<br>

<p align="center">
  <picture><img src="assets/readme/step-1.svg" alt="1. Dépose ton GIF, Rien n’est envoyé" width="260"></picture>
  <picture><img src="assets/readme/step-2.svg" alt="2. Cadre le, Souris ou clavier" width="260"></picture>
  <picture><img src="assets/readme/step-3.svg" alt="3. Télécharge les deux, Puis ajoute les sur Discord" width="260"></picture>
</p>

<p align="center">
  <picture><img src="assets/readme/preview.svg" alt="Aperçu animé: PDP et bannière raccord" width="440"></picture>
</p>

## Utilisation

1. Télécharge le dépôt et ouvre [`index.html`](index.html) dans ton navigateur.
2. Dépose ton GIF, puis cadre le sur l’aperçu du profil : glisse pour déplacer, molette pour zoomer.
3. Clique sur **Générer les GIF** et télécharge `banniere.gif` et `pdp.gif`.
4. Sur Discord, ajoute les deux fichiers et **valide le recadrage sans y toucher** : ils sont déjà au bon format.

## Ce que tu obtiens

- **Un raccord au pixel près**, calé sur les mesures du profil Discord.
- **Toutes les images gardées**, avec leurs délais d’origine.
- **La meilleure qualité sous 10 Mo** : l’outil cherche tout seul la plus grande taille possible.
- **Un aperçu final** sur une maquette du profil, avec les vrais fichiers.

## Bon à savoir

- Tout se passe dans ton navigateur. Internet sert seulement à charger la police et les deux bibliothèques GIF.
- PNG, JPG et WebP marchent aussi, mais en image fixe.
- Au clavier : flèches pour déplacer, `+` et `-` pour zoomer.
- Discord charge les deux fichiers séparément : un léger décalage au démarrage est possible.

## Plus de détails

<details>
<summary><b>Raccord et compression</b></summary>
<br>

**Raccord pixel près**
La géométrie du popout de profil est mesurée sur le client Discord actuel : carte 300 px, bannière 105 px, PDP 80 px avec anneau de 6 px, coin intérieur de la PDP à (14, 59). Tout est réglable si Discord change sa mise en page.

**Ratio Discord**
La bannière sort en 17:6 exact, le ratio du cadre de recadrage de Discord, en 680×240 ou plus. Elle ne passe sous cette taille que si le GIF ne tient pas autrement dans le poids cible, et l'outil le signale. La PDP sort carrée.

**Zéro perte de FPS**
Toutes les frames sont gardées avec leurs délais d'origine. Seule exception : un délai absent ou à 0 est écrit à 100 ms, la durée que les navigateurs affichent déjà dans ce cas.

**Compression qui remplit 10 Mo**
- Une palette de 256 couleurs par frame, calculée sur les pixels qui bougent
- Pixels inchangés encodés en transparent
- Choix du pixel le plus fidèle entre l'ancien et le nouveau (pas de points parasites)
- Recherche par dichotomie de la plus grande résolution qui tient dans le poids cible, puis affinage de la fidélité des couleurs
- Option pour compléter jusqu'à 10 000 000 octets pile (bloc de commentaire GIF invisible)

**Aperçu final**
Les deux fichiers compressés sont affichés sur une maquette du profil, comme Discord les affichera.

</details>

<details>
<summary><b>Limites</b></summary>
<br>

- Les frames sont gardées décodées en mémoire. Au delà de 150 millions de pixels au total (par exemple 1080p sur plus de 72 frames), l'outil travaille sur une version réduite et l'indique.
- Si même la plus petite taille dépasse le poids cible, le fichier est proposé avec un avertissement : raccourcis la boucle.
- Discord charge la PDP et la bannière séparément : chacune démarre sa boucle quand elle a fini de charger. Les fichiers ont exactement les mêmes frames et la même durée, mais un léger décalage au démarrage est possible. Un GIF sans coupes de plan le rend invisible.
- Au delà de la résolution réelle de la source, la qualité n'augmente plus : les octets en plus ne font qu'agrandir les pixels.

</details>

<details>
<summary><b>Dépendances</b></summary>
<br>

Chargées depuis jsDelivr :
- [gifuct-js](https://github.com/matt-way/gifuct-js) pour décoder le GIF
- [gifenc](https://github.com/mattdesl/gifenc) pour encoder les sorties

</details>

---

<div align="center">
  <sub>Un bug ou une idée ? <a href="https://github.com/ezbg/discord-pfp-banner-sync/issues">Ouvre une issue</a>.</sub>
</div>
