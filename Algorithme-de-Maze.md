# 🧠 Algorithme de Génération (Backtracking)

Le labyrinthe est généré via un algorithme de **parcours en profondeur (DFS)**. 

### Étapes clés :
1. **Grille pleine** : On part d'une matrice remplie de murs (`1`).
2. **Visite récursive** : On choisit une cellule, on marque son passage (`0`), et on saute de 2 cases dans une direction aléatoire.
3. **Destruction des murs** : Si la destination est valide, on "casse" le mur entre les deux.

> Ce système garantit qu'il n'y a aucune zone isolée et qu'un seul chemin mène à la sortie. 🐹