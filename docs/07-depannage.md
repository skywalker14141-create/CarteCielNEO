# 7. Dépannage

[← NINA](06-nina.md) · [Lexique →](08-lexique.md)

## Le programme ne démarre pas

| Symptôme | Que faire |
|---|---|
| Le double-clic ouvre un éditeur de texte | clic droit → **Ouvrir avec** → **Python** ; ou `py CarteCielNEO.py` dans une fenêtre de commande ([installation](01-installation.md#étape-3--premier-lancement)) |
| Une fenêtre noire apparaît et disparaît | lance le programme depuis une fenêtre de commande pour lire le message |
| « Installation impossible » | vérifie la connexion internet, puis relance ; le texte de l'erreur est affiché |
| « Ce programme demande Python 3.9 ou plus récent » | installe Python 3.12 |

## La carte

| Symptôme | Que faire |
|---|---|
| Aucune étoile | installe ASTAP et une base `.1476`, ou corrige le dossier dans **Réglages** |
| « Gaia (introuvable) » | normal si tu n'as pas GRAPPA3E : les étoiles ASTAP sont utilisées |
| Aucun astéroïde | bouton **Données** → télécharge MPCORB ; vérifie les cases et la magnitude limite du volet gauche |
| Les positions semblent fausses | vérifie le lieu dans **Réglages**, clique sur **Maintenant**, mets l'heure du PC à jour, rafraîchis MPCORB |
| La carte est trop chargée | baisse les magnitudes limites, décoche des rubriques, réduis **Densité** |
| Tout est rouge | c'est le mode nuit : bouton **Nuit** |
| La carte semble à l'envers | volet gauche → **Orientation** → *Nord en haut* ; vérifie **Inverser N/S** et **E/O** |
| Un satellite de planète manque | il faut internet au moins une fois pour la période affichée |
| La liste des phénomènes mutuels est vide | décoche **Visibles d'ici** ; hors saison, c'est normal : le texte au-dessus du tableau donne les dates de la saison la plus proche |

## Vitesse

| Symptôme | Que faire |
|---|---|
| **● CPU** en rouge alors que tu as une carte NVIDIA | clique sur **● CPU**, puis sur **Réparer CUDA…** ([ci-dessous](#réparer-cuda)) |
| Sans carte NVIDIA, « Perturbations planétaires… » reste affiché un moment en bas | c'est normal au premier lancement ou après un changement de date de plusieurs jours : la carte affine ses positions en arrière-plan, tu peux continuer |
| Tout est lent sans carte NVIDIA | baisse la magnitude limite des astéroïdes, décoche les satellites artificiels |

### Réparer CUDA

Au démarrage, si une carte NVIDIA est là mais que le calcul reste sur le processeur, une fenêtre donne la raison (la case **Ne plus ouvrir cette fenêtre au démarrage** la fait taire).

1. Ferme les autres programmes Python.
2. Clique sur **Réparer CUDA…**. La carte se ferme et une fenêtre de commande s'ouvre : elle fait le diagnostic.
3. S'il manque quelque chose, elle propose de le télécharger (internet nécessaire) : réponds **O** (oui).
4. Appuie sur Entrée pour relancer la carte : en bas à droite, **● CUDA** en vert.

Si ça échoue, le fichier `rapport_CUDA.txt`, à côté du programme, dit pourquoi : joins-le à ton signalement, après avoir retiré les noms de dossiers personnels. Si le pilote NVIDIA est trop ancien, mets-le d'abord à jour.

La même réparation se lance à la main : `py CarteCielNEO.py --reparer-cuda`.

## Champs

| Symptôme | Que faire |
|---|---|
| Aucun champ proposé | mets **0** dans « Vitesse de », élargis la magnitude, baisse « Objets ≥ » ou « Hauteur utile » |

## NINA

| Symptôme | Que faire |
|---|---|
| **⌖ NINA** se relâche : « Position de NINA inconnue » | connecte la monture dans NINA ; sinon choisis son pilote dans **Monture et NINA** et clique sur **Connecter** ([détails](06-nina.md#le-bouton--nina--la-carte-suit-la-monture)) |
| « NINA : ports déjà pris » | ferme Cartes du Ciel et Stellarium, relance CarteCielNEO |
| « Liaison NINA désactivée » | **Réglages** → coche **Répondre à NINA**, puis **Enregistrer** |
| NINA : « Impossible de se connecter à … » | CarteCielNEO est-il ouvert ? Hôte `localhost`, port `3292` (Cartes du Ciel) ou `8090` (Stellarium). Regarde bien le **numéro exact** : un port `3293` au lieu de `3292`, par exemple, suffit à faire refuser la connexion (**Options → Équipement → Planétarium**) |
| NINA : « Il n'y a aucun objet actuellement sélectionné » ou mauvaises coordonnées | clique d'abord sur un objet de la carte, puis réimporte |
| La séquence a des points d'exclamation rouges | connecte la caméra, la monture et le focuser ; configure l'astrométrie |
| La séquence attend sans rien faire | c'est prévu : elle attend la nuit, l'heure prévue ou qu'un champ monte assez haut |

## Signaler un problème

Ouvre un ticket dans l'onglet **Issues** du projet, avec :

- ce que tu as fait, ce que tu attendais, ce qui s'est passé ;
- le message d'erreur copié en entier ;
- ta version de Windows et de Python, avec ou sans carte NVIDIA.

> ⚠️ Cette page est **publique** : retire de tes copies d'écran et de tes messages ce qui ne doit pas l'être (adresse, position précise de chez toi, nom d'utilisateur dans les chemins de fichiers).

[Lexique →](08-lexique.md)
