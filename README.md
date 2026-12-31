# CarteCielNEO

**Une carte du ciel pour chasser les astéroïdes, qui parle directement à [NINA](https://nighttime-imaging.eu/).**

CarteCielNEO montre le ciel tel qu'il est depuis ton observatoire : les astéroïdes, les comètes, les planètes et leurs satellites, à l'heure que tu choisis. En un clic tu envoies une cible à NINA, ou tu fabriques la séquence de toute une nuit.

Le programme est en français, tient dans **un seul fichier** (`CarteCielNEO.py`) et installe lui-même ce qui lui manque.

![La carte à l'ouverture](docs/images/accueil.png)

> Les captures de ce guide ont été faites sur une machine sans catalogue d'étoiles et sans carte NVIDIA. Chez toi, avec [ASTAP](docs/04-donnees.md#les-étoiles), les étoiles apparaissent.

## Ce que tu peux faire

- Voir **les astéroïdes, les comètes et les satellites artificiels** à leur place, à la date que tu veux.
- **Envoyer une cible à NINA** sans recopier de coordonnées.
- **Suivre sur la carte la monture de NINA** d'un clic (bouton ⌖ NINA), et zoomer sur le **champ de la caméra**.
- Trouver **les champs où photographier plusieurs astéroïdes à la fois** et générer la **séquence NINA** de la nuit.
- Suivre les **candidats NEOCP** du Minor Planet Center et tes propres découvertes.
- Calculer des **éphémérides** et les comparer au JPL.
- Regarder **la Lune, les planètes et leurs satellites** de près, avec les passages, les ombres et les éclipses.
- Trouver et revoir les **phénomènes mutuels** des satellites de Jupiter, Saturne et Uranus (phému).
- Piloter une **monture ASCOM** depuis la carte (facultatif).

## Ce qu'il te faut

| | |
|---|---|
| **Obligatoire** | un PC avec Windows 10 ou 11, [Python](https://www.python.org/downloads/) (3.12 conseillé), une connexion internet au premier lancement |
| **Pour les étoiles** | [ASTAP](https://www.hnsky.org/astap.htm) et une de ses bases d'étoiles (D20 par exemple) |
| **Pour l'automatisation** | [NINA](https://nighttime-imaging.eu/) 3.x |
| **Facultatif** | une carte graphique NVIDIA (le calcul est bien plus rapide), une monture avec pilote [ASCOM](https://ascom-standards.org/) |

## Démarrage rapide

1. Installe Python en cochant **« Add python.exe to PATH »**.
2. Télécharge ce projet (bouton vert **Code → Download ZIP**) et décompresse-le dans `C:\Astro\`.
3. Double-clique sur `CarteCielNEO.py`. La première fois, patiente pendant l'installation.
4. Dans la fenêtre **Données** qui s'ouvre, télécharge les astéroïdes (MPCORB).
5. Ouvre **Réglages** et indique **ton** lieu d'observation (le programme est réglé sur la station K19, à Banon).

Le détail est dans [l'installation](docs/01-installation.md).

## Le guide

| Page | Pour quoi faire |
|---|---|
| [1. Installation](docs/01-installation.md) | installer pas à pas, même sans jamais avoir utilisé Python |
| [2. Premiers pas](docs/02-premiers-pas.md) | les dix premières minutes |
| [3. La carte en détail](docs/03-la-carte.md) | tous les boutons, volets et tableaux |
| [4. Les données](docs/04-donnees.md) | quoi télécharger, quand, et où cela va |
| [5. Trouver des champs d'astéroïdes](docs/05-champs.md) | le planificateur intégré |
| **[6. CarteCielNEO avec NINA](docs/06-nina.md)** | **la liaison, les séquences, les trucs et astuces** |
| [7. Dépannage](docs/07-depannage.md) | quand quelque chose ne marche pas |
| [8. Lexique](docs/08-lexique.md) | les mots compliqués expliqués simplement |

## Ce qui est vérifié, et ce qui ne l'est pas

Positions comparées à **JPL Horizons** pendant le développement (le plus grand écart mesuré) :

| Cas | Écart |
|---|---|
| Astéroïde en passage très proche (jusqu'à 28 000 km), orbite JPL | 0,03″ |
| Éros, orbite JPL intégrée sur 22 ans | 0,017″ |
| Satellites de Mars, Jupiter, Saturne et Pluton (un instant contrôlé) | 0,006″ |
| Satellites d'Uranus (un instant contrôlé) | 0,055″ |

Ces chiffres valent pour ces cas-là. La précision réelle d'un astéroïde dépend surtout de la qualité de son orbite.

Phénomènes mutuels des satellites, comparés à des prédictions publiées :

- **Jupiter, 2026-2027** : 283 retrouvés sur les 287 de l'IMCCE, la moitié à moins de 5 secondes près. Les 4 autres sont des frôlements (0,2 % de lumière perdue au plus).
- **Saturne, 2025-2026** : les 11 de la liste d'IOTA/ES sont retrouvés, la moitié à moins de 36 secondes près, le pire à 2 min 15 s.

Ces essais ont été faits avec des théories du mouvement des satellites (L1.2 et TASS 1.7), pas avec les positions du JPL que le programme télécharge.

**À savoir avant de t'en servir :**

- La liaison avec NINA et le fichier de séquence ont été vérifiés **en les comparant au code source de NINA**, mais pas encore essayés avec un NINA réel.
- Le pointage d'une monture ASCOM n'a été essayé qu'avec une monture simulée : la première fois, reste à côté de la monture.
- C'est un programme d'amateur, fourni sans aucune garantie.

## Données et remerciements

Éphémérides JPL DE440, orbites du Minor Planet Center et du JPL, contours d'OpenNGC, constellations de d3-celestial, images NASA et USGS. La liste complète et les licences sont dans [THIRD-PARTY.md](THIRD-PARTY.md).

Aucune licence libre n'a été choisie pour le code de CarteCielNEO : il est publié pour être lu et essayé, et tous les droits restent à son auteur.
