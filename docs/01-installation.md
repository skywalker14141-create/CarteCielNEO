# 1. Installation

[← Accueil](../README.md) · [Premiers pas →](02-premiers-pas.md)

Aucune connaissance en informatique n'est nécessaire. Compte une petite demi-heure, surtout faite d'attente pendant les téléchargements.

## Étape 1 : installer Python

Python est le moteur qui fait tourner le programme. Il est gratuit.

1. Va sur <https://www.python.org/downloads/windows/>.
2. Télécharge un installateur **Windows 64 bits** de Python **3.12** (c'est la version avec laquelle le programme a été essayé ; il faut au minimum la 3.9).
3. Lance l'installateur.
4. **Important** : sur le premier écran, coche **« Add python.exe to PATH »**.
5. Clique sur **Install Now** et attends la fin.

## Étape 2 : télécharger CarteCielNEO

1. Sur la page d'accueil du projet, clique sur le bouton vert **Code**, puis sur **Download ZIP**.
2. Dans ton dossier Téléchargements, fais un clic droit sur le fichier ZIP puis **Extraire tout…**
3. Choisis un dossier simple, par exemple `C:\Astro\`.

> ⚠️ Évite `C:\Program Files` : Windows empêche d'y écrire, et le programme range ses données à côté de lui.

## Étape 3 : premier lancement

Double-clique sur **`CarteCielNEO.py`**.

Une petite fenêtre **« Premier lancement : installation des composants »** apparaît. Le programme télécharge tout seul les pièces qui lui manquent (quelques centaines de mégaoctets). Laisse faire : la carte s'ouvre ensuite toute seule. Les lancements suivants sont directs.

> Une fenêtre noire peut rester ouverte derrière la carte : **ne la ferme pas**, cela fermerait le programme.

**Si le double-clic ne fait rien** ou ouvre un éditeur de texte :

1. Ouvre le dossier où se trouve `CarteCielNEO.py`.
2. Clique dans la barre d'adresse de l'Explorateur, tape `cmd` et valide : une fenêtre noire s'ouvre dans ce dossier.
3. Tape ceci puis valide :

```
py CarteCielNEO.py
```

Si un message d'erreur s'affiche, il reste visible dans cette fenêtre : voir le [dépannage](07-depannage.md).

**Astuce** : pour avoir une icône sur le Bureau, fais un clic droit sur `CarteCielNEO.py` → **Envoyer vers** → **Bureau (créer un raccourci)**.

## Étape 4 : télécharger les astéroïdes

Au premier démarrage, la fenêtre **Données** s'ouvre d'elle-même. Clique sur **Télécharger** pour les lignes **Astéroïdes (MPCORB)**, **Comètes** et **Satellites (TLE)**.

![La fenêtre Données](images/donnees.png)

Le fichier des astéroïdes est gros (plusieurs centaines de mégaoctets une fois décompressé) : la progression s'affiche en bas de la fenêtre.

## Étape 5 : indiquer où tu observes

Clique sur **Réglages** (en haut à droite).

![La fenêtre Réglages](images/reglages.png)

- **Station MPC** : si tu as un code d'observatoire, choisis-le dans la liste.
- Sinon, choisis le **lieu libre** et saisis ta latitude, ta longitude et ton altitude.
- **Focale** et **Capteur** : ceux de ton instrument. Ils dessinent sur la carte le rectangle que verra ta caméra.

> Le programme est livré réglé sur la station **K19** (PASTIS, Banon), une focale de 618 mm et un capteur de 36 × 24 mm. **Change-les**, sinon les positions et le cadrage seront faux pour toi.

Clique sur **Enregistrer**.

## Étape 6 (conseillée) : les étoiles

Sans catalogue, la carte n'affiche pas d'étoiles. Installe [ASTAP](https://www.hnsky.org/astap.htm) puis une base d'étoiles **D20** (ou D05, D50, D80) proposée sur la même page. Si tu fais déjà de l'astrométrie (« plate solving ») avec ASTAP dans NINA, **tu les as déjà**.

Détails dans [les données](04-donnees.md#les-étoiles).

## Carte graphique NVIDIA (facultatif)

Si ton PC a une carte NVIDIA avec un pilote à jour, le programme installe aussi **CUDA** au premier lancement. En bas à droite de la carte :

- 🟢 **CUDA** : le calcul se fait sur la carte graphique.
- 🔴 **CPU** : il se fait sur le processeur. Tout marche. Au premier lancement, ou après un changement de date de plusieurs jours, la carte montre tout de suite des positions presque justes (quelques secondes d'arc le plus souvent), puis les affine toute seule en arrière-plan : tu peux continuer pendant ce temps. Si ton PC a une carte NVIDIA, voir [Réparer CUDA](07-depannage.md#réparer-cuda).

## Mettre à jour ou désinstaller

- **Mettre à jour** : remplace seulement `CarteCielNEO.py` par la nouvelle version. Garde le dossier `CarteCielNEO_donnees`, qui contient tes réglages et tes téléchargements.
- **Désinstaller** : efface le dossier du programme.

[Premiers pas →](02-premiers-pas.md)
