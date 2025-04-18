# Description du Projet
Objectif : Développer une application web simple de gestion de tutoriels, permettant :
* La création, lecture, mise à jour et suppression (CRUD) de tutoriels.
* Une interface utilisateur responsive avec Thymeleaf.
* Une base de données intégrée (H2/MySQL).
Public cible : Développeurs débutants avec Spring Boot, utilisateurs internes pour des démonstrations.

# Acteurs et Rôles
1. Administrateur
* Gère les tutoriels (CRUD : création, lecture, mise à jour, suppression).
* Accède à l’interface d’administration (backoffice).
* Peut modifier/supprimer n’importe quel tutoriel.
* Gère les droits d’accès (si l’application évolue vers un système d’authentification).
2. Utilisateur (visiteur ou utilisateur standard)
* Consulte la liste des tutoriels disponibles.
* Effectue des recherches par mot-clé.
* Peut visualiser les détails d’un tutoriel (titre, description, statut).
* Optionnel : Peut soumettre des commentaires (si cette fonctionnalité est ajoutée).
3. Développeur
* Met à jour le code source de l’application.
* Gère les branches Git (merges, résolution de conflits).
* Déploie les nouvelles versions en production.
* Documente les évolutions techniques.
4. Testeur (si l’équipe est dédiée)
* Vérifie que les fonctionnalités (FR) et les performances (NF) respectent le cahier des charges.
* Signale les bugs via un outil comme Jira ou GitHub Issues.

# Exigences Fonctionnelles

Fonctionnalités principales
* FR1 : Affichage d’une liste de tutoriels (titre, description, statut).
* FR2 : Formulaire d’ajout/modification d’un tutoriel.
* FR3 : Suppression d’un tutoriel avec confirmation.
* FR4 : Recherche de tutoriels par mot-clé.

Fonctionnalités secondaires
* FR5 : Pagination des résultats.
* FR6 : Export des données en CSV (optionnel).

# Exigences Non Fonctionnelles

* NF1 : Temps de réponse < 2s pour les requêtes.
* NF2 : Compatibilité avec les navigateurs modernes (Chrome, Firefox).
* NF3 : Sécurité basique (protection contre les injections SQL).
* NF4 : Documentation technique en anglais.

# Gestion de Code Source

Workflow Git
* Branche principale : main (version stable).
* Branches de développement : feature/[nom] (ex: feature/crud-tutorials).
* Procédure :
Créer une branche depuis main.
Merge Request après revue de code.
* Utilisation de tags pour les versions (ex: v1.0.0).

Outils
* Backend : Spring Boot 3, Java 17.
* Frontend : Thymeleaf, Bootstrap.
* Base de données : H2 (développement), MySQL (production).


 