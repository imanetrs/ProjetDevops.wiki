# Description du Projet
Objectif : Développer une application web simple de gestion de tutoriels, permettant :

* La création, lecture, mise à jour et suppression (CRUD) de tutoriels.
* Une interface utilisateur responsive avec Thymeleaf.
* Une base de données intégrée (H2/MySQL).

Public cible : Développeurs débutants avec Spring Boot, utilisateurs internes pour des démonstrations.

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
* 1. Créer une branche depuis main.
* 1. Merge Request après revue de code.
* Utilisation de tags pour les versions (ex: v1.0.0).
 