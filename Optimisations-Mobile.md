# 📱 Optimisations pour iPhone & Android

Pour garantir une expérience de jeu fluide sans l'interférence du navigateur :

* **Touch-Action** : `touch-action: none` est appliqué pour bloquer le scroll natif pendant le jeu.
* **Prévention du Zoom** : Un script intercepte le `touchstart` pour empêcher le zoom automatique lors de clics rapides sur les flèches.
* **Interface Adaptative** : Les contrôles tactiles ne s'affichent que si un écran tactile est détecté.