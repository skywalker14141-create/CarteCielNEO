# Données et composants de tiers

CarteCielNEO s'appuie sur le travail de nombreuses personnes et organisations. Ce projet n'est affilié à aucune d'elles. NINA, ASTAP, Cartes du Ciel, Stellarium et Guide appartiennent à leurs auteurs.

## Inclus dans `CarteCielNEO.py`

| Élément | Source | Conditions |
|---|---|---|
| Tracé des constellations | [d3-celestial](https://github.com/ofrohn/d3-celestial), Olaf Frohn | BSD 3 clauses (texte ci-dessous) |
| Contours des nébuleuses (données converties et simplifiées) | [OpenNGC](https://github.com/mattiaverga/OpenNGC), Mattia Verga | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr) ; ces données restent sous cette licence |
| Image et relief de la Lune | NASA's Scientific Visualization Studio, *CGI Moon Kit* (LRO, caméra LROC et altimètre LOLA) | crédit NASA |
| Image de Mercure | PIA15063, mission MESSENGER | NASA / Johns Hopkins University APL / Carnegie Institution of Washington |
| Image de Mars | mosaïque Viking MDIM 2.1 | USGS Astrogeology Science Center / NASA |
| Image de Jupiter | PIA07782, mission Cassini | NASA / JPL / Space Science Institute |

Les aspects de Vénus, Saturne et ses anneaux, Uranus, Neptune, Pluton et des satellites sont **dessinés par le programme** : ce sont des représentations, pas des photographies.

## Téléchargé à l'usage (non redistribué ici)

- Éphémérides planétaires **JPL DE440** (paquet Python `naif-de440`).
- Orbites et observations : **Minor Planet Center** (MPCORB, comètes, codes d'observatoires).
- **JPL** : Small-Body Database, Scout et Horizons (NASA/JPL-Caltech).
- Satellites artificiels : **CelesTrak**.
- Galaxies **REGALADE** : Tranin et al. 2026, *A&A* 706, A284.
- Position de la Tache rouge : fichier public de **Cartes du Ciel** (d'après le projet JUPOS).

Installés par toi : les bases d'étoiles **ASTAP** (Han Kleijn, d'après Gaia, ESA/DPAC) et le catalogue **GRAPPA3E** (Marc Serrau, d'après Gaia EDR3).

## Bibliothèques Python (installées par `pip`)

NumPy, PySide6, PyOpenGL, pyerfa, sgp4, jplephem, naif-de440, mpc-obscodes, pywin32 (Windows) et, avec une carte NVIDIA, CuPy et les bibliothèques CUDA. Chacune garde sa propre licence.

## Licence de d3-celestial

```
Copyright (c) 2015, Olaf Frohn
All rights reserved.

Redistribution and use in source and binary forms, with or without 
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, 
this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, 
this list of conditions and the following disclaimer in the documentation 
and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors 
may be used to endorse or promote products derived from this software without 
specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" 
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE 
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE 
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE 
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR 
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF 
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS 
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN 
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) 
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE 
POSSIBILITY OF SUCH DAMAGE.```
