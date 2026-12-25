---
layout: default
title: Rapport
---

# Rapport

#### Table des matières

- [Remerciements](#remerciements)
- [Introduction](#introduction)
- [Contexte du projet](#contexte-du-projet)
- [Cahier des charges](#cahier-des-charges)
- [Méthodologie de travail](#méthodologie-de-travail)
  - [Méthodologie Scrum](#méthodologie-scrum)
  - [Processus 2TUP](#processus-2tup)
  - [Design Thinking](#design-thinking)
- [Planification](#planification)
- [Branche fonctionnelle](#branche-fonctionnelle)
  - [Carte d'empathie](#carte-dempathie)
  - [Définition du problème](#définition-du-problème)
  - [Idéation](#idéation)
  - [Diagramme de cas d'utilisation](#diagramme-de-cas-dutilisation)
- [Branche technique](#branche-technique)
  - [Stack technologique](#stack-technologique)
  - [Architecture logicielle](#architecture-logicielle)
  - [Prototype (fonctionnalités, classes)](#prototype-fonctionnalités-classes)
- [Conception](#conception)
  - [Diagramme de classes](#diagramme-de-classes)
  - [Maquettes](#maquettes)
- [Réalisation](#réalisation)
  - [Interfaces](#interfaces)
- [Conclusion](#conclusion)

## Remerciements

Nous remercions notre encadrant pour ses conseils et son accompagnement tout au long de ce projet. Nous adressons également nos remerciements aux personnes qui ont partagé leurs retours et contribué à la réflexion autour de la plateforme WORKORA.

Enfin, nous remercions les membres de l'équipe pour leur collaboration, leur implication et le travail accompli durant les différentes étapes du projet.

## Introduction

La recherche d'espaces de travail peut être dispersée entre plusieurs canaux. Les utilisateurs doivent souvent comparer les villes, les prix, les équipements et les disponibilités sans disposer d'une vue centralisée.

WORKORA est une plateforme web et mobile qui centralise les bureaux privés, les espaces de coworking et les salles de réunion. Elle permet aux utilisateurs de rechercher, comparer et réserver facilement un espace adapté à leurs besoins, tandis que les propriétaires publient leurs locaux et administrent les réservations.

WORKORA répond à la difficulté de trouver rapidement un espace de travail adapté. Elle centralise les annonces, les équipements, les tarifs et les disponibilités pour faciliter la comparaison et la réservation.

Ce projet vise à concevoir une plateforme web et mobile moderne reliant les utilisateurs, les propriétaires et les administrateurs autour d'un parcours simple et sécurisé.

Ce rapport présente le contexte du projet, les besoins des utilisateurs, la démarche de conception, les fonctionnalités attendues, ainsi que l'architecture et le modèle métier proposés. Il distingue les choix de conception de leur implémentation effective, qui devra être vérifiée dans le code de l'application.

## Contexte du projet

#### Présentation

La recherche d'un espace de travail peut être longue lorsqu'les informations sont dispersées entre plusieurs annonces, horaires, tarifs et critères. Les utilisateurs souhaitent comparer rapidement les bureaux privés, les espaces de coworking et les salles de réunion.

WORKORA est une plateforme web et mobile qui centralise les offres d'espaces de travail. Elle permet aux utilisateurs de rechercher, comparer et réserver un espace, tandis que les propriétaires peuvent publier leurs locaux, gérer leurs disponibilités et administrer les réservations.

#### Problématique

Comment simplifier la recherche et la réservation d'un espace de travail adapté aux besoins, au budget et aux disponibilités de l'utilisateur ?

#### Objectifs

- Centraliser les annonces d'espaces de travail.
- Permettre la recherche et le filtrage selon la ville, le type, la date, la capacité et le prix.
- Afficher les disponibilités et les informations indispensables à la décision.
- Faciliter la réservation, la modification et l'annulation.
- Permettre aux propriétaires de gérer les annonces, les tarifs et les réservations.
- Proposer une expérience responsive sur mobile et ordinateur.

#### Acteurs et périmètre

- **Utilisateur** : recherche un espace, compare les options et effectue une réservation.
- **Propriétaire** : publie un espace, définit ses tarifs et gère les demandes.
- **Administrateur** : supervise les utilisateurs, les annonces et les signalements.

La première version vise un parcours complet de recherche, consultation et réservation. Le paiement avancé et les fonctionnalités sociales peuvent être intégrés ultérieurement.

## Cahier des charges

#### Besoins fonctionnels

### Utilisateur

- Créer un compte, s'authentifier et gérer son profil.
- Rechercher des espaces par ville, adresse, type, date, capacité et prix.
- Comparer les caractéristiques, les tarifs, les équipements et les avis.
- Consulter les disponibilités d'un espace.
- Réserver un bureau privé, un poste de coworking ou une salle de réunion.
- Modifier ou annuler une réservation selon les règles définies.
- Consulter l'historique de ses réservations.

### Propriétaire

- Publier une fiche espace avec photos, description, adresse, tarifs et équipements.
- Gérer plusieurs espaces et leurs catégories.
- Définir les créneaux disponibles, les tarifs et les règles d'annulation.
- Consulter, accepter ou refuser les demandes de réservation.
- Suivre les réservations, les revenus et les périodes occupées.

### Administrateur

- Gérer les comptes utilisateurs et propriétaires.
- Valider ou retirer les annonces publiées.
- Consulter les réservations et les signalements.

#### Règles de gestion

- Une réservation ne peut être créée que sur un créneau disponible.
- Deux réservations validées ne peuvent pas se chevaucher pour le même espace.
- Le propriétaire peut définir des tarifs journaliers ou horaires.
- Une réservation peut être en attente, confirmée, annulée ou terminée.
- Une annulation peut dépendre du délai prévu dans les règles de l'annonce.
- Les opérations de gestion des espaces sont réservées à leur propriétaire ou à un administrateur autorisé.
- Les champs obligatoires doivent être validés avant la publication d'une annonce.

#### Exigences non fonctionnelles

- Interface responsive adaptée aux téléphones, tablettes et ordinateurs.
- Recherche rapide, formulaires clairs et messages d'erreur compréhensibles.
- Authentification sécurisée et protection des données personnelles.
- Accès aux fonctions réservées protégé par des rôles.
- Historique et traçabilité des réservations.
- Navigation accessible au clavier et contenus lisibles.

#### Hors périmètre de la première version

Le paiement en ligne avancé, la messagerie instantanée, les recommandations par intelligence artificielle, les programmes de fidélité et les statistiques multicritères ne sont pas indispensables au socle initial.

## Méthodologie de travail

Le travail est organisé de façon itérative afin de passer progressivement de l'analyse des besoins à la conception, puis à la réalisation et à la vérification de WORKORA.

#### Approche adoptée

- **Design Thinking** pour comprendre les utilisateurs et les propriétaires.
- **2TUP** pour séparer l'étude fonctionnelle des choix techniques.
- **Scrum** pour prioriser les tâches et livrer des incréments vérifiables.

#### Déroulement

1. Identifier les besoins des utilisateurs et propriétaires.
2. Décrire les cas d'utilisation et les règles de disponibilité.
3. Élaborer le modèle métier, l'architecture et les maquettes.
4. Réaliser la recherche, les fiches et les réservations.
5. Vérifier les droits, les chevauchements et les parcours mobiles.

### Méthodologie Scrum

Scrum organise le travail en itérations courtes et permet de livrer progressivement les fonctions prioritaires de WORKORA.

##### Incrément 1 — Recherche et catalogue

- Définir les entités Utilisateur, Espace, Disponibilité et Réservation.
- Réaliser la recherche multicritère et les filtres.
- Préparer l'authentification et les rôles.

##### Incrément 2 — Réservation

- Consulter les fiches détaillées.
- Vérifier les disponibilités et créer une réservation.
- Permettre la modification et l'annulation.

##### Incrément 3 — Gestion propriétaire

- Publier et modifier un espace.
- Gérer les tarifs et créneaux.
- Confirmer, refuser ou annuler une réservation.

Ces incréments constituent une proposition de planification et peuvent être ajustés selon les retours.

### Processus 2TUP

La méthode **2TUP** (*Two Tracks Unified Process*) est une démarche itérative qui sépare l'étude des besoins métier de l'étude technique puis converge vers la conception.

##### Branche fonctionnelle

Elle décrit la recherche d'espaces, la consultation des détails, la réservation, la gestion des annonces et le traitement des demandes.

##### Branche technique

Elle étudie Laravel, MySQL, les rôles, les validations, l'architecture logicielle et la sécurité des données.

##### Convergence

Les deux branches se rejoignent dans les modèles, les contrôleurs, les vues et les tests de la plateforme WORKORA.

_Figure : Processus 2TUP appliqué à WORKORA._

### Design Thinking

Pour ce projet, le Design Thinking aide à comprendre les besoins des utilisateurs et des propriétaires avant de définir les écrans et les parcours de WORKORA. Les profils décrits dans la carte d'empathie restent des hypothèses à valider auprès d'utilisateurs réels.

La démarche vise à identifier les difficultés de recherche, comparer les critères de décision, proposer des solutions simples et tester les parcours de réservation sur mobile et ordinateur.

##### Design thinking

Le Design Thinking est une approche de résolution de problèmes centrée sur l’humain. Elle vise à comprendre en profondeur les besoins réels des utilisateurs afin de concevoir des solutions innovantes, utiles et adaptées. Cette méthode est largement utilisée dans les domaines du design, de la technologie, de l’éducation et de l’innovation pour répondre à des problématiques complexes.

<div align="center">
  <img src="Design Thinking/design_thinking.jpg" alt="Méthodologie Design Thinking" width="700" />
</div>

*Figure : Méthodologie Design Thinking*

Le Design Thinking est particulièrement utilisé pour :

- Encourager la créativité et l’innovation dans la conception de solutions ;
- Proposer des réponses réellement adaptées aux besoins des utilisateurs ;
- Favoriser la collaboration entre différentes équipes de travail ;
- Résoudre des problèmes complexes ou mal définis de manière structurée.

##### Les étapes du Design Thinking

Le processus du Design Thinking se compose de plusieurs étapes essentielles :

- **Empathie (Empathize)** : cette étape consiste à comprendre l’utilisateur en l’observant, en l’interrogeant et en analysant son comportement. L’objectif est d’identifier ses besoins, ses attentes et ses difficultés réelles.
- **Définition du problème (Define)** : elle permet de regrouper les informations collectées afin de formuler un problème clair et centré sur l’utilisateur, souvent exprimé sous forme de question comme : « Comment pourrions-nous améliorer… ? »
- **Idéation (Ideate)** : cette phase consiste à générer un maximum d’idées possibles sans jugement, en utilisant des techniques comme le brainstorming ou le mind mapping afin de stimuler la créativité.
- **Prototype** : elle consiste à créer une version simplifiée de la solution proposée (maquette, interface ou modèle) afin de tester rapidement les idées.
- **Test** : cette dernière étape permet de tester le prototype auprès des utilisateurs, de recueillir leurs retours et d’améliorer la solution en fonction des résultats obtenus.

Le Design Thinking est donc une méthode structurée et flexible qui permet de transformer une idée en solution concrète en mettant toujours l’utilisateur au centre du processus.

## Planification

| Lot | Objectif | Résultat attendu |
|---|---|---|
| Recherche | Rechercher et filtrer les espaces | Catalogue pertinent et comparatif |
| Réservation | Vérifier les disponibilités et confirmer | Créneau réservé sans chevauchement |
| Gestion propriétaire | Publier les espaces et suivre les demandes | Annonces et réservations administrables |
| Comptes | Gérer les rôles et droits | Accès sécurisé selon le profil |
| Qualité | Tester les parcours prioritaires | Validation des règles métier |

La première version priorise la recherche, la consultation des disponibilités et la réservation. Les fonctions avancées sont ajoutées après validation du socle.

## Branche fonctionnelle

La branche fonctionnelle décrit les besoins métier indépendamment des choix d'implémentation. WORKORA distingue l'utilisateur qui recherche et réserve un espace, le propriétaire qui publie ses locaux et l'administrateur qui supervise la plateforme.

Les objets principaux sont l'espace, la disponibilité, la réservation et le tarif. Les statuts permettent de suivre les réservations en attente, confirmées, annulées ou terminées.

Le parcours principal consiste à rechercher un espace, consulter ses détails, choisir un créneau disponible et confirmer la réservation. Le propriétaire publie une annonce, définit les disponibilités et traite les demandes.

### Carte d'empathie

##### Profil de l'utilisateur

L'utilisateur recherche généralement un espace depuis son téléphone ou son ordinateur.

- **Pense** : « Je veux trouver rapidement un espace adapté au lieu, au budget et au temps disponible. »
- **Voit** : des annonces aux informations, tarifs et disponibilités parfois dispersées.
- **Dit** : il souhaite comparer facilement les équipements, les prix et les créneaux.
- **Fait** : recherche, filtre, consulte une fiche et réserve un créneau.
- **Besoin principal** : une recherche fiable, claire et rapide.

##### Profil du propriétaire

Le propriétaire publie plusieurs espaces et doit gérer les demandes sans conflit de calendrier.

- **Pense** : « Je dois suivre les réservations et éviter les chevauchements. »
- **Voit** : plusieurs annonces, horaires, tarifs et demandes à organiser.
- **Dit** : il souhaite publier ses espaces, confirmer les réservations et consulter les revenus.
- **Fait** : met à jour les disponibilités, accepte ou annule une demande.
- **Besoin principal** : un tableau de bord simple et une gestion centralisée.

### Définition du problème

Après l'analyse des besoins des utilisateurs et des propriétaires, la recherche d'espaces de travail reste difficile lorsque les annonces, les équipements, les tarifs et les disponibilités ne sont pas centralisés.

Du côté de l'utilisateur, le problème consiste à comparer rapidement les options pertinentes et à réserver un créneau disponible. Du côté du propriétaire, le problème consiste à publier les espaces, maintenir les disponibilités et suivre les réservations sans chevauchement.

**Comment pourrions-nous simplifier la recherche et la réservation d'espaces de travail tout en permettant aux propriétaires de gérer efficacement leurs annonces, leurs tarifs et leurs réservations ?**

La solution doit concilier une gestion fiable des créneaux pour le propriétaire et une expérience simple, lisible et accessible pour l'utilisateur.

### Idéation

À partir des besoins identifiés pendant l'empathie, plusieurs pistes ont été proposées pour concevoir une plateforme utile aux utilisateurs comme aux propriétaires.

##### Besoins de l'utilisateur

- Une page d'accueil avec recherche par ville, adresse, type, date et prix.
- Une liste d'espaces avec filtres et comparaison des critères.
- Une fiche espace détaillée avec photos, équipements, localisation et tarifs.
- Un parcours de réservation avec sélection de créneau et récapitulatif.
- Une section pour consulter et annuler les réservations.

##### Besoins du propriétaire

- Un tableau de bord présentant les espaces et les réservations.
- Des formulaires pour publier ou modifier une annonce.
- La gestion des tarifs, équipements et disponibilités.
- Les actions pour confirmer, refuser ou annuler une réservation.
- Un suivi des périodes occupées et des revenus.

##### Pistes retenues

- Recherche multicritère.
- Fiche espace complète.
- Réservation avec contrôle de disponibilité.
- Gestion centralisée par le propriétaire.
- Comptes protégés par des rôles.

### Diagramme de cas d'utilisation

##### Acteurs

- **Utilisateur** : recherche, compare, consulte et réserve un espace.
- **Propriétaire** : publie les espaces, définit les tarifs et traite les réservations.
- **Administrateur** : supervise les comptes, les annonces et les signalements.

##### Cas principaux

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

## Branche technique

La branche technique étudie les technologies, l'architecture et les contraintes nécessaires à la réalisation de WORKORA.

- **Laravel** : gestion des routes, contrôleurs, vues, validation et relations métier.
- **Blade** : génération des interfaces web responsive.
- **Tailwind CSS** : mise en page et composants visuels.
- **Alpine.js** : interactions simples côté navigateur.
- **MySQL** : stockage des utilisateurs, espaces, disponibilités et réservations.
- **Spatie Laravel Permission** : gestion des rôles utilisateur, propriétaire et administrateur.
- **PHPUnit** : tests des règles métier et des parcours principaux.

Les contraintes prioritaires sont la protection des comptes, la validation des créneaux, la prévention des chevauchements et la sécurité des données personnelles.

### Stack technologique

La branche technique étudie les technologies, l'architecture et les contraintes nécessaires à la réalisation de WORKORA.

- **Laravel** : gestion des routes, contrôleurs, vues, validation et relations métier.
- **Blade** : génération des interfaces web responsive.
- **Tailwind CSS** : mise en page et composants visuels.
- **Alpine.js** : interactions simples côté navigateur.
- **MySQL** : stockage des utilisateurs, espaces, disponibilités et réservations.
- **Spatie Laravel Permission** : gestion des rôles utilisateur, propriétaire et administrateur.
- **PHPUnit** : tests des règles métier et des parcours principaux.

Les contraintes prioritaires sont la protection des comptes, la validation des créneaux, la prévention des chevauchements et la sécurité des données personnelles.

### Architecture logicielle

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

##### Responsabilités

- **Présentation** : recherche, fiches espaces, réservation et tableaux de bord.
- **Contrôleurs** : validation des entrées, authentification et autorisations.
- **Services métier** : disponibilité, prix, statuts et prévention des chevauchements.
- **Persistance** : MySQL pour les comptes, annonces, créneaux et réservations.

### Prototype (fonctionnalités, classes)

#### Prototype fonctionnel

| Priorité | Fonction | Description |
|---|---|---|
| Essentielle | Rechercher | Filtrer les espaces par ville, type, date, capacité et prix |
| Essentielle | Consulter | Afficher les équipements, tarifs, photos et disponibilités |
| Essentielle | Réserver | Vérifier un créneau et créer une réservation |
| Essentielle | Gérer ses réservations | Consulter, modifier ou annuler |
| Essentielle | Publier un espace | Créer une annonce avec photos, description et tarif |
| Essentielle | Gérer les créneaux | Définir les horaires disponibles |
| Essentielle | Traiter une demande | Confirmer, refuser ou annuler une réservation |
| Suivante | Comparer | Afficher plusieurs offres dans une vue comparative |
| Suivante | Évaluer | Ajouter des avis après une réservation |

##### Entités principales

- **Utilisateur** : compte, profil et réservations.
- **Propriétaire** : compte associé aux espaces publiés.
- **Espace** : informations, localisation, tarifs et équipements.
- **Disponibilité** : créneaux proposés.
- **Réservation** : lien entre utilisateur, espace et période.

## Conception

La conception s'appuie sur les entités Utilisateur, Propriétaire, Espace, Disponibilité et Réservation. Un propriétaire peut publier plusieurs espaces et chaque espace peut recevoir plusieurs réservations.

Les écrans distinguent l'espace utilisateur, l'espace propriétaire et les fonctions d'administration. Les formulaires contrôlent les champs requis et les règles métier empêchent tout chevauchement de réservation sur un même créneau.

### Diagramme de classes

##### Modèle métier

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

##### Responsabilités et règles

- **Utilisateur** recherche les espaces et effectue les réservations.
- **Propriétaire** publie les espaces et gère les tarifs et les disponibilités.
- **Espace** représente un bureau privé, un espace de coworking ou une salle de réunion.
- **Disponibilite** indique les créneaux proposés par l'espace.
- **Reservation** relie un utilisateur à un espace pour une période donnée.

Une réservation ne peut être confirmée que si le créneau est disponible et si les informations obligatoires sont valides.

### Maquettes

Les maquettes présentent les principaux parcours de WORKORA :

- **Accueil et recherche** : ville, adresse, type d'espace, date, capacité et prix.
- **Résultats** : cartes avec photos, équipements, localisation, tarifs et disponibilité.
- **Fiche espace** : description, avis, équipements, calendrier et bouton de réservation.
- **Réservation** : créneau sélectionné, récapitulatif, montant et confirmation.
- **Tableau de bord utilisateur** : réservations à venir, passées et annulées.
- **Tableau de bord propriétaire** : annonces, calendrier, demandes et statuts.

Les contenus affichés sont illustratifs et les écrans doivent rester responsive.

## Réalisation

La réalisation doit suivre quatre étapes :

1. Mettre en place l'authentification, les rôles et la structure Laravel.
2. Réaliser les espaces, les disponibilités, les équipements et les catégories.
3. Construire la recherche, les filtres, les fiches et le parcours de réservation.
4. Ajouter le tableau de bord propriétaire et les actions sur les réservations.

Les fonctions sont vérifiées par des tests et des parcours sur mobile et ordinateur.

### Interfaces

L'interface utilisateur présente la recherche, les filtres, les résultats et les fiches détaillées des espaces. Chaque fiche affiche les photos, équipements, localisation, tarifs et disponibilités.

Le parcours de réservation permet de choisir une date, une heure ou une durée, puis de vérifier le montant et de confirmer.

L'interface propriétaire propose un tableau de bord avec les annonces, les créneaux, les réservations et leurs statuts. Les formulaires distinguent les informations publiques, les paramètres tarifaires et les règles d'annulation.

## Conclusion

Ce rapport a défini les bases de WORKORA : les profils des utilisateurs et propriétaires, la recherche multicritère, les disponibilités, les réservations et la gestion des annonces.

Les diagrammes et l'architecture proposés constituent un cadre pour réaliser une première version centrée sur la découverte des espaces, la sécurité des créneaux et le suivi des réservations. Les tests réalisés ultérieurement devront confirmer la cohérence entre les besoins, les interfaces et les règles métier.
