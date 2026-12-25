# Architecture logicielle

Pour WORKORA, les modèles représentent les utilisateurs, les espaces, les disponibilités et les réservations. Les contrôleurs appliquent les règles de validation et les services gèrent les tarifs et les créneaux. Les vues présentent la recherche, les fiches, les réservations et les tableaux de bord.

```mermaid
flowchart LR
    Utilisateur[Utilisateur]
    Proprietaire[Propriétaire]
    Admin[Administrateur]
    App[Application web ou mobile]
    Controller[Contrôleurs Laravel]
    Service[Services métier]
    DB[(MySQL)]

    Utilisateur --> App
    Proprietaire --> App
    Admin --> App
    App --> Controller
    Controller --> Service
    Service --> DB
    DB --> App
```

_Figure — Architecture cible de WORKORA._

## Responsabilités

- **Présentation** : recherche, fiches espaces, réservation et tableaux de bord.
- **Contrôleurs** : validation des entrées, authentification et autorisations.
- **Services métier** : disponibilité, prix, statuts et prévention des chevauchements.
- **Persistance** : MySQL pour les comptes, annonces, créneaux et réservations.
