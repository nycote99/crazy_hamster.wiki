# 🛠️ Architecture Technique

Cette page détaille les choix technologiques et la logique algorithmique utilisés dans le projet **Crazy Hamster**. L'objectif était de créer une application robuste, légère et performante sans aucune dépendance externe.

---

## 🏗️ Structure du Code

Le projet suit une approche **"Vanille"** (HTML/CSS/JS pur). Chaque module est auto-contenu pour faciliter la portabilité :
* **Logique Décentralisée** : Le CSS et le JavaScript sont intégrés directement dans les fichiers HTML pour garantir un chargement instantané sans requêtes HTTP supplémentaires pour des fichiers `.css` ou `.js` externes.
* **Variables CSS** : Utilisation du `:root` pour centraliser les couleurs et les dimensions, permettant une modification globale du thème en une seule ligne.

---

## 🧠 Algorithme du Labyrinthe (Maze Engine)

Le cœur du jeu repose sur une matrice de données et un algorithme de **Backtracking récursif**.

### 1. La Matrice de Données
Le labyrinthe est représenté techniquement par un tableau à deux dimensions (Array of Arrays). 
* `1` : Représente un mur (infranchissable).
* `0` : Représente un chemin (libre).
* `2` : Représente la sortie (zone de victoire).

### 2. Génération par Exploration en Profondeur
L'algorithme `walk(x, y)` procède ainsi :
1.  Il marque la cellule actuelle comme un chemin (`0`).
2.  Il mélange aléatoirement les 4 directions possibles (Nord, Sud, Est, Ouest).
3.  Pour chaque direction, il vérifie si la cellule située à **deux cases de distance** est encore un mur.
4.  Si oui, il supprime le mur intermédiaire et appelle la fonction `walk` récursivement sur la nouvelle cellule.
5.  Si toutes les directions sont bloquées, il "remonte" (backtrack) vers la cellule précédente pour continuer l'exploration.



---

## 🏎️ Moteur de Rendu et Physique

### Gestion des Collisions
La physique du jeu n'utilise pas de détection de "hitbox" complexe. Elle utilise une vérification de **coordonnées de grille** :
```javascript
if (grid[ny] && (grid[ny][nx] === 0 || grid[ny][nx] === 2)) {
    // Le mouvement est autorisé car la destination n'est pas un mur (1)
}
```
Cette méthode est extrêmement performante car elle réduit le calcul à une simple lecture de valeur dans un tableau.

### Animations du Timer
Le **Zen Timer** utilise la puissance du moteur de rendu du navigateur via les **animations CSS3** (`@keyframes`) plutôt que `setInterval`. 
* **Avantage** : Les animations sont gérées par le GPU (processeur graphique), ce qui économise la batterie de l'iPhone/Mac et offre une fluidité de 60 FPS constante.
* **Synchronisation** : La variable `--timer-duration` lie directement la logique temporelle à la vitesse de rotation visuelle.

---

## 📱 Optimisations Spécifiques

* **Pointer Events** : Utilisation de l'API `PointerEvents` pour unifier le support de la souris et du tactile.
* **Passive Listeners** : Les écouteurs d'événements sont optimisés pour ne pas bloquer le défilement principal (scrolling) du navigateur.
* **Viewport Locking** : Utilisation de `touch-action: none` et de scripts d'interception pour neutraliser les comportements natifs mobiles qui nuisent à l'expérience de jeu (zoom accidentel).

---

### Souhaites-tu que je termine par la page "Guide de Déploiement" pour automatiser ton flux de travail sur GitHub Pages ?