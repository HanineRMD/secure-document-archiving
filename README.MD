# DocumentSafe : Application de Bureau pour la Gestion de Documents

### Objectif du projet

Le but de ce projet est de construire une solution complète et sécurisée pour la gestion de documents en mode hors-ligne. C'est un projet ambitieux qui combine des technologies backend (Java/Spring) et frontend (Angular) pour créer une application de bureau performante avec Electron.

---

### État actuel du projet : EN COURS

Plusieurs fonctionnalités de base sont implémentées, mais le projet n'est pas encore terminé.

---

## 🛠️ Technologies que j'ai utilisées

*   **Pour le Backend :** J'ai choisi **Java** et **Spring Boot** pour leur robustesse et leur écosystème mature.
*   **Pour le Frontend :** **Angular** pour créer une interface utilisateur dynamique, packagée avec **Electron** pour la transformer en application de bureau.
*   **Pour la Base de données :** **SQLite** pour garantir que toutes les données restent sur la machine de l'utilisateur.

---

## ✨ Fonctionnalités Implémentées et Prévues

*   ✅ **Chiffrement des fichiers :** Le cœur de l'application, utilisant les algorithmes AES/RSA pour la sécurité.
*   ✅ **Recherche interne :** Un moteur de recherche pour naviguer dans les documents stockés.
*   ⏳ **Gestion multi-profils :** L'architecture est en place mais la fonctionnalité est en cours de développement.
*   📝 **Éditeur de texte riche :** Prévu pour une future version.
*   🔄 **Synchronisation WebSocket :** Prévue pour une future version.

---

## 🔐 Principes de Sécurité

*   **Confidentialité totale :** Les documents ne quittent **jamais** l'ordinateur de l'utilisateur.
*   **Isolation :** Chaque profil utilisateur sera isolé localement pour éviter les fuites de données (à finaliser).
*   **Authentification locale :** Un système de connexion local sera ajouté.