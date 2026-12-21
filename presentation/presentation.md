---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  section {
    font-family: "Aptos", "Segoe UI", sans-serif;
    background: #f8fafc;
    color: #172033;
    padding: 48px 64px;
  }
  h1, h2 { color: #243b6b; }
  h1 { font-size: 2.4em; }
  h2 { font-size: 1.8em; margin-bottom: 0.7em; }
  ul { font-size: 1.25em; line-height: 1.65; }
  section.title-slide {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    gap: 12px;
    padding: 32px 48px 40px;
  }
  section.title-slide .brand-row {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 28px;
    width: 100%;
    margin: 8px 0 18px;
  }
  section.title-slide .brand-row img {
    max-height: 88px;
    width: auto;
    object-fit: contain;
  }
---

<!-- _class: title-slide -->

# Rapport de projet — Gestion de Podcasts

<div class="brand-row">
  <img src="ofppt.png" alt="Logo OFPPT" />
  <img src="solicode.png" alt="Logo SOLICODE" />
</div>

Khadiija Gerrouj

Encadrant : Fouad ES-SARRAJ

---

## Remerciements

Nous remercions notre encadrant pour ses conseils et son accompagnement, ainsi que les membres de l'équipe pour leur collaboration tout au long du projet.

---

## Introduction

La diffusion de podcasts s'est développée rapidement. Les auditeurs disposent aujourd'hui de nombreux épisodes issus de thèmes variés.

Le projet consiste à concevoir une application permettant de centraliser les podcasts, gérer les épisodes et faciliter leur découverte.

---

## Contexte du projet

- Les informations des podcasts sont parfois dispersées.
- Les gestionnaires doivent gérer les descriptions, catégories et ressources audio.
- Les auditeurs cherchent un moyen simple de retrouver un podcast.
- L'application doit être claire sur téléphone et ordinateur.

---

## Objectif de formation

- Appliquer la méthode Agile / Scrum.
- Comprendre le processus 2TUP.
- Utiliser le Design Thinking.
- Installer Laravel, PHP et MySQL.
- Produire une maquette responsive.

---

## Cahier des charges

- Créer, consulter, modifier et archiver les podcasts.
- Créer et gérer les épisodes associés.
- Classer les podcasts par catégorie.
- Publier, dépublier ou archiver un épisode.
- Rechercher les podcasts et filtrer le catalogue.
- Écouter les épisodes publiés.

---

## Méthodologie Scrum

- Travail organisé en sprints courts.
- **Transparence** : tâches et objectifs visibles.
- **Inspection** : revue régulière des résultats.
- **Adaptation** : modification des priorités selon les besoins.
- Daily Stand-up, Sprint Review et Sprint Retrospective.

---

## Processus 2TUP

- **Branche fonctionnelle** : besoins des utilisateurs, cas d'utilisation et règles métier.
- **Branche technique** : architecture, technologies, données et contraintes techniques.
- Les deux branches convergent vers la conception détaillée.
- La réalisation comprend le codage, les tests, la recette et le déploiement.

---

## Design Thinking

- **Empathie** : comprendre les besoins du gestionnaire et de l'auditeur.
- **Définition** : formuler clairement le problème utilisateur.
- **Idéation** : proposer plusieurs fonctions et parcours.
- **Prototype** : créer les maquettes des écrans.
- **Test** : recueillir les retours et améliorer la solution.

---

## Planification

| Période | Travail prévu |
|---|---|
| Jours 1–2 | Cadrage, dépôt et documentation |
| Jours 3–4 | Empathie, personas et backlog |
| Jours 5–6 | User flow, UI kit et maquettes |
| Jours 7–9 | Laravel, MySQL et architecture |
| Jour 10 | Tests, revue et rétrospective |

---

## Branche fonctionnelle

- Le gestionnaire administre les podcasts et les épisodes.
- Le gestionnaire organise les catégories et contrôle la publication.
- L'auditeur parcourt le catalogue.
- L'auditeur recherche un podcast et écoute un épisode publié.
- Les brouillons ne sont pas visibles publiquement.

---

## Carte d'empathie

- **Gestionnaire** : organiser les contenus, éviter les erreurs et suivre les statuts.
- **Auditeur** : trouver rapidement un sujet intéressant et lancer la lecture.

**Pains** : informations dispersées, suivi des brouillons, recherche inefficace.

**Gains** : catalogue cohérent, recherche simple, lecteur accessible.

---

## Définition du problème

Comment aider les gestionnaires à organiser et publier efficacement les podcasts et leurs épisodes, tout en permettant aux auditeurs de rechercher et écouter facilement les contenus publiés ?

**Solution** : une plateforme centralisée avec administration, catalogue public et lecteur audio.

---

## Idéation

- Tableau de bord des contenus.
- Formulaires avec validation.
- Catégories thématiques.
- Recherche par titre.
- Fiche podcast détaillée.
- Liste des épisodes publiés.
- Lecteur audio.

---

## Diagramme de cas d'utilisation

- **Gestionnaire** : gérer les podcasts, épisodes, catégories et publication.
- **Auditeur** : consulter le catalogue, rechercher et écouter.

**Relations principales** : création, modification, publication, consultation et écoute.

---

## Diagramme de classes

- **Utilisateur** : représente le gestionnaire autorisé.
- **Podcast** : titre, description, statut et catégorie.
- **Episode** : titre, description, durée, audio et statut.
- **Categorie** : organise plusieurs podcasts.

**Relations** : un podcast contient plusieurs épisodes ; une catégorie classe plusieurs podcasts.

---

## Maquettes

- Accueil et catalogue des podcasts.
- Page détaillée d'un podcast.
- Liste des épisodes.
- Lecteur audio d'un épisode.
- Tableau de bord gestionnaire.
- Formulaires d'ajout et de modification.

---

## Stack technologique

- **Backend** : PHP et Laravel.
- **Mobile** : NativePHP comme piste de distribution.
- **Frontend** : Blade, Tailwind CSS, Alpine.js.
- **Base de données** : MySQL.
- **Tests** : PHPUnit.
- **Diagrammes** : Mermaid.

---

## Architecture

**Présentation** → **Contrôleur** → **Service** → **Modèle Eloquent**

Application mobile / navigateur

↓ Requêtes HTTP

Laravel · Routes · Contrôleurs · Services

↓

MySQL · métadonnées des podcasts

Stockage audio · URL ou fichier

---

## Prototype fonctionnel

- Consultation du catalogue.
- Administration des podcasts et épisodes.
- Gestion des statuts de publication.
- Recherche et filtrage.
- Lecture d'un épisode publié.
- Validation des données.

---

## Relations des données

- **Podcast** → plusieurs épisodes.
- **Catégorie** → plusieurs podcasts.
- **Episode** → un podcast.
- **Utilisateur** → administration des contenus.

---

## Structure technique

- **Frontend** : Blade, Tailwind CSS, Alpine.js.
- **Backend** : PHP, Laravel, contrôleurs et services.
- **Données** : MySQL.
- **Audio** : stockage externe ou URL de ressource.
- **Tests** : PHPUnit.

---

## Interfaces

- Catalogue responsive des podcasts.
- Page détail avec liste des épisodes.
- Lecteur audio intégré.
- Tableau de bord du gestionnaire.
- Formulaires avec validation et messages d'erreur.

---

## Conclusion

- Le Sprint 0 prépare le cadrage, l'analyse et la conception.
- Le backlog priorise l'administration, la publication et la lecture.
- Les maquettes et modèles constituent une base pour le développement.
- Les prochaines étapes concernent l'implémentation du catalogue et des épisodes.
