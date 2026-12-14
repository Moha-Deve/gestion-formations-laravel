# Application Web Full Stack : Gestion des Formations

Application monolithique réalisée avec **Laravel**, **Blade**, **Bootstrap 5** et **MySQL**.

## Architecture
- **Front-End :** Vues Blade (`layouts/app.blade.php` et `formations/*.blade.php`) stylisées avec Bootstrap 5 (CDN).
- **Back-End :** Contrôleur ressource `FormationController`, modèle Eloquent `Formation` et validation côté serveur.
- **Base de données :** MySQL (`gestion_formations`), table `formations` générée via les migrations Laravel.

## Fonctionnalités réalisées
- Ajout, consultation des détails, modification et suppression (CRUD complet) des formations.
- Validation des données saisies avec affichage des messages d'erreur.
- Recherche partielle par nom de formation.
- Pagination stylisée avec Bootstrap 5.

## Installation locale
1. Cloner le dépôt : `git clone <URL_DU_DEPOT>`
2. Installer les dépendances : `composer install`
3. Copier `.env.example` en `.env`, configurer `DB_DATABASE=gestion_formations`, puis exécuter `php artisan key:generate`
4. Lancer les migrations : `php artisan migrate`
5. Démarrer le serveur : `php artisan serve`