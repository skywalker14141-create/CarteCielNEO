# 3. La carte en détail

[← Premiers pas](02-premiers-pas.md) · [Les données →](04-donnees.md)

![Les zones de la fenêtre](images/interface.png)

| N° | Zone |
|---|---|
| 1 | la barre du haut : recherche, temps, directions, tableaux |
| 2 | les icônes du Soleil, de la Lune et des planètes |
| 3 | le volet d'affichage (bord gauche) |
| 4 | la fiche de l'objet choisi (bord droit) |
| 5 | le cadre du capteur : ce que verrait ta caméra, avec une petite croix au centre |
| 6 | la boussole : où sont le nord et l'est |
| 7 | la barre du bas : messages, nombre d'objets, CUDA ou CPU |

## La barre du haut

| Bouton | Effet |
|---|---|
| **Chercher** | un nom (`Vesta`, `M31`, `Europe`, `ISS`), un numéro d'astéroïde, ou des coordonnées comme `05 35 17, -05 23 28` |
| **Date** | date et heure de la carte, en TU |
| **Maintenant** | suit l'heure réelle |
| **◀ ▶** et la liste à côté | recule ou avance d'un pas |
| **⏪ ⏩** et la liste à côté | animation, de « temps réel » à « 10 jours/s » |
| **Zénith** | regarde juste au-dessus de toi |
| **Sud** | plein sud, à 40° de hauteur |
| **Opposition** | le point opposé au Soleil |
| **Champ caméra** | zoome sur ce que verra ta caméra ([détails](#champ-caméra)) |
| **⌖ NINA** | la carte suit la monture de NINA ([détails](06-nina.md#le-bouton--nina--la-carte-suit-la-monture)) |
| **Nuit** | tout l'écran passe en rouge pour garder les yeux habitués à l'obscurité |
| **NEOCP**, **Mes mesures**, **Champs** | ouvrent les tableaux du bas |
| **Données**, **Réglages** | ouvrent les fenêtres correspondantes |

**Zénith**, **Sud** et **Opposition** changent la direction regardée, pas le zoom : tu gardes le champ que tu avais.

La recherche d'une planète ou d'un candidat NEOCP garde aussi ton zoom. La recherche d'un autre objet (astéroïde, comète, étoile, galaxie…) resserre le champ à 12° s'il est plus large (0,3° pour un satellite de planète).

### Champ caméra

Un clic zoome pour que le cadre du capteur, tel qu'il est orienté, remplisse presque la hauteur de la carte. Le centre ne bouge pas. Un second clic revient au zoom d'avant. La case **Champ du capteur** se coche toute seule. La taille du cadre vient de la **Focale** et du **Capteur** des Réglages.

## Le volet de gauche

**Orientation de la carte**

- *Comme la caméra* : l'image de la carte est tournée comme tes photos. Indique l'**Angle caméra**.
- *Nord en haut* : la présentation classique des atlas.
- *Horizon* : le sol en bas, comme à l'œil nu.
- **Inverser N/S** et **E/O** : pour les montages avec miroir.

**Système solaire** : coche ce que tu veux voir, et fixe la magnitude limite. Si la carte est encombrée, baisse la limite (par exemple 18 au lieu de 21).

**Ciel** : étoiles, galaxies, amas et nébuleuses. Le curseur **Densité** montre plus ou moins d'étoiles. **Catalogue** choisit entre les étoiles ASTAP et Gaia (GRAPPA3E).

**Repères** : noms, grille, horizon, constellations, écliptique, champ du capteur (le cadre et sa croix centrale), champs proposés.

**Monture et NINA** : voir [CarteCielNEO avec NINA](06-nina.md).

## La fiche de l'objet (volet de droite)

Elle indique la position, la hauteur, les heures de lever, de passage au méridien et de coucher, la magnitude, la vitesse, la distance, et pour les astéroïdes l'orbite utilisée. Pour le Soleil, la Lune et les planètes, elle ajoute le **diamètre apparent** (pour Saturne, celui des anneaux entre parenthèses).

### Lever, méridien, coucher

- Les heures sont en **TU** ; la mention « le 27/12 » signale un autre jour que celui de la carte.
- Si l'objet est levé, ce sont les heures du passage en cours ; sinon, celles du prochain.
- Elles valent pour un **horizon plat**, réfraction comprise : ton fichier d'horizon (arbres, toit) n'est pas pris en compte ici. Pour le Soleil et la Lune, c'est le bord supérieur qui compte.
- « ne se lève pas » : jamais visible depuis chez toi ; « ne se couche pas » : toujours au-dessus de l'horizon.
- Pour un satellite artificiel, « Méridien » est remplacé par « Culmination » (le point le plus haut du passage).

| Bouton | Effet |
|---|---|
| **Centrer** | met l'objet au milieu |
| **Suivre** | le garde au milieu quand le temps passe |
| **Trajet de la nuit** | dessine son chemin, avec les heures |
| **Éphéméride** | tableau des positions au cours du temps |
| **Orbite JPL** | télécharge l'orbite la plus précise auprès du JPL |
| **Pointer la monture…** | envoie la monture dessus (voir [NINA](06-nina.md#piloter-la-monture-depuis-la-carte-facultatif)) |

Pour Saturne, un bouton **Anneaux au fil des années…** montre leur inclinaison d'une année à l'autre.

Pour Jupiter, Saturne, Uranus et leurs satellites, un bouton **Phénomènes mutuels (phému)…** ouvre [la liste des éclipses et des occultations entre satellites](#phénomènes-mutuels-phému).

Pour un astéroïde proche de la Terre (NEO), l'orbite JPL est chargée automatiquement. La ligne **Orbite** de la fiche dit d'où viennent les calculs.

## Le clic droit

- **Trajet sur 2 heures** d'un objet mobile (pratique pour voir s'il sortira du cadre) ;
- **Phénomènes mutuels des satellites de…**, sur Jupiter, Saturne, Uranus ou un de leurs satellites ;
- **Qu'y a-t-il ici ?** : la liste de tout ce qui se trouve à moins de 5′ ;
- **Centrer ici** ;
- **Prendre ce point comme cible pour NINA** ;
- **Pointer la monture ici…** ;
- **Copier les coordonnées**.

## Les tableaux du bas

On les ferme avec **Fermer ×** ou la touche `Échap`.

### Éphéméride

Choisis le début, la fin et le pas, puis **Calculer**. **Cette nuit** remplit les heures du crépuscule à l'aube. **Tracer** dessine la trajectoire. **Comparer à JPL Horizons** mesure l'écart avec les calculs du JPL. **Exporter CSV…** enregistre le tableau (ouvrable dans un tableur).

### NEOCP

La *NEO Confirmation Page* du Minor Planet Center liste les objets tout juste découverts qui attendent confirmation. Clique sur **Actualiser** (internet nécessaire).

Un **double-clic** sur un candidat amène la carte sur lui **en gardant ton zoom**. Comme leur orbite est incertaine, le programme dessine **un nuage de positions possibles** et indique le rayon de la zone où ils se trouvent probablement. Les filtres en haut du tableau écartent les candidats hors de portée : part des orbites dans ton champ, magnitude, nombre de mesures, ancienneté, score, hauteur.

### Mes candidats

Pour un objet que **tu** as mesuré : charge ou colle tes mesures, au format MPC 80 colonnes ou ADES (PSV ou XML). Le programme calcule une orbite et place l'objet sur la carte.

![Coller des mesures](images/coller.png)

### Champs

Voir [Trouver des champs d'astéroïdes](05-champs.md).

### Phénomènes mutuels (phému)

Les satellites d'une planète passent parfois l'un devant l'autre (**occultation**), ou l'un dans l'ombre de l'autre (**éclipse**). Cela n'arrive que pendant une saison de quelques mois, quand le Soleil et la Terre passent dans le plan des satellites : tous les 6 ans environ pour Jupiter (la saison en cours va jusqu'à l'été 2027), tous les 15 ans pour Saturne (la dernière autour de mai 2025, la prochaine autour de janvier 2039), tous les 42 ans pour Uranus.

![L'ombre d'Io sur Ganymède, et la liste des phénomènes](images/phemu.png)

La liste couvre six mois : 45 jours avant la date de la carte, 135 jours après. **Six mois avant** et **Six mois après** passent à la suite ; hors saison, ces boutons mènent à la saison la plus proche. Les positions qui manquent sont demandées au JPL (internet nécessaire).

- Un **double-clic**, ou **Voir le maximum** : la carte va au milieu du phénomène, assez près pour voir les disques et l'ombre.
- **▶ Animer** : le phénomène se rejoue depuis son début, une minute par seconde, et s'arrête à la fin. Le bouton **Suivre** s'enclenche tout seul.
- **Visibles d'ici** : ne garde que ce qui se passe la nuit, avec la planète au-dessus de la hauteur minimale des Réglages et un satellite ni caché ni éteint par sa planète. Décoché, le reste apparaît en gris.

| Colonne | Sens |
|---|---|
| **Début, Maximum, Fin** | heures TU vues de la Terre : le trajet de la lumière est compris |
| **Phénomène** | « Io éclipse Ganymède » : l'ombre d'Io passe sur Ganymède ; « Europe occulte Io » : Europe passe devant Io |
| **Lumière perdue** | ce que perd, au plus fort, le satellite éclipsé ou occulté. Pendant une occultation, tu mesures les deux satellites ensemble : la baisse paraît plus faible |
| **Écart au bord** | distance entre le satellite et le bord de la planète : trop près, elle éblouit |
| **Hauteur, Ciel** | hauteur de la planète et état du ciel chez toi, au maximum |

Pendant un phénomène, la fiche du satellite dit ce qui lui arrive (« éclipsé par Io ») et la lumière qu'il perd ; sa magnitude en tient compte. En champ large, son point pâlit sur la carte.

[Les données →](04-donnees.md)
