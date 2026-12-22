# Diagramme de classes

## Modèle métier

Le modèle distingue les utilisateurs, les espaces, les disponibilités et les réservations. Une réservation relie un utilisateur à un espace pour une période précise.

```mermaid
classDiagram
    class Utilisateur {
        +int id
        +string nom
        +string email
        +string role
    }
    class Proprietaire {
        +publierEspace()
        +gererReservations()
    }
    class Espace {
        +int id
        +string titre
        +string type
        +string adresse
        +string description
        +float tarif
        +publier()
        +desactiver()
    }
    class Disponibilite {
        +date dateDebut
        +date dateFin
        +decimal tarif
    }
    class Reservation {
        +int id
        +datetime dateDebut
        +datetime dateFin
        +float montant
        +string statut
        +confirmer()
        +annuler()
    }
    Utilisateur "1" --> "0..*" Reservation : effectue
    Proprietaire "1" --> "0..*" Espace : publie
    Espace "1" --> "0..*" Disponibilite : propose
    Espace "1" --> "0..*" Reservation : reçoit
```

_Figure — Modèle métier cible de WORKORA._

## Responsabilités et règles

- **Utilisateur** recherche les espaces et effectue les réservations.
- **Propriétaire** publie les espaces et gère les tarifs et les disponibilités.
- **Espace** représente un bureau privé, un espace de coworking ou une salle de réunion.
- **Disponibilite** indique les créneaux proposés par l'espace.
- **Reservation** relie un utilisateur à un espace pour une période donnée.

Une réservation ne peut être confirmée que si le créneau est disponible et si les informations obligatoires sont valides.
