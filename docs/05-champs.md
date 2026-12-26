# 5. Trouver des champs d'astéroïdes

[← Les données](04-donnees.md) · [CarteCielNEO avec NINA →](06-nina.md)

Pourquoi photographier un seul astéroïde quand on peut en avoir six sur la même image ? L'onglet **Champs** cherche, pour la nuit affichée, les zones du ciel de la taille de ton capteur qui en contiennent le plus.

![L'onglet Champs avec vingt propositions](images/champs.png)

## En quatre gestes

1. Clique sur **Champs** (en haut à droite).
2. Clique sur **Proposer les champs** et patiente (plus longtemps sans CUDA).
3. **Clique** sur une ligne : la carte montre ce champ et la liste de ses objets à droite.
4. **Double-clique** sur les champs que tu veux photographier : ils prennent un numéro dans la colonne **NINA**.

Dans le tableau, les heures (**Début**, **Méridien**, **Fin**) sont en **TU**. Sur la carte, le champ choisi est encadré en jaune, ceux de ta séquence en orange, les autres en bleu.

La nuit calculée est celle de la date affichée ; si tu es en pleine journée, c'est la nuit qui vient.

## Les critères

| Critère | Signification | Valeur de départ |
|---|---|---|
| **V de … à …** | magnitude des astéroïdes recherchés (grand = faible) | 15 à 17 |
| **Vitesse de … à …** | en secondes d'arc par minute | 1 à 40 |
| **Hauteur utile** | on ne compte que le temps passé au-dessus | 40° |
| **Soleil ≥** | écart minimal au Soleil | 70° |
| **Déc ≤** | déclinaison maximale | 66° |
| **Voie lactée ≥** | écart à la Voie lactée (trop d'étoiles gênent) | 10° |
| **Capteur utile** | part du capteur prise en compte, pour garder une marge sur les bords | 90 % |
| **Objets ≥** | nombre minimal d'astéroïdes par champ | 3 |
| **Champs ≤** | nombre de propositions | 20 |
| **NEO**, **Comètes**, **NEOCP et mes candidats** | ne compter que ces objets-là (« Objets ≥ » passe alors à 1). Aucune case cochée : tout compte | non cochés |

> 💡 **« Aucun champ trouvé » ?** La vitesse minimale de départ (1″/min) écarte presque tous les astéroïdes de la ceinture principale, qui avancent plus lentement. **Mets 0 dans « Vitesse de »** pour les voir. Tu peux aussi élargir la plage de magnitude ou baisser « Objets ≥ ».

La limite de magnitude dépend de ton instrument, de ton ciel et de tes poses : commence prudemment (15 à 17), puis monte.

## Ensuite

Le bouton **Séquence NINA…** transforme tes champs en programme de nuit : voir [la page NINA](06-nina.md#méthode-b--toute-la-nuit-en-automatique).
