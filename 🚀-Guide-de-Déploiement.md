Ce guide explique comment héberger **Crazy Hamster** gratuitement et comment gérer les mises à jour de manière professionnelle via GitHub.

---

## 🌍 Mise en ligne avec GitHub Pages

GitHub Pages est le moyen le plus simple de transformer ton code en un site web fonctionnel accessible via une URL.

### Configuration (Clic-par-clic)
1.  Rends-toi sur l'onglet **Settings** (Paramètres) de ton dépôt GitHub.
2.  Dans la barre latérale gauche, clique sur **Pages**.
3.  Sous la section **Build and deployment** > **Branch** :
    * Sélectionne la branche `main`.
    * Sélectionne le dossier `/(root)`.
4.  Clique sur **Save**.
5.  Attends environ 1 à 2 minutes. Un bandeau apparaîtra en haut de la page avec ton URL (ex: `https://ton-pseudo.github.io/crazy-hamster/`).

---

## 📱 Optimisation "PWA" (Web App)

Bien que ce ne soit pas une application native, le projet est configuré pour se comporter comme tel sur iPhone et Android grâce aux balises présentes dans le `<head>` de tes fichiers.

### Pour une expérience plein écran :
* **Sur iOS** : En ouvrant le lien dans Safari, utilise l'option "Sur l'écran d'accueil". Le jeu s'ouvrira sans l'interface de Safari (grâce à la balise `apple-mobile-web-app-capable`).
* **Sur Android** : Chrome proposera automatiquement d'installer l'application sur l'écran d'accueil après quelques visites.

---

## 🔄 Flux de travail (Workflow) recommandé

Puisque tu travailles avec des outils comme Docker et GitHub au quotidien, voici la méthode la plus propre pour mettre à jour ton projet :

### 1. Modifications locales
Fais tes tests sur ton ordinateur. Une fois qu'un bug est corrigé ou qu'une fonctionnalité est ajoutée :
```bash
git add .
git commit -m "feat: ajout de nouveaux sons au labyrinthe"
```

### 2. Publication d'une nouvelle version
Pour créer une "Release" propre sur GitHub :
1.  Va sur l'onglet **Releases** à droite de ton dépôt.
2.  Clique sur **Draft a new release**.
3.  Crée un nouveau tag (ex: `v1.1.0`).
4.  Copie-colle tes notes de version (en suivant le modèle que nous avons vu ensemble).
5.  Clique sur **Publish release**.

---

## 🛡️ Sécurité (Rappel)

* **Fichiers ignorés** : Avant chaque `git push`, vérifie que ton fichier `.gitignore` est bien présent pour éviter d'envoyer tes fichiers système `.DS_Store` ou tes notes privées.
* **Licence** : N'oublie pas que ta licence **CC BY-NC 4.0** interdit à quiconque de copier ton projet pour le revendre.