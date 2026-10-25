<div align="center">

# 🔲 BSQ — 42 School

*Find the largest possible square on a grid avoiding obstacles.*

[![Norminette](https://img.shields.io/badge/Norminette-Passing-brightgreen?style=flat-square)](https://github.com/42School/norminette)
[![Language](https://img.shields.io/badge/Language-C-blue?style=flat-square)](https://en.wikipedia.org/wiki/C_(programming_language))
[![Repo](https://img.shields.io/badge/GitHub-bsq-informational?style=flat-square)](https://github.com/Mnzoom/bsq)

</div>

---

## 📋 À propos du projet

**BSQ** (Biggest Square) est un projet phare du cursus de l'école 42. L'objectif est de trouver et d'afficher le plus grand carré possible sur une carte donnée contenant des obstacles, sans chevaucher ces derniers.

Si plusieurs carrés de même taille maximale existent, le programme privilégie le carré situé le plus haut, puis le plus à gauche.

---

## 🗺️ Format de la carte

La première ligne de la carte contient les informations de configuration :
1. Le nombre de lignes de la grille.
2. Le caractère représentant les cases vides (ex: `.`).
3. Le caractère représentant les obstacles (ex: `o`).
4. Le caractère utilisé pour remplir le plus grand carré trouvé (ex: `x`).

### Exemple de carte d'entrée (`map.txt`) :
```text
9.ox
..................
....o.............
............o.....
..................
....o.............
............o.....
..................
..................
..................
```
9.ox
xxxx..............
xxxx..............
xxxx........o.....
xxxx..............
....o.............
............o.....
..................
..................
..................

🛠️ Algorithme & Complexité
Le projet utilise une approche basée sur la programmation dynamique pour résoudre le problème efficacement, même sur de très grandes cartes :
Principe : Création d'une matrice auxiliaire où chaque case (i, j) stocke la taille du plus grand carré dont le coin inférieur droit se termine à cette position.
Formule de récurrence :
DP[i][j]=1+min(DP[i−1][j],DP[i][j−1],DP[i−1][j−1])
Complexité temporelle : O(N×M) où N est le nombre de lignes et M le nombre de colonnes (parcours en une seule passe).
Gestion de la mémoire : Parsing et allocation dynamique optimisés pour minimiser l'empreinte mémoire lors du traitement de fichiers volumineux.
🚀 Installation & Utilisation
Prérequis
Un compilateur C (gcc ou clang)
Make
Compilation
Clone le dépôt et génère l'exécutable bsq
git clone [https://github.com/Mnzoom/bsq.git](https://github.com/Mnzoom/bsq.git)
cd bsq
make
Exécution
1. Passer un ou plusieurs fichiers de cartes en arguments :
2. ./bsq map1.txt map2.txt
3. 👨‍💻 Auteur
Clément N'GOÏE — 42
GitHub : @Mnzoom
