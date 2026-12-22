# Diagramme de cas d'utilisation

## Acteurs

- **Utilisateur** : recherche, compare, consulte et réserve un espace.
- **Propriétaire** : publie les espaces, définit les tarifs et traite les réservations.
- **Administrateur** : supervise les comptes, les annonces et les signalements.

## Cas principaux

- L'utilisateur authentifié recherche un espace selon plusieurs critères.
- L'utilisateur consulte les disponibilités et crée une réservation.
- L'utilisateur peut modifier ou annuler une réservation selon les règles.
- Le propriétaire publie ou met à jour une fiche espace.
- Le propriétaire définit les créneaux disponibles et les tarifs.
- Le propriétaire confirme, refuse ou annule une demande.
- L'administrateur valide ou retire une annonce.

```mermaid
usecaseDiagram
  actor Utilisateur
  actor Proprietaire
  actor Administrateur
  rectangle WORKORA {
    Utilisateur --> (Rechercher un espace)
    Utilisateur --> (Comparer les offres)
    Utilisateur --> (Réserver un espace)
    Utilisateur --> (Gérer ses réservations)
    Proprietaire --> (Publier un espace)
    Proprietaire --> (Gérer les disponibilités)
    Proprietaire --> (Gérer les réservations)
    Administrateur --> (Valider les annonces)
    Administrateur --> (Gérer les utilisateurs)
  }
```

_Figure — Cas d'utilisation cible de WORKORA._
