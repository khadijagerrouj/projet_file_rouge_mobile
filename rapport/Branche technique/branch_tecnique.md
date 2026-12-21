# Branche technique

La branche technique étudie les technologies, l'architecture et les contraintes nécessaires à la réalisation de l'application de gestion de podcasts. Elle accompagne la branche fonctionnelle sans confondre les choix techniques avec les besoins utilisateurs.

## Choix technologiques

Plusieurs technologies sont proposées pour construire une application maintenable, sécurisée et adaptée aux écrans mobiles et ordinateurs.

### Technologies backend

- **PHP et Laravel** : développement des règles métier, des contrôleurs, des routes, de l'authentification et de l'accès aux données selon une architecture MVC.
- **Spatie Laravel Permission** : gestion des rôles et des autorisations du gestionnaire.
- **NativePHP** : piste possible pour empaqueter l'application Laravel comme application mobile Android ou iOS.

### Technologies frontend

- **Blade** : moteur de rendu HTML utilisé pour les vues d'administration et le catalogue public.
- **Tailwind CSS** : création d'une interface responsive adaptée aux écrans mobiles et ordinateurs.
- **Alpine.js** : gestion légère des interactions côté navigateur.
- **Vite** : compilation et optimisation des ressources frontend.

### Base de données

- **MySQL** : stockage des comptes, podcasts, catégories, épisodes et métadonnées de publication.
- Les ressources audio restent référencées par une URL ou une clé de stockage afin de ne pas mélanger les métadonnées avec les fichiers volumineux.

### Outils de documentation

- **Mermaid** : représentation des cas d'utilisation, du modèle métier et de l'architecture.
- **Git et GitHub** : suivi des versions et collaboration.
- **PHPUnit** : vérification automatisée des comportements essentiels.
- **Markdown** : rédaction structurée du rapport et de la documentation du projet.