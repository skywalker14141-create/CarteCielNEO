# 4. Les données

[← La carte en détail](03-la-carte.md) · [Trouver des champs →](05-champs.md)

Une carte du ciel a besoin de catalogues. Voici lesquels, et quand les rafraîchir. Tout se passe avec le bouton **Données**.

![La fenêtre Données](images/donnees.png)

| Donnée | Ce que c'est | Quand la mettre à jour |
|---|---|---|
| **Astéroïdes (MPCORB)** | les orbites de plus d'un million d'astéroïdes (Minor Planet Center) | chaque semaine ; et avant de chercher un NEO récent |
| **Comètes** | les orbites des comètes (MPC) | une fois par mois |
| **Satellites (TLE)** | les satellites artificiels (CelesTrak) | tous les deux ou trois jours si tu les suis : leurs orbites se périment vite |
| **Galaxies (REGALADE)** | environ 80 millions de galaxies | une seule fois (facultatif) |
| **Satellites des planètes (JPL)** | positions des lunes de Mars à Pluton | automatique |

Quand le fichier MPCORB a plus de 7 jours, le programme propose de lui-même de le retélécharger.

Un téléchargement coupé, ou une page d'erreur reçue à la place du fichier, ne remplace jamais tes données : l'ancien fichier est gardé et un message te prévient.

## Les satellites des planètes

Ils sont calculés par le JPL et téléchargés par tranches : environ six mois à la fois (45 jours avant la date affichée, 135 jours après). La tranche suivante est cherchée d'avance, quand il reste moins de 45 jours. Tu n'as rien à faire. Pendant une animation d'un jour par seconde ou plus, rien n'est téléchargé : la tranche arrive quand l'animation s'arrête. Sans internet, au-delà de la période téléchargée, seuls les satellites disparaissent : le reste de la carte fonctionne.

La liste des [phénomènes mutuels](03-la-carte.md#phénomènes-mutuels-phému) télécharge elle aussi les positions dont elle a besoin, pour les satellites de la planète choisie.

## Les étoiles

Deux catalogues sont possibles.

**Base ASTAP (conseillée, simple).** Installe [ASTAP](https://www.hnsky.org/astap.htm) et une base d'étoiles au format `.1476` : D05, D20, D50, D80, G05… Le programme les cherche dans `C:\Program Files\astap` ; un autre dossier s'indique dans **Réglages**. Le dossier d'ASTAP apporte aussi les noms des nébuleuses, amas et galaxies.

**GRAPPA3E (Gaia EDR3 complet, pour les experts).** Si tu possèdes ce catalogue, indique son dossier dans **Réglages**. Il sert pour les champs de 4° ou moins. S'il est absent, la carte affiche « Gaia (introuvable) » et prend les étoiles ASTAP : ce n'est pas une erreur.

## Les galaxies REGALADE (facultatif)

Le bouton **Télécharger** de la ligne Galaxies installe le catalogue REGALADE. Prévois **4 Go libres** (2,6 Go pendant l'installation, 1,3 Go ensuite) et parfois plus d'une heure.

## Guide 9

Si le logiciel Guide 9 est installé dans `C:\GUIDE9`, le programme peut y lire les fichiers d'astéroïdes, de comètes et de satellites. Il ne le modifie jamais ; entre les deux, le fichier le plus récent est utilisé.

## Où sont rangés les fichiers ?

Dans le dossier **`CarteCielNEO_donnees`**, à côté du programme. Il contient aussi `reglages.json` (tes réglages) et des copies préparées des catalogues (fichiers `.npy`), que le programme refait tout seul si elles manquent. Pour repartir des réglages d'origine, ferme le programme et efface `reglages.json`.

[Trouver des champs →](05-champs.md)
