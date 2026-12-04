# Kouakou_Koffi_Elie

## Description

**Liste de tâches** est une application web de suivi de tâches utilisable directement dans un navigateur. Elle a été demandée par un client à une jeune entreprise numérique de Yamoussoukro et livrée en première version dans un délai d'une heure.

Le projet est réalisé en **HTML, CSS et JavaScript**, sans bibliothèque externe. Le code est hébergé sur GitHub et suit un workflow collaboratif : une branche par rôle, une Pull Request par branche, et aucun commit direct sur `main`.

Fonctionnalités :
- **Ajout** d'une tâche via le bouton *Ajouter* (un champ vide est ignoré)
- **Barrage** d'une tâche par un clic (un second clic l'annule)
- **Compteur** du nombre de tâches restantes, mis à jour à chaque action

## Rôles

| Rôle | Branche | Fichier | Responsabilité |
|---|---|---|---|
| **M1 · HTML** | `feature-html` | `index.html` | Écrire la structure de la page : titre, champ de saisie, bouton *Ajouter*, liste des tâches et compteur. |
| **M2 · CSS** | `feature-css` | `style.css` | Mettre en forme la page : mise en page, couleurs, bouton, liste et style des tâches terminées (texte barré et grisé). |
| **M3 · JavaScript** | `feature-js` | `script.js` | Implémenter le comportement : ajout d'une tâche, clic pour la barrer, mise à jour du compteur. |
| **M4 · Intégration** | `feature-readme` | `README.md` | Créer le dépôt, rédiger le README, relire les Pull Requests, les fusionner dans l'ordre HTML, CSS, JS, puis mettre à jour `main` et vérifier l'application. |