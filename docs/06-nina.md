# 6. CarteCielNEO avec NINA

[← Trouver des champs](05-champs.md) · [Dépannage →](07-depannage.md)

[NINA](https://nighttime-imaging.eu/) pilote ton matériel : monture, caméra, mise au point. CarteCielNEO te dit **où** regarder. Cette page explique comment les faire travailler ensemble, en partant de zéro.

```mermaid
flowchart LR
  C["CarteCielNEO<br/>(la carte)"] -- "A. cible : nom, AD, Déc" --> N["NINA<br/>(pilote le matériel)"]
  C -- "B. fichier séquence .json" --> N
  N --> M["monture, caméra, focuser"]
  C -. "C. pointage ASCOM (facultatif)" .-> M
  N -. "D. position de la monture" .-> C
```

| Méthode | Pour quoi | Difficulté |
|---|---|---|
| [A. Envoyer une cible](#méthode-a--envoyer-une-cible) | viser un objet tout de suite | facile |
| [B. Séquence de nuit](#méthode-b--toute-la-nuit-en-automatique) | photographier plusieurs champs sans rester devant | moyenne |
| [C. Monture depuis la carte](#piloter-la-monture-depuis-la-carte-facultatif) | déplacer la monture à la main | à manier avec prudence |
| [D. Bouton ⌖ NINA](#le-bouton--nina--la-carte-suit-la-monture) | voir sur la carte où pointe NINA | facile |

> ℹ️ Les noms des menus ci-dessous sont ceux de la version française de **NINA 3.3**, relevés dans son code source. Sur une autre version ou en anglais, ils peuvent différer un peu. La liaison n'a pas encore été essayée avec un NINA réel : si quelque chose ne correspond pas, signale-le dans l'onglet *Issues*.

## Avant de commencer

Vérifie que NINA sait déjà faire ceci, sans CarteCielNEO :

- [ ] ta caméra, ta monture et ton focuser se connectent (onglet **Équipement**) ;
- [ ] l'**astrométrie** (plate solving) fonctionne (**Options → Astrométrie**, avec ASTAP par exemple) ;
- [ ] la mise au point automatique fonctionne.

Et dans CarteCielNEO :

- [ ] **Réglages** indique **ton** lieu, ta focale et ton capteur.

> ⚠️ Le programme est livré réglé sur la station K19, à Banon. Si tu ne la changes pas, les positions seront calculées pour le mauvais endroit, et un astéroïde proche peut alors se retrouver **à côté du champ**.

## Brancher les deux (une seule fois)

Il n'y a **aucun plugin à installer**. CarteCielNEO se fait passer pour un logiciel de planétarium que NINA connaît déjà : *Cartes du Ciel* (ou *Stellarium*).

### 1. Lance CarteCielNEO

Dans le volet de gauche, rubrique **Monture et NINA**, tu dois lire **« NINA : prêt (Cartes du Ciel ou Stellarium) »**.

![La rubrique Monture et NINA](images/nina_panneau.png)

Si tu lis **« ports déjà pris »**, ferme le vrai Cartes du Ciel ou le vrai Stellarium, puis relance CarteCielNEO.

### 2. Règle NINA

Dans NINA : **Options → Équipement**, cadre **Planétarium** :

| Réglage | Valeur |
|---|---|
| Logiciel Planétarium préféré | **Cartes du Ciel** |
| Hôte | **localhost** |
| Port | **3292** |

Ce sont les valeurs d'origine de NINA : le plus souvent **il n'y a rien à changer**. Vérifie quand même le port : avec un autre numéro (`3293`…), NINA ne trouve pas la carte.

### 3. Fais l'essai (même sans matériel branché)

1. Dans CarteCielNEO, cherche `Vesta` et valide.
2. Dans NINA, ouvre **Cadrage** (l'Assistant de Cadrage).
3. Dans le panneau **Coordonnées**, clique sur le bouton d'importation. Son info-bulle dit *« Importer l'objet du planétarium actuellement sélectionné… »*.
4. Le nom et les coordonnées de Vesta apparaissent.

✅ Preuve que ça marche : dans CarteCielNEO, on lit **« Cible : (4) Vesta »** puis **« Lue par NINA il y a … s »**.

### 4. Donne aussi ton lieu à NINA (facultatif)

Dans NINA : **Options → Général**, cadre **Astrométrie**, bouton **« Obtenir la localisation depuis le logiciel Planétarium »**. NINA reprend la latitude, la longitude et l'altitude réglées dans CarteCielNEO.

---

## Méthode A : envoyer une cible

1. Dans CarteCielNEO, clique sur **Maintenant** (très important, voir l'astuce 2).
2. Choisis l'objet : clic sur la carte ou recherche.
3. Vérifie la hauteur dans la fiche : l'objet doit être bien au-dessus de l'horizon.
4. Dans NINA, clique sur le **bouton d'importation**. Il existe :
   - dans **Cadrage** ;
   - dans l'en-tête d'une cible du **Séquenceur Avancé** ;
   - dans le séquenceur simple.
5. Lance le pointage avec NINA (**Déplacer et centrer**).

**Ce que NINA reçoit :**

| Situation | Coordonnées envoyées |
|---|---|
| tu as cliqué sur un objet | celles de cet objet, à l'heure affichée |
| clic droit → *Prendre ce point comme cible pour NINA* | ce point du ciel |
| tu n'as rien choisi depuis le lancement | le centre de la carte |

Les coordonnées sont transmises en J2000 ; NINA fait les conversions.

### Cadrer plusieurs objets

Le rectangle bleu au milieu de la carte montre ce que verra la caméra. Fais glisser la carte jusqu'à y faire entrer les objets voulus, puis **clic droit au milieu du rectangle → Prendre ce point comme cible pour NINA**.

### Envoyer aussi l'angle de la caméra (facultatif)

Uniquement en mode Stellarium : choisis **Stellarium**, port **8090**, dans NINA, puis coche **« Transmettre aussi l'angle du cadre à NINA »** dans les Réglages de CarteCielNEO. L'angle envoyé est celui de la case **Angle caméra**.

---

## Méthode B : toute la nuit en automatique

### Étape 1 : choisir les champs

Dans CarteCielNEO, bouton **Champs**, **Proposer les champs**, puis **double-clic** sur ceux que tu gardes ([détails](05-champs.md)).

### Étape 2 : régler la séquence

Bouton **Réglages de la séquence…**

![Réglages de la séquence](images/seq_reglages.png)

| Réglage | Explication | Valeur de départ |
|---|---|---|
| Température du capteur | à choisir selon ta caméra et la saison : elle doit pouvoir l'atteindre | 2 °C |
| Durée de mise en température | refroidissement progressif | 10 min |
| Poses par champ et par passage | | 3 |
| Durée d'une pose | | 120 s |
| Seuil solaire | les poses commencent quand le Soleil descend sous cette hauteur | −16° |
| Altitude minimale des champs | un champ plus bas est sauté (s'ajoute à l'horizon personnalisé, voir l'astuce 6) | 30° |
| Délai entre mises au point | | 18 min |

### Étape 3 : enregistrer le fichier

Bouton **Séquence NINA…**, puis enregistre le fichier `.json` (le Bureau est proposé). En bas de la carte, un message rappelle les heures :

![Message après l'enregistrement](images/sequence_ok.png)

Dans ce message et dans la séquence, les heures sont celles **de ton PC**, pas en TU.

### Étape 4 : ouvrir la séquence dans NINA

1. Onglet **Séquenceur**, puis **Séquenceur Avancé** (NINA l'ouvre directement si le séquenceur simple est désactivé).
2. En bas à gauche : **Charger la séquence complète depuis le fichier JSON** (`Ctrl + O`).
3. Vérifie qu'aucune instruction ne porte de **point d'exclamation rouge** (NINA la sauterait). Le plus souvent, c'est un appareil qui n'est pas connecté.
4. En bas à droite, démarre la séquence.

### Ce que fait la séquence

```
Début
 ├─ Refroidir la caméra
 ├─ Attendre si l'altitude du Soleil   (il fait encore trop clair)
 └─ Déparquer le télescope
Cibles
 ├─ Mise au point de départ sur le premier champ
 └─ En boucle jusqu'à l'aube :
     pour chaque champ assez haut :
       Déplacer et centrer
       3 poses (mise au point avant, si le délai est écoulé)
     aucun champ assez haut ? nouvel essai une minute plus tard
Fin
 ├─ Parquer le télescope
 └─ Réchauffement Caméra
```

Chaque champ est revisité à chaque tour : c'est ce qui permet de voir les astéroïdes **bouger** d'une image à l'autre.

### Ce que la séquence ne fait pas

Elle ne contient **ni guidage, ni retournement au méridien, ni changement de filtre, ni gestion de coupole ou de toit**. Ajoute-les à la main si tu en as besoin :

- **monture équatoriale allemande** : ajoute le déclencheur **Retournement au méridien** à la zone des cibles ;
- **filtre** : place le bon filtre avant de démarrer (ou ajoute l'instruction de changement de filtre) ;
- **gain et offset** : ce sont les valeurs par défaut de ta caméra dans NINA ;
- **rotation** : « Déplacer et centrer » ne fait pas tourner la caméra. Voir l'astuce 7.

---

## Le bouton ⌖ NINA : la carte suit la monture

1. Dans NINA, connecte ta monture (onglet **Équipement**).
2. Dans CarteCielNEO, clique sur **⌖ NINA** (barre du haut). Le bouton reste enfoncé, la carte va sur le point visé par la monture et **y reste** : quand NINA pointe un autre champ, la carte suit. Ton zoom ne change pas (avec **Champ caméra**, tu vois ton champ).
3. Un **second clic** libère la carte : tu vas où tu veux.

Tout ce qui demande d'aller ailleurs libère aussi la carte : **Zénith**, **Sud**, **Opposition**, une recherche, **Centrer**, **Suivre**, un double-clic dans un tableau. Ce bouton ne fait que **lire** la position : il ne déplace pas la monture.

**D'où vient la position ?** Le programme essaie dans cet ordre :

| Source | Condition |
|---|---|
| l'extension **Alpaca** de NINA | installée (onglet **Plugins** de NINA) et active sur ce PC, port 32330 |
| le pilote ASCOM de la monture choisie dans NINA | lu dans ton profil NINA |
| le pilote choisi dans **Monture et NINA** | après l'avoir choisi dans la liste |

Si tu lis **« la monture n'est pas connectée dans NINA »**, connecte-la puis reclique. Avec un pilote ASCOM, il doit accepter deux programmes à la fois (astuce 14).

> ℹ️ Ce bouton a été essayé avec une imitation du serveur Alpaca, pas encore avec NINA et une vraie monture.

---

## Piloter la monture depuis la carte (facultatif)

Il faut Windows, la plateforme [ASCOM](https://ascom-standards.org/) et le pilote de ta monture.

1. Volet de gauche, **Monture et NINA** : choisis le pilote, puis **Connecter**. Un réticule montre alors où pointe la monture.
2. Choisis un objet, puis **Pointer la monture…** dans la fiche.
3. Lis la confirmation, puis **Pointer**. **Arrêter le mouvement** stoppe la monture.

Le programme refuse de pointer sous l'horizon ou la hauteur minimale, près du Soleil quand il est levé ou tout juste couché, ou si la monture est parquée. La position et ces limites sont revérifiées à l'instant où tu cliques sur **Pointer** : une confirmation restée ouverte longtemps ne peut pas envoyer la monture vers un objet qui s'est couché.

> ⚠️ **Jamais pendant qu'une séquence NINA tourne** : les deux se disputeraient la monture. La première fois, reste à côté d'elle, prêt à couper.

---

## NINA sur un autre PC

1. Dans les **Réglages** de CarteCielNEO, coche **« NINA est sur un autre PC du réseau local »**, puis **Enregistrer**.
2. Dans NINA, mets comme **Hôte** l'adresse IP du PC de la carte (commande `ipconfig`, ligne *IPv4*) ou son nom.
3. Sur le PC de la carte, autorise le port **3292** (ou **8090**) dans le pare-feu Windows.

Seuls les appareils du réseau local sont acceptés. N'active quand même cette option que sur un réseau **de confiance** (chez toi) : la liaison n'a pas de mot de passe.

---

## Trucs et astuces

### 1. Vérifie ton lieu avant tout
C'est l'oubli le plus facile à faire et le plus gênant. Un astéroïde proche de la Terre n'est pas vu au même endroit depuis deux observatoires éloignés.

### 2. Clique sur « Maintenant » avant d'importer
NINA reçoit la position de l'objet **à l'heure affichée par la carte**. Si tu as laissé la carte sur demain soir, NINA visera la position de demain.

### 3. Importe juste avant de pointer
Un NEO rapide file. À 30″/min, il parcourt **15′ en une demi-heure**. NINA garde les coordonnées du moment de l'import et ne suit pas l'astéroïde : réimporte avant chaque nouveau pointage.

### 4. Laisse arriver l'orbite JPL
Quand tu choisis un NEO, la ligne **Orbite** de la fiche change une fois l'orbite JPL reçue. Attends-la avant d'importer : l'orbite de base peut être nettement moins précise pour un passage proche.

### 5. Regarde « Lue par NINA »
Si le compteur ne repart pas de zéro quand tu cliques dans NINA, la demande n'est pas arrivée : vérifie le logiciel choisi, l'hôte et le port.

### 6. Même horizon dans les deux logiciels
Tes arbres et ton toit existent pour les deux ! Fais un fichier texte, une ligne par point, `azimut hauteur` :

```
# azimut  hauteur
0    25
90   40
180  15
270  30
```

Indique-le dans NINA (**Options → Général**, cadre **Astrométrie**, **Horizon personnalisé**) **et** dans les Réglages de CarteCielNEO (**Fichier d'horizon**). CarteCielNEO ne lit pas les fichiers `.hpts`.

Attention, la règle n'est pas la même partout :

| Où | Hauteur exigée |
|---|---|
| la **séquence** (dans NINA) | horizon **+** « Altitude minimale des champs » |
| la **recherche de champs** et le **pointage depuis la carte** | la **plus haute** des deux valeurs |

Exemple : avec des arbres à 20° et une altitude minimale de 30°, la séquence saute un champ sous **50°**. Si ton fichier d'horizon est fidèle, baisse cette altitude minimale à quelques degrés.

### 7. Oriente la carte comme tes images
Fais une astrométrie dans NINA, note l'angle trouvé et saisis-le dans **Angle caméra**. Compare ensuite une photo à la carte : si le cadre est penché dans le mauvais sens, essaie **360° moins** l'angle, ou le bouton **Inverser E/O**.

### 8. Reconnais tes images
La séquence nomme les cibles `Champ_01_6obj`, `Champ_02_5obj`… Pour retrouver ce nom dans tes fichiers, ajoute `$$TARGETNAME$$` au modèle de nom de fichier de NINA (**Options → Acquisition**, champ **Création image**).

### 9. Une séquence vaut pour une seule nuit
Les astéroïdes bougent. Refais les champs et la séquence chaque soir, après avoir mis MPCORB à jour si le fichier a plus de quelques jours.

### 10. Prévois le disque
Une image d'une caméra de 61 millions de pixels pèse environ 120 Mo. Une nuit d'hiver peut produire des dizaines de gigaoctets.

### 11. Mets le PC à l'heure
Pour mesurer un astéroïde, **l'heure de la pose compte autant que la position**. Synchronise l'horloge (Windows : Paramètres → Heure et langue → **Synchroniser maintenant**), surtout sur un PC resté éteint ou hors ligne.

### 12. Empêche la mise en veille
Règle Windows pour que le PC ne s'endorme pas pendant la nuit (Paramètres → Système → Alimentation).

### 13. Importation lente ?
Essaie `127.0.0.1` à la place de `localhost` dans le champ **Hôte** de NINA.

### 14. Un seul logiciel à la fois sur la monture
Si ton pilote ASCOM n'accepte qu'une connexion, l'utilitaire **ASCOM Device Hub** permet à NINA et à la carte de se la partager.

### 15. Pour t'entraîner
La méthode A marche de jour, sans aucun matériel : ouvre les deux logiciels et importe des cibles. Pour la séquence, lis-la d'abord tranquillement dans NINA, et **surveille la première nuit**.

[Dépannage →](07-depannage.md)
