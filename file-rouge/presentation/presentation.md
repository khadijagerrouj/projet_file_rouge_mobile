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
  ul { font-size: 1.1em; line-height: 1.55; }
  section.image-only {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 12px;
    padding: 24px;
  }
  section.image-only img {
    max-width: 96%;
    max-height: 66vh;
    width: auto;
    height: auto;
    object-fit: contain;
  }
  section.wide-image img {
    width: 100%;
    max-height: 48vh;
    object-fit: contain;
  }
  section.split-left {
    display: grid;
    grid-template-columns: 1.25fr 0.75fr;
    grid-template-rows: auto 1fr;
    column-gap: 28px;
    align-items: center;
  }
  section.split-left h2 {
    grid-column: 1 / -1;
    align-self: start;
    margin-bottom: 0.35em;
  }
  section.split-left img {
    max-width: 100%;
    max-height: 66vh;
    width: auto;
    height: auto;
    object-fit: contain;
    justify-self: center;
    background: #ffffff;
    border-radius: 8px;
    box-shadow: 0 4px 18px rgba(23, 32, 51, 0.12);
  }
  section.split-left ul {
    font-size: 0.9em;
    line-height: 1.5;
    margin: 0;
    padding-left: 1.1em;
  }
  section.sprints .lead {
    margin: 0 0 18px;
    font-size: 1.05em;
    color: #475569;
  }
  section.sprints .sprint-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    align-items: stretch;
  }
  section.sprints .sprint-card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-top: 5px solid #4f46e5;
    border-radius: 8px;
    padding: 18px 20px;
  }
  section.sprints .sprint-num {
    display: inline-block;
    margin-bottom: 6px;
    font-size: 0.78em;
    font-weight: 700;
    letter-spacing: 1.4px;
    text-transform: uppercase;
    color: #4f46e5;
  }
  section.sprints h3 {
    margin: 0 0 10px;
    font-size: 1.15em;
    color: #243b6b;
  }
  section.sprints ul {
    margin: 0;
    padding-left: 1.1em;
    font-size: 0.9em;
    line-height: 1.5;
    color: #334155;
  }
  section.compact ul {
    font-size: 1em;
    line-height: 1.5;
  }
  section.statement blockquote {
    margin: 0.2em 0 0.7em;
    padding: 20px 26px;
    background: #eef2f8;
    border-left: 6px solid #4f46e5;
    border-radius: 8px;
    font-size: 1.15em;
    line-height: 1.5;
    font-weight: 600;
  }
  section.title-slide {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    text-align: center;
    padding: 34px 70px 40px;
    background: linear-gradient(160deg, #f8fafc 0%, #eef2ff 100%);
  }
  section.title-slide .logos {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 100%;
  }
  section.title-slide .logos img {
    height: 96px;
    width: auto;
    object-fit: contain;
    border-radius: 12px;
  }
  section.title-slide .kicker {
    margin: 0 0 10px;
    color: #4f46e5;
    font-size: 0.95em;
    font-weight: 700;
    letter-spacing: 2px;
    text-transform: uppercase;
  }
  section.title-slide h1 {
    margin: 0;
    font-size: 3.2em;
    line-height: 1.05;
  }
  section.title-slide .subtitle {
    margin: 14px 0 0;
    font-size: 1.4em;
    color: #475569;
    font-weight: 500;
  }
  section.title-slide .rule {
    width: 96px;
    height: 5px;
    border-radius: 999px;
    background: #4f46e5;
    margin: 22px auto 0;
  }
  section.title-slide .meta {
    display: flex;
    gap: 64px;
    align-items: flex-start;
    justify-content: center;
    padding: 18px 40px;
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 14px;
  }
  section.title-slide .meta p {
    margin: 0;
    font-size: 1.05em;
    line-height: 1.5;
  }
  section.title-slide .meta-label {
    display: block;
    font-size: 0.72em;
    font-weight: 700;
    letter-spacing: 1.4px;
    text-transform: uppercase;
    color: #64748b;
    margin-bottom: 2px;
  }
  section.title-slide .meta strong {
    color: #172033;
    font-size: 1.1em;
  }
  section table {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.9em;
    margin-top: 0.3em;
  }
  section th, section td {
    border: 1px solid #d7deea;
    padding: 8px 12px;
    text-align: left;
    vertical-align: top;
  }
  section th {
    background: #eef2f8;
    color: #243b6b;
  }
  section.gallery .gallery-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
    align-items: start;
  }
  section.gallery.three .gallery-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
  }
  section.gallery .mockup {
    overflow: hidden;
    min-height: 300px;
    background: #ffffff;
    border: 1px solid #d7deea;
    border-radius: 8px;
    box-shadow: 0 4px 16px rgba(23, 32, 51, 0.1);
    color: #172033;
    font-size: 0.68em;
  }
  section.gallery.three .mockup {
    min-height: 330px;
    font-size: 0.58em;
  }
  section.gallery .mockup-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 14px;
    border-bottom: 1px solid #e2e8f0;
    font-weight: 700;
  }
  section.gallery .mockup-body {
    padding: 14px;
  }
  section.gallery .mockup-title {
    margin: 0 0 10px;
    color: #243b6b;
    font-size: 1.35em;
    font-weight: 700;
  }
  section.gallery .mockup-line {
    margin: 7px 0;
    padding: 8px 10px;
    background: #f1f5f9;
    border-radius: 5px;
  }
  section.gallery .mockup-stats,
  section.gallery .mockup-columns {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    margin: 10px 0;
  }
  section.gallery .mockup-stat,
  section.gallery .mockup-tile {
    padding: 10px;
    background: #f1f5f9;
    border-radius: 5px;
  }
  section.gallery .mockup-stat strong {
    display: block;
    color: #4f46e5;
    font-size: 1.4em;
  }
  section.gallery .mockup-accent {
    display: inline-block;
    padding: 5px 9px;
    background: #4f46e5;
    border-radius: 5px;
    color: #ffffff;
    font-weight: 700;
  }
  section.gallery .mockup-muted {
    color: #64748b;
  }
  section.gallery .caption {
    margin: 8px 2px 0;
    color: #475569;
    font-size: 0.82em;
    text-align: center;
  }
---

<!-- _class: title-slide -->
<!-- _paginate: false -->

<div class="logos">
  <img src="ofppt.png" alt="Logo OFPPT" />
  <img src="solicode.png" alt="Logo Solicode" />
</div>

<div class="title-block">
  <p class="kicker">Projet fil rouge · Développement Web & Mobile</p>
  <h1>WORKORA</h1>
  <p class="subtitle">Plateforme de recherche et réservation d'espaces de travail</p>
  <div class="rule"></div>
</div>

<div class="meta">
  <p>
    <span class="meta-label">Réalisé par</span>
    <strong>Khadiija Gerrouj</strong>
  </p>
  <p>
    <span class="meta-label">Encadré par</span>
    <strong>Fouad ES-SARRAJ</strong>
  </p>
</div>

---

## Sommaire

1. Contexte et objectifs du projet
2. Méthodologie : Scrum, 2TUP et Design Thinking
3. Besoins, utilisateurs et périmètre fonctionnel
4. Conception : données, architecture et technologies
5. Interfaces et parcours utilisateurs
6. Bilan et prochaines étapes

---

## Introduction

La recherche d'un espace de travail peut être longue lorsque les annonces, les disponibilités et les tarifs sont dispersés.

WORKORA centralise les bureaux privés, les espaces de coworking et les salles de réunion afin de permettre aux utilisateurs de rechercher, comparer et réserver facilement. Les propriétaires peuvent publier leurs espaces et gérer les réservations.

---

## Contexte du projet

La réservation d'un espace de travail exige une comparaison rapide de plusieurs critères :

- La localisation, le type d'espace et la capacité.
- Les équipements, les photos et les règles de l'établissement.
- Les disponibilités, les tarifs horaires ou journaliers.
- Le statut des demandes et la gestion des annulations.
- Une expérience simple sur mobile comme sur ordinateur.

**Réponse proposée** · Une plateforme centralisée pour les utilisateurs, les propriétaires et les administrateurs.

---

<!-- _class: image-only -->

## Méthodologie Scrum

![Schéma de la méthodologie Scrum](<../rapport/Méthodologie Scrum/scrum.png>)

---

<!-- _class: image-only -->

## Processus 2TUP

![Schéma du processus 2TUP](<../rapport/Processus 2TUP/images.jpg>)

---

<!-- _class: image-only -->

## Design Thinking

![Schéma du Design Thinking](<../rapport/Design Thinking/design_thinking.jpg>)

---

<!-- _class: sprints -->

## Planification

<p class="lead">Le travail est organisé en étapes progressives, du cadrage au parcours d'écoute :</p>

<div class="sprint-grid">
  <div class="sprint-card">
    <span class="sprint-num">Étape 01</span>
    <h3>Analyse et conception</h3>
    <ul>
      <li>Recueillir les besoins et fixer le périmètre.</li>
      <li>Définir les acteurs, données et maquettes.</li>
    </ul>
  </div>
  <div class="sprint-card">
    <span class="sprint-num">Étape 02</span>
    <h3>Gestion des contenus</h3>
    <ul>
      <li>Administrer les espaces et les catégories.</li>
      <li>Gérer les disponibilités, tarifs et réservations.</li>
    </ul>
  </div>
  <div class="sprint-card">
    <span class="sprint-num">Étape 03</span>
    <h3>Recherche et vérification</h3>
    <ul>
      <li>Construire recherche, comparaison et réservation.</li>
      <li>Vérifier les règles de disponibilité et l'affichage mobile.</li>
    </ul>
  </div>
</div>

La première version priorise la recherche d'espaces et la confirmation sécurisée des réservations.

---

## Branche fonctionnelle

| Acteur | Besoin | Fonctions principales |
|---|---|---|
| **Utilisateur** | Trouver un espace adapté | Rechercher, comparer, consulter les disponibilités et réserver |
| **Propriétaire** | Louer ses espaces | Publier les annonces, définir les tarifs et gérer les réservations |
| **Administrateur** | Superviser la plateforme | Valider les annonces et gérer les utilisateurs |

**Règle d'accès** · Un créneau déjà réservé ne peut pas être réservé une seconde fois.

---

<!-- _class: compact -->

## Carte d'empathie

| Axe | Utilisateur | Propriétaire |
|---|---|---|
| **Pense** | « Je veux trouver rapidement un espace adapté à mon budget. » | « Je veux rentabiliser mes espaces sans perdre de temps. » |
| **Voit** | Plusieurs annonces difficiles à comparer. | Des demandes et disponibilités à suivre. |
| **Ressent** | De la frustration face aux informations incomplètes. | Le risque de chevauchement ou d'annulation. |
| **Attend** | Une recherche claire et une réservation rapide. | Un tableau de bord fiable et automatisé. |

---

<!-- _class: statement -->

## Définition du problème

> Comment permettre aux utilisateurs de rechercher et réserver facilement un espace de travail adapté à leurs besoins, tout en aidant les propriétaires à gérer leurs annonces, disponibilités et réservations ?

- **Enjeu** · Centraliser les informations et sécuriser les créneaux.
- **Cible** · Utilisateurs, propriétaires et administrateurs sur mobile et navigateur.
- **Résultat attendu** · Une plateforme moderne, pratique et intuitive.

---

<!-- _class: compact -->

## Idéation

**Fonctions retenues pour le socle**

- Recherche multicritère et comparaison des espaces.
- Consultation détaillée des équipements, photos, tarifs et disponibilités.
- Création, modification et annulation des réservations.
- Gestion des annonces et des créneaux par les propriétaires.
- Tableau de bord des réservations et suivi des statuts.
- Authentification et droits selon les rôles.

**Priorité** · Commencer par la recherche, les disponibilités et la réservation, puis compléter l'administration avancée.

---

<!-- _class: wide-image -->

## Diagramme de cas d'utilisation

- **Utilisateur** · rechercher, consulter, réserver et annuler.
- **Propriétaire** · publier un espace, gérer les tarifs et les réservations.
- **Administrateur** · superviser les comptes, annonces et signalements.

---

## Stack technologique

- **Backend** · PHP et Laravel.
- **Interface** · Blade, Tailwind CSS et Alpine.js.
- **Base de données** · MySQL pour les utilisateurs, espaces, disponibilités et réservations.
- **Paiement** · paiement externe ou stratégie ultérieure selon le périmètre.
- **Tests** · PHPUnit.
- **Mobile** · NativePHP ou application mobile étudiée comme piste de distribution.

---

## Prototype WORKORA

- **Espace** · titre, adresse, type, description, équipements, photos et tarif.
- **Disponibilité** · créneau, date, heure, capacité et statut.
- **Réservation** · utilisateur, espace, période, montant et statut.
- **Recherche** · ville, type, date, capacité et prix.
- **Administration** · validation des annonces et suivi des réservations.

Ce prototype décrit le périmètre fonctionnel visé pour la première version.

---

## Relations des données

- **Propriétaire** → plusieurs espaces.
- **Espace** → plusieurs disponibilités.
- **Espace** → plusieurs réservations.
- **Utilisateur** → plusieurs réservations.
- **Réservation** → un utilisateur et un espace.

---

## Architecture cible

**Application web/mobile** → **Vues** → **Contrôleurs et services Laravel** → **MySQL**

- Les vues présentent la recherche, les fiches, les réservations et les tableaux de bord.
- Les contrôleurs appliquent les validations et les règles de disponibilité.
- Les services gèrent les tarifs, les statuts et les opérations métier.
- MySQL conserve les comptes, espaces, disponibilités et réservations.

---

## Structure technique

- **Frontend** · Blade, Tailwind CSS et Alpine.js pour les vues et interactions.
- **Backend** · Laravel, routes, contrôleurs et services applicatifs.
- **Données** · MySQL pour les utilisateurs, espaces, créneaux et réservations.
- **Sécurité** · authentification, rôles et protections des opérations sensibles.
- **Tests** · PHPUnit pour les règles métier et les parcours principaux.

---

<!-- _class: gallery -->

## Maquettes

<p class="lead">Aperçus exploratoires · le contenu affiché est illustratif.</p>

<div class="gallery-grid">
  <div>
    <div class="mockup">
      <div class="mockup-bar"><span>WORKORA</span><span>Accueil　 Espaces　 Réservations</span></div>
      <div class="mockup-body">
        <p class="mockup-title">Trouvez votre espace de travail</p>
        <p class="mockup-muted">Comparez les bureaux, coworkings et salles de réunion.</p>
        <div class="mockup-line">⌕　Ville, adresse ou quartier</div>
        <div class="mockup-columns">
          <div class="mockup-tile"><strong>Bureau privé</strong><p>Calme et équipé</p><span class="mockup-muted">À partir de 180 MAD/j</span></div>
          <div class="mockup-tile"><strong>Coworking</strong><p>Espace partagé</p><span class="mockup-muted">À partir de 60 MAD/j</span></div>
          <div class="mockup-tile"><strong>Salle de réunion</strong><p>Pour équipes et formations</p><span class="mockup-muted">À partir de 250 MAD/h</span></div>
        </div>
      </div>
    </div>
    <p class="caption">Accueil · recherche multicritère</p>
  </div>
  <div>
    <div class="mockup">
      <div class="mockup-bar"><span>Espace propriétaire</span><span>Tableau de bord　 Annonces　 Réservations</span></div>
      <div class="mockup-body">
        <p class="mockup-title">Tableau de bord</p>
        <div class="mockup-stats">
          <div class="mockup-stat">Espaces<strong>6</strong></div>
          <div class="mockup-stat">Réservations<strong>18</strong></div>
          <div class="mockup-stat">À confirmer<strong>4</strong></div>
        </div>
        <p><strong>Activité récente</strong></p>
        <div class="mockup-line">Bureau Atlas <span class="mockup-muted">· Confirmée</span></div>
        <div class="mockup-line">Salle Horizon <span class="mockup-muted">· À confirmer</span></div>
        <div class="mockup-line">Coworking Nova <span class="mockup-muted">· Terminée</span></div>
      </div>
    </div>
    <p class="caption">Espace propriétaire · réservations et statuts</p>
  </div>
</div>

---

<!-- _class: gallery three -->

## Interfaces

<p class="lead">Parcours cibles · le contenu affiché est illustratif.</p>

<div class="gallery-grid">
  <div>
    <div class="mockup">
      <div class="mockup-bar"><span>← Espaces</span><span>Fiche</span></div>
      <div class="mockup-body">
        <p class="mockup-title">Bureau Atlas</p>
        <p class="mockup-muted">Bureau privé · Casablanca</p>
        <p>Équipement complet, wifi rapide et espace calme.</p>
        <div class="mockup-line"><strong>Capacité</strong> · 4 personnes</div>
        <div class="mockup-line"><strong>Tarif</strong> · 180 MAD / jour</div>
        <span class="mockup-accent">Voir les disponibilités</span>
      </div>
    </div>
    <p class="caption">Fiche espace</p>
  </div>
  <div>
    <div class="mockup">
      <div class="mockup-bar"><span>Réservation</span><span>•••</span></div>
      <div class="mockup-body">
        <div class="mockup-tile" style="text-align:center; padding:24px 8px;">
          <p class="mockup-muted">BUREAU ATLAS</p>
          <p class="mockup-title">Réservation confirmée</p>
          <p>Mercredi · 09:00 — 17:00</p>
          <span class="mockup-accent">Voir ma réservation</span>
        </div>
        <div class="mockup-line">Modifier　　Annuler la réservation</div>
      </div>
    </div>
    <p class="caption">Confirmation de réservation</p>
  </div>
  <div>
    <div class="mockup">
      <div class="mockup-bar"><span>Propriétaire</span><span>Nouvel espace</span></div>
      <div class="mockup-body">
        <p class="mockup-title">Ajouter un espace</p>
        <div class="mockup-line">Nom de l'espace　________________</div>
        <div class="mockup-line">Type　　Choisir un type　⌄</div>
        <div class="mockup-line">Adresse　_____________________</div>
        <div class="mockup-line">Tarif　　Ajouter le prix　＋</div>
        <span class="mockup-accent">Enregistrer l'annonce</span>
      </div>
    </div>
    <p class="caption">Formulaire de gestion</p>
  </div>
</div>

## MVP visé

- Recherche, filtrage et comparaison des espaces.
- Consultation des tarifs, équipements et disponibilités.
- Réservation avec vérification des créneaux.
- Publication et gestion des espaces par les propriétaires.
- Gestion des statuts de réservation et des droits d'accès.

Ce périmètre représente le prototype fonctionnel attendu pour la première version.

---

## Conclusion

- WORKORA répond au besoin centralisé de recherche et réservation d'espaces de travail.
- Scrum, 2TUP et Design Thinking structurent l'analyse et la conception.
- Le modèle de données et l'architecture cible posent les bases de la plateforme.
- La prochaine étape est l'implémentation du parcours utilisateur et du tableau de bord propriétaire.

**Merci de votre attention.**
