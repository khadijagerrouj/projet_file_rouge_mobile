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
  <img src="../ptoji/ofppt.jpg" alt="Logo OFPPT" />
  <img src="solicode.png" alt="Logo Solicode" />
</div>

<div class="title-block">
  <p class="kicker">Projet fil rouge · Développement Web</p>
  <h1>Gestion de Podcasts</h1>
  <p class="subtitle">Plateforme de gestion et de découverte audio</p>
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
5. Interfaces et prototype visés
6. Bilan et prochaines étapes

---

## Introduction

Les podcasts proposent des contenus audio variés, mais leur gestion et leur découverte peuvent être dispersées entre plusieurs supports.

Le projet consiste à concevoir une application qui centralise les podcasts et leurs épisodes, facilite leur administration et donne aux auditeurs un accès simple aux contenus publiés.

---

## Contexte du projet

La gestion d'un catalogue audio demande à la fois une organisation éditoriale fiable et un parcours de consultation fluide :

- Les informations et ressources audio doivent être regroupées et structurées.
- Les gestionnaires doivent suivre les brouillons, publications et archives.
- Les auditeurs ont besoin de rechercher et comparer les contenus rapidement.
- L'interface doit rester lisible sur mobile comme sur ordinateur.

**Réponse proposée** · Une plateforme centralisée avec un espace de gestion et un catalogue public.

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
      <li>Administrer podcasts et catégories.</li>
      <li>Gérer épisodes, ressources et statuts.</li>
    </ul>
  </div>
  <div class="sprint-card">
    <span class="sprint-num">Étape 03</span>
    <h3>Catalogue et vérification</h3>
    <ul>
      <li>Construire recherche, consultation et lecture.</li>
      <li>Vérifier règles métier et affichage mobile.</li>
    </ul>
  </div>
</div>

La première version priorise l'administration des contenus et l'accès aux épisodes publiés.

---

## Branche fonctionnelle

| Acteur | Besoin | Fonctions principales |
|---|---|---|
| **Gestionnaire** | Organiser et publier les contenus | Gérer podcasts, épisodes, catégories et statuts |
| **Auditeur** | Trouver un contenu et l'écouter | Parcourir, rechercher et écouter les épisodes publiés |

**Règle d'accès** · Les épisodes en brouillon ne sont pas visibles dans le catalogue public.

---

<!-- _class: compact -->

## Carte d'empathie

| Axe | Gestionnaire | Auditeur |
|---|---|---|
| **Pense** | « Je veux savoir quels contenus sont prêts à publier. » | « Je veux trouver rapidement un sujet qui m'intéresse. » |
| **Voit** | Des podcasts, épisodes et ressources à organiser. | Un catalogue parfois difficile à parcourir. |
| **Ressent** | Le risque d'erreur entre brouillon et publication. | De la frustration si la recherche est compliquée. |
| **Attend** | Un suivi clair et des formulaires fiables. | Une recherche simple et une lecture accessible. |

---

<!-- _class: statement -->

## Définition du problème

> Comment aider les gestionnaires à organiser et publier efficacement les podcasts et leurs épisodes, tout en permettant aux auditeurs de découvrir et d'écouter facilement les contenus publiés ?

- **Enjeu** · Structurer les contenus et sécuriser leur cycle de publication.
- **Cible** · Gestionnaires et auditeurs sur mobile et navigateur.
- **Résultat attendu** · Un catalogue cohérent, consultable et facile à maintenir.

---

<!-- _class: compact -->

## Idéation

**Fonctions retenues pour le socle**

- Tableau de bord et formulaires d'administration avec validation.
- Classement des podcasts par catégories.
- Gestion des épisodes et de leurs ressources audio.
- Publication, dépublication et archivage selon le statut.
- Recherche par titre et filtrage du catalogue.
- Fiche podcast, liste d'épisodes et lecteur audio.

**Priorité** · Commencer par les contenus, les catégories et les règles de publication, puis compléter le parcours auditeur.

---

<!-- _class: wide-image -->

## Diagramme de cas d'utilisation

![Diagramme de cas d'utilisation de l'application](<../rapport/Diagramme de cas d'utilisation/daigramme_cas_d'utilisatyion.png>)

- **Gestionnaire** · administrer les contenus et leurs statuts.
- **Auditeur** · consulter le catalogue et écouter les épisodes publiés.

---

## Stack technologique

- **Backend** · PHP et Laravel.
- **Interface** · Blade, Tailwind CSS et Alpine.js.
- **Base de données** · MySQL pour les comptes et les métadonnées.
- **Audio** · fichier stocké ou ressource accessible par URL.
- **Tests** · PHPUnit.
- **Mobile** · NativePHP étudié comme piste de distribution.

---

## Prototype de gestion de podcasts

- **Podcasts** · titre, description, catégorie et statut éditorial.
- **Épisodes** · titre, description, durée, fichier ou URL audio.
- **Publication** · brouillon, publié ou archivé selon les règles définies.
- **Catalogue** · consultation des podcasts et lecture des épisodes publiés.
- **Administration** · formulaires validés et suivi des contenus.

Ce prototype décrit le périmètre fonctionnel visé pour la première version.

---

## Relations des données

- **Podcast** → plusieurs épisodes.
- **Catégorie** → plusieurs podcasts.
- **Épisode** → un podcast.
- **Utilisateur** → administration des contenus.

---

## Architecture cible

**Application mobile / navigateur** → **Vues Blade** → **Contrôleurs et services Laravel** → **MySQL**

- La présentation affiche le catalogue, le lecteur et l'espace de gestion.
- La logique applicative valide les données et applique les règles de publication.
- MySQL conserve les comptes et les métadonnées des contenus.
- Les fichiers audio sont gérés séparément ou référencés par URL.

---

## Structure technique

- **Frontend** · Blade, Tailwind CSS et Alpine.js pour les vues et interactions.
- **Backend** · Laravel, routes, contrôleurs et services applicatifs.
- **Données** · MySQL pour les comptes, podcasts, épisodes et catégories.
- **Audio** · stockage des fichiers séparé des métadonnées ou référence par URL.
- **Tests** · PHPUnit pour les règles métier et les parcours principaux.

---

<!-- _class: split-left -->

## Diagramme de classes

![Diagramme de classes du projet](<../rapport/Diagramme de classes/daigramme_de_class.png>)

- **Podcast** · informations éditoriales et statut.
- **Épisode** · contenu audio rattaché à un podcast.
- **Catégorie** · classement thématique des podcasts.
- **Utilisateur** · gestion des contenus.

---

<!-- _class: gallery -->

## Maquettes

<p class="lead">Aperçus exploratoires · le contenu affiché est illustratif.</p>

<div class="gallery-grid">
  <div>
    <div class="mockup">
      <div class="mockup-bar"><span>Podcasts</span><span>Accueil　 Catalogue　 À propos</span></div>
      <div class="mockup-body">
        <p class="mockup-title">Des idées à écouter</p>
        <p class="mockup-muted">Explorez les derniers podcasts et trouvez votre prochain épisode.</p>
        <div class="mockup-line">⌕　Rechercher un podcast ou un sujet</div>
        <div class="mockup-columns">
          <div class="mockup-tile"><strong>Culture</strong><p>Histoires et idées à découvrir</p><span class="mockup-muted">12 épisodes</span></div>
          <div class="mockup-tile"><strong>Technologie</strong><p>Les tendances du numérique</p><span class="mockup-muted">8 épisodes</span></div>
          <div class="mockup-tile"><strong>Sciences</strong><p>Le monde expliqué autrement</p><span class="mockup-muted">6 épisodes</span></div>
        </div>
      </div>
    </div>
    <p class="caption">Catalogue public · recherche et découverte</p>
  </div>
  <div>
    <div class="mockup">
      <div class="mockup-bar"><span>Espace gestionnaire</span><span>Tableau de bord　 Podcasts　 Épisodes</span></div>
      <div class="mockup-body">
        <p class="mockup-title">Tableau de bord</p>
        <div class="mockup-stats">
          <div class="mockup-stat">Podcasts<strong>18</strong></div>
          <div class="mockup-stat">Épisodes<strong>64</strong></div>
          <div class="mockup-stat">À publier<strong>5</strong></div>
        </div>
        <p><strong>Activité récente</strong></p>
        <div class="mockup-line">Les voix du futur <span class="mockup-muted">· Brouillon</span></div>
        <div class="mockup-line">Parlons culture <span class="mockup-muted">· Publié</span></div>
        <div class="mockup-line">Science en bref <span class="mockup-muted">· À vérifier</span></div>
      </div>
    </div>
    <p class="caption">Espace gestionnaire · contenus et statuts</p>
  </div>
</div>

---

<!-- _class: gallery three -->

## Interfaces

<p class="lead">Parcours cibles · le contenu affiché est illustratif.</p>

<div class="gallery-grid">
  <div>
    <div class="mockup">
      <div class="mockup-bar"><span>← Catalogue</span><span>Podcast</span></div>
      <div class="mockup-body">
        <p class="mockup-title">Les voix du futur</p>
        <p class="mockup-muted">Culture · 8 épisodes</p>
        <p>Des conversations autour des idées qui façonnent demain.</p>
        <div class="mockup-line"><strong>Épisode 08</strong><br />Créer et transmettre</div>
        <div class="mockup-line"><strong>Épisode 07</strong><br />Les nouvelles voix</div>
        <span class="mockup-accent">Écouter</span>
      </div>
    </div>
    <p class="caption">Fiche podcast</p>
  </div>
  <div>
    <div class="mockup">
      <div class="mockup-bar"><span>Lecteur audio</span><span>•••</span></div>
      <div class="mockup-body">
        <div class="mockup-tile" style="text-align:center; padding:24px 8px;">
          <p class="mockup-muted">LES VOIX DU FUTUR</p>
          <p class="mockup-title">Créer et transmettre</p>
          <p>00:42 ━━━━━━━━━━━━━ 24:18</p>
          <span class="mockup-accent">▶　Lecture</span>
        </div>
        <div class="mockup-line">Épisode précédent　　Épisode suivant</div>
      </div>
    </div>
    <p class="caption">Écoute d'un épisode publié</p>
  </div>
  <div>
    <div class="mockup">
      <div class="mockup-bar"><span>Gestionnaire</span><span>Nouvel épisode</span></div>
      <div class="mockup-body">
        <p class="mockup-title">Ajouter un épisode</p>
        <div class="mockup-line">Titre de l'épisode　________________</div>
        <div class="mockup-line">Podcast　　Choisir un podcast　⌄</div>
        <div class="mockup-line">Description　_____________________</div>
        <div class="mockup-line">Fichier audio　　＋ Ajouter un fichier</div>
        <span class="mockup-accent">Enregistrer le brouillon</span>
      </div>
    </div>
    <p class="caption">Formulaire de gestion</p>
  </div>
</div>

## MVP visé

- Administration des podcasts, épisodes et catégories.
- Gestion contrôlée des brouillons, publications et archives.
- Consultation et recherche dans le catalogue public.
- Lecture des épisodes publiés.
- Validation des formulaires et vérification des droits d'accès.

Ce périmètre représente le prototype fonctionnel attendu pour la première version.

---

## Conclusion

- Le projet définit un besoin commun aux gestionnaires de contenus et aux auditeurs.
- Scrum, 2TUP et Design Thinking structurent l'analyse et la conception.
- Le modèle de données et l'architecture cible posent les bases de l'application.
- La prochaine étape est l'implémentation du catalogue et du cycle de gestion des épisodes.

**Merci de votre attention.**
