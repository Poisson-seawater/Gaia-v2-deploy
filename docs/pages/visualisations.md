# Visualisations

Le site propose plusieurs lectures complémentaires d'une même donnée d'empreinte. Toutes partagent
les mêmes filtres (empreinte, catégorie, année) et la même résolution de seuils, et toutes sont
**implémentées** dans le code.

## Modes disponibles

L'explorateur ne bascule plus entre des modes : le **nombre d'empreintes choisies** décide du
graphe (`getDimension`, `src/utils/explorerFootprints.ts`). Trois sélecteurs « Empreinte 1 / 2 / 3 » :
le 1 fixe l'empreinte active (jamais vide), le 2 ajoute les isocourbes, le 3 passe en 3D.

| Empreintes choisies | Graphe | Composant |
|---|---|---|
| 1 | **1D — Benchmark** | `Benchmark1DChart.tsx` |
| 2 | **2D — Carte d'isocourbes** | `Footprint2DChart.tsx` |
| 3 | **3D** | `ThreeDChart.tsx` |

Au-dessus du graphe, une **petite carte** (`MapChart.tsx`, D3-Geo) montre le niveau affiché et le
territoire sélectionné. Elle ne pilote rien : la sélection (clic) et la descente d'un niveau
(double-clic) se font dans le graphe ; le bouton « Retour » remonte d'un niveau.

## Filtres communs

- **Empreintes** : Gaïa, Énergie, Carbone (une empreinte ne peut occuper qu'un sélecteur).
- **Catégorie** : Logement, Mobilité, Alimentation, Achats.
- **Année de référence** : 1993, 2023, 2050 en base, plus toute année entre 1900 et 2100 publiée par
  un [import CSV représentant](#/contribution). La liste se met à jour dès qu'une publication
  introduit une nouvelle année.
- **Année trajectoire passée ou future** : seconde année tracée en flèche depuis l'année de
  référence, ou « Aucune ».

La seule combinaison structurellement bloquée est **carbone × mobilité** (cf.
[KGI & Indicateurs](#/kgi-et-indicateurs)) : elle s'applique à chaque empreinte choisie, et un
message remplace le graphe.

## 1D — Benchmark

**Lecture** : le territoire étudié à gauche, puis un bloc par sous-territoire, de **largeur
proportionnelle à sa population** (2050 aux niveaux monde et Europe). Une colonne ne descend jamais sous
1/5 de la plus large de son groupe (règle 1:5 du découpage) : sous l'Europe, les petits territoires
(Corse, Malte, petits cantons, départements, communes) sont donc élargis. L'axe vertical est en **multiples du vital du territoire étudié** (1 = vital, valeur réelle
rappelée dans le titre de l'axe ; en Gaïa, logement et mobilité affichent le vital physique, ex.
« 1 = 15 m²/p ») ; c'est une flèche de la couleur de l'empreinte, placée entre le territoire
étudié et ses sous-territoires. Les chiffres au-dessus des points sont dans cette unité ; la valeur réelle
du territoire sélectionné est dans le bloc « Comprendre ». La valeur d'empreinte est positionnée par rapport
au seuil vital et à la limite (traits).
Chaque sous-territoire porte en haut un rond numéroté de la couleur qu'il a sur la carte, et en bas
son nom en texte simple (cliquable). La trajectoire relie l'année de référence à l'année trajectoire.

## 2D — Carte d'isocourbes

Deux empreintes donnent une **carte d'isocourbes**, pas un nuage de points. La **paire** décide des
axes, jamais l'ordre des sélecteurs : l'empreinte la plus en amont (Gaïa → Énergie → Carbone) va en
ordonnée. **Les trois paires sont construites** :

| Paire | Ordonnée `Y` | Abscisse `X` (intensité) | Isocourbes `A` |
|---|---|---|---|
| Gaïa + Énergie | Gaïa / personne | énergie par unité Gaïa | énergie / personne |
| Énergie + Carbone | énergie / personne | facteur d'émission (CO₂ / énergie) | CO₂ / personne |
| Gaïa + Carbone | Gaïa / personne | intensité carbone (CO₂ / Gaïa) | CO₂ / personne |

- Toutes les valeurs sont divisées par leur propre seuil vital : **vital = 1** sur chaque axe, et
  chaque isocourbe suit `Y = A / X`. Les maths vivent dans `src/utils/isocurve2d.ts`.
- Isocourbe vitale en bleu, isocourbe limite en rouge, paliers intermédiaires en pointillés de la
  couleur de l'empreinte des isocourbes. La zone cible (entre vital et limite) est teintée. Le bout
  des courbes porte « V = 1 » et « L = k » ; l'axe vertical nomme ses traits « Vital = 1 » et
  « Limite = k ». La valeur réelle (MWh, t CO2…) s'affiche au survol de ces libellés.
- Descendre = sobriété (moins de `Y`) ; aller à gauche = efficacité (moins de `A` par unité de `Y`).
- Le territoire étudié est un **losange doré** de taille fixe. Un point par sous-territoire, rond de
  sa couleur carte, surface ∝ population (échelle calculée sur les sous-territoires seuls) ; la flèche,
  de la couleur de l'empreinte des isocourbes (marron pour l'énergie, gris pour le carbone), mène à
  l'année trajectoire. Un territoire à intensité extrême sort du cadre et est signalé sous le
  titre (« N territoire(s) hors cadre »). L'info-bulle donne les deux empreintes par année et la
  population actuelle (2 chiffres significatifs ; le rond, lui, suit la prévision 2050).

## 3D

Un prisme par territoire, chaque empreinte en multiples de son vital : **hauteur = Gaïa**, **surface
avant = Énergie**, **volume = Carbone**. Donc largeur = Énergie / Gaïa (performance) et profondeur =
Carbone / Énergie (intensité carbone). Le territoire médian fait 40 px de large et de profond ; les
écarts extrêmes sont plafonnés (4 à 80 px), le volume n'est alors plus exact pour ce territoire.
Plus aucune boîte de limite en pointillés. Le nom est sous le prisme, en texte simple. Même rond
numéroté couleur carte que la 1D et la 2D. La **surface du rond** suit la population du territoire, avec le même plafond 1:5 que la
1D (un rond n'est jamais moins de 5 fois plus petit en surface que le plus grand du groupe). L'info-bulle donne la population
actuelle, comme en 2D.

## Palette de couleurs

La coloration des territoires suit `src/constants.ts` (détails dans
[Charte graphique](#/charte-graphique)) :

| État / empreinte | Couleur | Hex |
|---|---|---|
| Sous le vital | Bleu | `#3b82f6` |
| Au-dessus de la limite | Rouge | `#dc2626` |
| Gaïa (en plage normale) | Violet | `#800080` |
| Énergie (en plage normale) | Marron | `#a65e2e` |
| Carbone (en plage normale) | Gris | `#6c6960` |
