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

Nous remercions notre encadrant pour ses conseils et son accompagnement tout au long de ce projet. Nous adressons également nos remerciements aux personnes qui ont partagé leurs retours et contribué à la réflexion autour de l'application de gestion de podcasts.

Enfin, nous remercions les membres de l'équipe pour leur collaboration, leur implication et le travail accompli durant les différentes étapes du projet.

## Introduction

La diffusion de podcasts s'est développée et les auditeurs disposent aujourd'hui d'un grand nombre d'émissions et d'épisodes. Pour les créateurs ou les responsables de contenu, organiser ces ressources, maintenir des informations cohérentes et rendre les épisodes faciles à retrouver représente un défi concret.

Ce projet porte sur la conception d'une application de gestion de podcasts. Elle vise à centraliser les podcasts et leurs épisodes, à gérer leurs informations de publication et à offrir aux auditeurs un moyen simple de parcourir le catalogue et d'écouter les contenus disponibles.

Ce rapport présente le contexte du projet, les besoins des utilisateurs, la démarche de conception, les fonctionnalités attendues, ainsi que l'architecture et le modèle métier proposés. Il distingue les choix de conception de leur implémentation effective, qui devra être vérifiée dans le code de l'application.

## Contexte du projet

#### Présentation

Les créateurs de podcasts doivent organiser leurs émissions et leurs épisodes, conserver des informations fiables sur chaque contenu et préparer leur publication. Lorsque les descriptions, les dates et les liens audio sont dispersés, la mise à jour du catalogue et la recherche d'un épisode deviennent plus difficiles.

Le projet consiste à concevoir une application de gestion de podcasts. Un gestionnaire y administre les podcasts et leurs épisodes, tandis que les auditeurs peuvent découvrir les contenus publiés et lancer leur lecture.

#### Problématique

Comment centraliser et organiser les podcasts et leurs épisodes afin de simplifier leur gestion éditoriale et de permettre aux auditeurs de retrouver rapidement un contenu ?

#### Objectifs

- Centraliser les informations des podcasts et des épisodes.
- Classer les podcasts par catégorie et faciliter leur recherche.
- Gérer les métadonnées d'un épisode, notamment son titre, sa description, sa date et sa ressource audio.
- Distinguer les contenus en préparation des contenus publiés.
- Proposer aux auditeurs un catalogue lisible et un accès direct à la lecture des épisodes publiés.
- Protéger les opérations de gestion par une authentification et des droits adaptés.

#### Acteurs et périmètre

- **Gestionnaire ou créateur** : crée et met à jour les podcasts, organise les épisodes et contrôle leur publication.
- **Auditeur** : parcourt le catalogue, recherche un podcast et écoute un épisode publié.

Le périmètre présenté dans ce rapport décrit la conception cible. Les technologies évoquées dans les notes du dossier sont des choix de référence à confirmer avec le code source de l'application ; aucune fonctionnalité n'est présentée comme livrée sans cette vérification.

## Cahier des charges

#### Besoins fonctionnels

### Gestionnaire

- S'authentifier avant d'accéder aux fonctions d'administration.
- Créer, consulter, modifier et archiver une fiche podcast.
- Créer et gérer les épisodes associés à un podcast.
- Renseigner le titre, la description, la date de publication, la durée et l'adresse de la ressource audio d'un épisode.
- Associer une catégorie à un podcast.
- Enregistrer un épisode comme brouillon, puis le publier ou le dépublier.
- Consulter la liste des contenus et leur état de publication.

### Auditeur

- Parcourir les podcasts publiés et consulter leur description.
- Rechercher un podcast par son titre et filtrer le catalogue par catégorie.
- Consulter la liste des épisodes d'un podcast.
- Lancer la lecture d'un épisode publié et accéder aux informations qui lui sont associées.

#### Règles de gestion

- Un podcast peut contenir plusieurs épisodes ; un épisode appartient à un seul podcast.
- Un podcast appartient à une catégorie, laquelle peut regrouper plusieurs podcasts.
- Un brouillon n'apparaît pas dans le catalogue public.
- Un épisode ne peut être publié que si ses informations obligatoires et sa ressource audio sont valides.
- Les opérations de création, de modification et de suppression sont réservées au gestionnaire autorisé.
- La suppression définitive d'un podcast ayant des épisodes doit être contrôlée ; l'archivage est préférable afin de préserver l'historique.

#### Exigences non fonctionnelles

- L'interface doit être utilisable sur téléphone et ordinateur.
- Les formulaires doivent valider les données et afficher des messages d'erreur compréhensibles.
- Les accès aux fonctions d'administration doivent être protégés.
- Les métadonnées audio doivent être séparées du stockage des fichiers volumineux ; le système conserve une URL ou une référence vers la ressource.
- Les pages de catalogue doivent rester lisibles et permettre une navigation accessible au clavier.

#### Hors périmètre de la première version

La monétisation, la transcription automatique, les recommandations personnalisées, les statistiques avancées et la diffusion en direct ne sont pas incluses dans le périmètre initial.

## Méthodologie de travail

#### Approche adoptée

Le travail est organisé de façon itérative afin de passer progressivement de l'analyse des besoins à la conception, puis à la réalisation et à la vérification de l'application de gestion de podcasts. Le Design Thinking aide à cadrer les usages, 2TUP structure l'analyse fonctionnelle et technique, et Scrum permet de prioriser les tâches en incréments.

La démarche s'appuie sur trois compléments :

- **Design Thinking** pour comprendre les besoins du gestionnaire et des auditeurs avant de concevoir les écrans.
- **2TUP** pour séparer l'étude fonctionnelle du choix et de la conception des solutions techniques.
- **Scrum**, utilisé comme cadre de travail itératif : les tâches sont priorisées, réalisées par étapes et réévaluées à partir des résultats obtenus.

#### Déroulement du travail

1. Identifier les besoins du gestionnaire et des auditeurs et fixer le périmètre initial.
2. Décrire les cas d'utilisation et les règles concernant les podcasts, les épisodes, les catégories et la publication.
3. Élaborer le modèle métier, l'architecture cible et les maquettes des principaux écrans.
4. Réaliser les fonctions prioritaires : administration du catalogue, gestion des épisodes, recherche et lecture.
5. Vérifier les parcours, corriger les défauts et ajuster les priorités à partir des retours.

#### Organisation des tâches

Les besoins sont regroupés dans un backlog et ordonnés selon leur importance pour l'utilisation quotidienne. Une étape de travail comprend la sélection des tâches, leur réalisation, une vérification fonctionnelle et une courte revue des difficultés rencontrées. La durée des itérations et la répartition des rôles sont fixées par l'équipe selon le calendrier du projet.

#### Vérification

Les scénarios essentiels vérifient notamment qu'un brouillon n'est pas visible publiquement, qu'un épisode incomplet ne peut pas être publié et qu'un auditeur peut lancer un épisode publié.

### Méthodologie Scrum

#### Méthode de travail

##### La méthode SCRUM

Scrum organise le travail en itérations courtes et permet de livrer les fonctions prioritaires progressivement. Pour le projet de gestion de podcasts, le backlog regroupe les besoins du gestionnaire et des auditeurs. La durée des sprints et les responsabilités de l'équipe sont à fixer selon le calendrier réel du projet.

![Figure 3 : La méthode SCRUM](Méthodologie Scrum/scrum.png)

*Figure 3 : La méthode SCRUM*

**Principe Scrum :**

- **Transparence** : visibilité complète sur les tâches, les objectifs et l'avancement du projet pour toute l'équipe.
- **Inspection** : évaluation régulière à la fin de chaque sprint afin d'identifier les erreurs, les blocages et les axes d'amélioration.
- **Adaptation** : ajustement du plan de travail en fonction des retours et des résultats obtenus lors des sprints.

**Incrément 1 — Catalogue et administration :**

- Définir les entités Podcast, Épisode et Catégorie.
- Réaliser les opérations d'administration du catalogue et les règles de validation.
- Préparer l'authentification du gestionnaire.

**Incrément 2 — Découverte et lecture :**

- Afficher les podcasts et épisodes publiés.
- Ajouter la recherche et le filtrage par catégorie.
- Permettre l'accès à la ressource audio d'un épisode publié.
- Vérifier les parcours sur téléphone et ordinateur.

Ces incréments constituent une proposition de planification et ne prétendent pas décrire des sprints déjà réalisés.

### Processus 2TUP

##### 2.3 2TUP

###### Définition

La méthode **2TUP** (*Two Tracks Unified Process*) est une démarche itérative qui sépare l'analyse des besoins métier de l'étude des solutions techniques, puis réunit les deux branches dans la conception et la réalisation.

Sa particularité repose sur une architecture en « Y » qui sépare
distinctement deux axes de réflexion :

- **la branche fonctionnelle**, consacrée à la compréhension des utilisateurs,
  des processus et des besoins métier ;
- **la branche technique**, consacrée à l'étude des contraintes techniques,
  à la conception de l'architecture et au choix des technologies.

Pour ce projet, la branche fonctionnelle définit la gestion des podcasts et épisodes, la recherche dans le catalogue et la publication des contenus. La branche technique étudie l'architecture mobile, le modèle des données, la protection des accès et le stockage des ressources audio.

Ces deux branches progressent en parallèle, puis se rejoignent dans une phase
de réalisation. Cette organisation permet de limiter les risques, de vérifier
la cohérence entre les besoins métier et la solution technique, et de faire
évoluer progressivement le produit.

###### Schéma

Le schéma associé au dossier illustre le principe de convergence des deux branches vers la réalisation.

![schema](Processus 2TUP/images.jpg)

**Figure : Processus 2TUP appliqué à l'application de gestion de podcasts.**

La branche fonctionnelle part de la capture des besoins et aboutit à
l'analyse fonctionnelle. En parallèle, la branche technique part des besoins
techniques et aboutit à la définition de l'architecture et des technologies.
La convergence des deux branches déclenche la phase de réalisation, qui
comprend la conception, le codage, les tests, la recette et le déploiement.

###### Conclusion

La méthode 2TUP fournit un cadre structuré pour la conception de l'application de gestion de podcasts. La séparation entre les branches
fonctionnelle et technique facilite la compréhension des besoins et permet de
prendre les décisions techniques au moment approprié.

En réunissant ces deux branches dans une phase de réalisation progressive,
la méthode favorise la maîtrise des risques, l'amélioration continue et
l'alignement du produit final sur les besoins du gestionnaire et des auditeurs. Elle constitue ainsi une approche pertinente pour les
projets dont les exigences fonctionnelles et les contraintes techniques
doivent être analysées conjointement.

### Design Thinking

Pour ce projet, le Design Thinking aide à comprendre les besoins du gestionnaire de contenu et des auditeurs avant de définir les écrans et les parcours de l'application de gestion de podcasts. Les profils décrits dans la carte d'empathie restent des hypothèses à valider auprès d'utilisateurs réels.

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

#### Plan de réalisation indicatif

Les étapes sont ordonnées par priorité. Les durées et dates exactes restent à adapter au calendrier de l'équipe.

| Étape | Travaux principaux | Résultat attendu |
|---|---|---|
| Analyse | Recueillir les besoins et fixer le périmètre | Cahier des charges priorisé |
| Conception | Définir les cas d'utilisation, le modèle et les maquettes | Dossier de conception |
| Catalogue | Gérer podcasts et catégories | Catalogue administrable |
| Épisodes | Gérer métadonnées, ressources audio et publication | Cycle éditorial disponible |
| Découverte | Construire le catalogue public, la recherche et la lecture | Parcours auditeur |
| Vérification | Tester règles métier, droits et affichage mobile | Version vérifiée et corrections |

La première version priorise l'administration des contenus et la consultation des épisodes publiés. Les fonctions avancées sont reportées après validation de ce socle.

## Branche fonctionnelle

#### Analyse fonctionnelle

La branche fonctionnelle décrit les besoins métier indépendamment des choix d'implémentation. Le système cible distingue le gestionnaire, qui administre les contenus, et l'auditeur, qui consulte le catalogue et écoute les épisodes publiés.

Les objets principaux sont le podcast, l'épisode et la catégorie. Les parcours principaux consistent à créer, publier et consulter les contenus.

### Carte d'empathie

### Profil du gestionnaire

Le gestionnaire prépare, organise et publie les contenus. Il souhaite disposer d'un espace d'administration clair afin de gérer les podcasts, les catégories et les épisodes sans perdre de temps ni produire des informations incohérentes.

- Il veut maintenir un catalogue cohérent.
- Il craint les erreurs liées aux métadonnées et aux ressources audio.
- Il doit connaître les statuts des épisodes.
- Il souhaite rechercher, modifier et publier rapidement un contenu.

### Profil de l'auditeur

L'auditeur consulte le catalogue afin de découvrir un podcast ou retrouver rapidement un épisode intéressant.

- Il souhaite trouver rapidement un sujet qui l'intéresse.
- Il peut être gêné par un catalogue désorganisé ou une recherche inefficace.
- Il attend des descriptions lisibles et un accès direct à la lecture.

| Dimension | Gestionnaire | Auditeur |
|---|---|---|
| Besoin principal | Administrer clairement les contenus | Découvrir et écouter facilement |
| Difficulté | Informations dispersées et suivi répétitif | Recherche inefficace |
| Attente | Validation des données et statuts visibles | Navigation simple et lecteur direct |

### Définition du problème

Les informations éditoriales d'un podcast peuvent être difficiles à centraliser, tandis que les auditeurs ont besoin d'un moyen simple de découvrir les contenus disponibles.

**Comment pourrions-nous aider les gestionnaires à organiser et publier efficacement les podcasts et leurs épisodes, tout en permettant aux auditeurs de rechercher, découvrir et écouter facilement les contenus publiés ?**

La solution doit concilier une gestion fiable des contenus pour le gestionnaire et une expérience simple pour l'auditeur.

### Idéation

- Un tableau de bord présentant les podcasts, les épisodes et leur statut.
- Des formulaires avec validation des informations requises.
- Des catégories pour organiser le catalogue.
- Une recherche par titre et un filtre par catégorie.
- Une fiche podcast regroupant sa description et la liste des épisodes.
- Un lecteur associé à la ressource audio de chaque épisode publié.
- Des états brouillon, publié et archivé pour structurer le cycle éditorial.

### Diagramme de cas d'utilisation

#### Acteurs

- **Gestionnaire** : crée, modifie, organise et publie les podcasts et épisodes.
- **Auditeur** : parcourt le catalogue, recherche un podcast et écoute un épisode publié.

#### Fonctionnalités

- Seul un gestionnaire authentifié peut créer, modifier ou publier un contenu.
- Un podcast peut regrouper plusieurs épisodes.
- Seuls les épisodes publiés sont visibles dans le catalogue public.
- Un épisode doit comporter les informations obligatoires et une ressource audio valide avant publication.

## Branche technique

La branche technique étudie les technologies, l'architecture et les contraintes nécessaires à la réalisation de l'application de gestion de podcasts.

### Stack technologique

- **PHP et Laravel** : développement des règles métier, des routes, de l'authentification et des opérations d'administration.
- **NativePHP** : piste possible pour empaqueter l'application Laravel comme application mobile.
- **Blade, Tailwind CSS et Alpine.js** : construction d'une interface responsive et interactive.
- **Vite** : compilation des ressources frontend.
- **MySQL** : stockage des comptes, podcasts, épisodes, catégories et métadonnées de publication.
- **Mermaid** : documentation des cas d'utilisation, du modèle métier et de l'architecture.
- **PHPUnit** : vérification automatisée des comportements essentiels.

Les ressources audio sont conservées séparément des métadonnées. La base de données conserve une URL ou une référence vers le fichier dans un stockage adapté.

### Architecture logicielle

#### Architecture du système

##### Architecture MVC

Le modèle MVC répartit une application en trois rôles : le modèle représente les données et les règles métier, la vue présente les informations, et le contrôleur coordonne les actions de l'utilisateur avec le modèle.

Pour l'application de gestion de podcasts, les modèles représentent les podcasts, les épisodes, les catégories et les comptes de gestion. Les contrôleurs appliquent les règles de validation et de publication, tandis que les vues présentent le tableau de bord et le catalogue auditeur.

```mermaid
flowchart LR
    U[Utilisateur] -->|action| V[Vue]
    V -->|requête| C[Contrôleur]
    C -->|appel| S[Service]
    S -->|lecture ou modification| M[Modèle]
    M -->|données| S
    S -->|résultat| C
    C -->|vue à afficher| V
    V -->|affichage| U
```

##### Architecture en couches

L'architecture cible sépare la présentation mobile, la logique métier et l'accès aux données.

```mermaid
flowchart TB
    Gestionnaire[Gestionnaire]
    Auditeur[Auditeur]
    App[Application mobile ou navigateur]
    Vues[Vues Blade ou interface mobile]
    Metier[Contrôleurs et services Laravel]
    Donnees[(MySQL - métadonnées)]
    Audio[Stockage audio - fichier ou URL]

    Gestionnaire --> App
    Auditeur --> App
    App --> Vues
    Vues --> Metier
    Metier <--> Donnees
    Metier --> Audio
```

##### Responsabilités des couches

- **Présentation** : affiche le catalogue, les fiches podcast, le lecteur et les écrans d'administration.
- **Logique applicative** : valide les données, applique les règles de publication et vérifie les droits d'accès.
- **Persistance** : conserve les comptes et les métadonnées dans la base relationnelle.
- **Stockage audio** : conserve les fichiers audio ou leurs adresses.

Cette architecture est une cible cohérente avec les technologies mentionnées dans le dossier. Son implémentation effective reste à confirmer dans le code de l'application.

### Prototype (fonctionnalités, classes)

##### Prototype fonctionnel cible

Le prototype vise à valider les parcours essentiels avant d'ajouter des fonctions avancées.

| Priorité | Fonction | Résultat attendu |
|---|---|---|
| Essentielle | Administrer les podcasts | Créer et modifier le titre, la description et la catégorie |
| Essentielle | Administrer les épisodes | Associer un épisode à un podcast et gérer ses métadonnées |
| Essentielle | Contrôler la publication | Distinguer brouillon, publié et archivé |
| Essentielle | Parcourir le catalogue | Afficher les podcasts et épisodes publiés |
| Essentielle | Écouter un épisode | Ouvrir la ressource audio d'un épisode publié |
| Suivante | Rechercher et filtrer | Retrouver les podcasts par titre ou catégorie |

Ces fonctionnalités décrivent le prototype attendu. Leur état d'implémentation doit être renseigné à partir du code et des tests de l'application.

## Conception

#### Principes de conception

La conception s'appuie sur trois entités principales : Podcast, Épisode et Catégorie. Un podcast regroupe ses épisodes, et une catégorie permet de classer plusieurs podcasts. Les champs descriptifs et l'état de publication sont séparés de la ressource audio afin de faciliter la gestion des métadonnées.

Les écrans distinguent l'espace de gestion réservé au gestionnaire du catalogue consulté par l'auditeur. Les formulaires contrôlent les champs requis, tandis que les règles métier interdisent la publication d'un épisode incomplet.

### Diagramme de classes

```mermaid
classDiagram
    direction TB

    class Utilisateur {
        -int id
        -string nom
        -string email
        -string motDePasse
        +seConnecter()
    }

    class Podcast {
        -int id
        -string titre
        -string description
        -string statut
        -int categorieId
        +publier()
        +archiver()
    }

    class Episode {
        -int id
        -string titre
        -string description
        -string audio
        -int duree
        -string statut
        -int podcastId
        +publier()
        +depublier()
    }

    class Categorie {
        -int id
        -string nom
        -string description
        +getPodcasts()
    }

    Utilisateur "1" --> "0..*" Podcast : administre
    Categorie "1" --> "0..*" Podcast : classe
    Podcast "1" --> "0..*" Episode : contient
```

##### Responsabilités des classes

- **Utilisateur** représente le gestionnaire autorisé à administrer les contenus.
- **Podcast** contient les informations générales d'une émission et son statut.
- **Episode** contient les métadonnées et la référence vers la ressource audio.
- **Categorie** regroupe les podcasts selon leur thème.

##### Contraintes de gestion

Un épisode appartient à un seul podcast. Un épisode brouillon ou archivé n'est pas proposé dans le catalogue public. Les champs requis et la disponibilité de la ressource audio sont contrôlés avant publication.

### Maquettes

##### Écrans principaux

- **Accueil et catalogue** : recherche, filtres par catégorie et liste des podcasts publiés.
- **Fiche podcast** : image, description et liste ordonnée des épisodes disponibles.
- **Écoute d'un épisode** : titre, description, informations de publication et commandes de lecture.
- **Tableau de bord gestionnaire** : accès aux podcasts, épisodes et catégories avec leur statut.
- **Formulaire d'édition** : champs du podcast ou de l'épisode, validation et action d'enregistrement ou de publication.

Les écrans doivent rester lisibles sur mobile, afficher clairement les statuts et fournir des messages de validation compréhensibles.

## Réalisation

### Stratégie de réalisation

La réalisation peut être menée par incréments afin de valider le socle métier avant les fonctions secondaires :

1. Mettre en place l'authentification et les rôles d'accès.
2. Réaliser la gestion des catégories et des fiches podcast.
3. Ajouter la gestion des épisodes, des ressources audio et des statuts de publication.
4. Construire le catalogue auditeur, la recherche et le parcours de lecture.
5. Vérifier les règles métier, les erreurs de formulaire, la sécurité et l'affichage mobile.

Cette section décrit l'ordre de réalisation recommandé. Les fonctionnalités effectivement livrées doivent être confirmées à partir du dépôt et des résultats de tests.

### Interfaces

L'interface auditeur présente un catalogue de podcasts publiés, une recherche et des filtres simples. Une fiche podcast rassemble sa description et ses épisodes ; chaque épisode publié donne accès à son lecteur audio.

L'interface gestionnaire propose un tableau de bord avec les contenus et leurs statuts. Les formulaires de création ou de modification distinguent les informations obligatoires, les métadonnées facultatives et la ressource audio. Les actions de publication et d'archivage doivent être explicites et protégées par les droits du compte.

Les vues sont conçues en priorité pour les écrans mobiles, tout en restant adaptables aux écrans plus larges.

## Conclusion

Ce rapport a défini les bases d'une application de gestion de podcasts : les profils du gestionnaire et de l'auditeur, l'organisation du catalogue, la gestion des épisodes et les règles de publication. Les diagrammes et l'architecture proposés forment un cadre pour réaliser une première version centrée sur l'administration des contenus, leur découverte et leur écoute.

La prochaine étape consiste à confirmer la stack réellement utilisée, implémenter les parcours prioritaires et les tester. Les abonnements, les statistiques et les recommandations pourront être envisagés après validation du socle.
