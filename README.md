# RURALINK — Plateforme d’intelligence territoriale pour l’accessibilité et les besoins des douars

<p align="center">
  <strong>Transformer les données territoriales en informations utiles au développement rural.</strong>
</p>

<p align="center">
  Projet développé dans le cadre du <strong>Datathon Data-Territoires 2026</strong>, organisé par le Haut-Commissariat au Plan (HCP) — Maroc.
</p>

---

## Présentation du projet

**RURALINK** est une plateforme web fondée sur les données, conçue pour identifier, comprendre et prioriser les besoins des communautés rurales de la province de Chefchaouen, au Maroc.

Les territoires ruraux font face à différents défis liés à l’accessibilité géographique, aux infrastructures et à l’accès aux services essentiels. Parallèlement, les associations, les donateurs, les bénévoles et les organismes d’aide peuvent rencontrer des difficultés pour identifier les douars qui ont le plus besoin d’accompagnement et déterminer où leurs interventions pourraient avoir le plus d’impact.

RURALINK répond à cette problématique en transformant les données territoriales en indicateurs structurés et en informations exploitables.

La plateforme offre un environnement intégré permettant d’explorer les douars, de comprendre leurs conditions d’accessibilité, de consulter les besoins déclarés et de coordonner les interventions d’aide.

### Périmètre du projet

| Indicateur | Couverture |
|---|---:|
| Douars | 792 |
| Communes | 27 |
| Cercles administratifs | 5 |
| Zone géographique | Province de Chefchaouen, Maroc |

---

## Objectifs

L’objectif principal de RURALINK est de faciliter la prise de décision fondée sur les données dans le domaine du développement rural et de l’aide sociale.

La plateforme vise à :

- Identifier et classer les douars selon leurs conditions d’accessibilité physique.
- Offrir une vue d’ensemble du territoire à travers des cartes interactives et des tableaux analytiques.
- Élaborer un indice d’accessibilité permettant de repérer les localités potentiellement défavorisées.
- Aider les donateurs et les organismes à identifier les zones où une assistance peut être nécessaire.
- Permettre aux habitants et aux acteurs locaux de déclarer les besoins de leur communauté.
- Faciliter la coordination, la planification et le suivi des interventions.
- Rendre les informations territoriales plus accessibles grâce à un assistant basé sur l’intelligence artificielle.

---

## Fonctionnalités principales

### 1. Exploration territoriale

Une interface interactive permettant d’explorer les 792 douars couverts par le projet.

- Carte géographique interactive.
- Tableaux de données structurés.
- Exploration par commune et par cercle administratif.
- Indicateurs d’accessibilité.
- Explication de la méthodologie de calcul de l’indice.
- Informations relatives aux précipitations et aux alertes.

### 2. Indice d’accessibilité

Un pipeline dédié au traitement des données et au calcul d’un indice permettant d’évaluer et de classer les douars selon leurs conditions d’accessibilité physique.

Cet indice fournit une méthode structurée pour comparer les localités et identifier les éventuelles difficultés d’accès.

La plateforme signale également les limites liées aux distances estimées et aux positions géographiques approximatives.

### 3. Déclaration des besoins des communautés

Les habitants et les acteurs locaux peuvent créer un compte et déclarer les besoins associés à leur douar.

Chaque déclaration comprend :

- L’identification du douar.
- Le type d’aide demandé.
- Le niveau d’urgence (de 1 à 5).
- Le nombre de personnes concernées.
- Une description du besoin.

Les utilisateurs peuvent ensuite suivre l’évolution de leurs déclarations.

### 4. Gestion des aides et des interventions

Une interface dédiée aux donateurs, bénévoles, associations et autres organismes d’aide.

Elle leur permet de :

- Consulter les besoins déclarés.
- Prendre en charge un besoin existant.
- Planifier une intervention.
- Suivre l’avancement de l’intervention.
- Marquer une intervention comme réalisée ou annulée.

Les interventions suivent un cycle de vie structuré :

`Planifiée → En cours → Réalisée`

Le système conserve un historique des changements de statut.

### 5. Assistant basé sur l’intelligence artificielle

RURALINK intègre un assistant conversationnel utilisant l’API Gemini de Google.

Cet assistant constitue un moyen supplémentaire d’interagir avec la plateforme et d’accéder aux informations.

### 6. Comptes utilisateurs et sécurité

La plateforme propose des espaces distincts pour les personnes qui déclarent des besoins et celles qui apportent une aide.

Les mécanismes de sécurité comprennent :

- Hachage des mots de passe avec scrypt et des sels individuels.
- Jetons de session aléatoires dont seule l’empreinte est stockée.
- Limitation du nombre de tentatives de connexion.
- Limitation du nombre de requêtes par adresse IP.
- Expiration des sessions et option de connexion persistante.
- Protection des coordonnées personnelles, qui ne sont pas affichées publiquement aux aidants.

---

## Données et méthodologie

Le traitement des données et le calcul de l’indice sont réalisés à travers un pipeline dédié développé en Python.

Le projet exploite des données territoriales afin de produire des indicateurs structurés, consultables depuis l’application web.

### Chaîne de traitement des données

1. **Collecte des données :** rassemblement et organisation des jeux de données territoriales.
2. **Préparation des données :** traitement et structuration des fichiers CSV bruts.
3. **Analyse des données :** calcul des indicateurs utilisés pour évaluer l’accessibilité.
4. **Indexation :** application des algorithmes d’indexation et des paramètres associés.
5. **Génération des données :** production de jeux de données structurés aux formats JSON et JavaScript.
6. **Visualisation :** intégration des résultats générés dans l’application web.

Les algorithmes d’indexation et leurs paramètres sont centralisés dans :

`pipeline/indexation.py`

Les résultats sont reproductibles grâce à l’utilisation d’une graine aléatoire fixe.

### Qualité et fiabilité des données

Les données géographiques et les distances calculées présentent différents niveaux de précision.

Les limites actuellement documentées sont les suivantes :

- **164 douars**, représentant 14 864 habitants, disposent de distances estimées.
- **336 positions géographiques** sont approximatives, sur la base d’une correspondance de noms avec OpenStreetMap.
- **456 positions géographiques** sont exactes.

Ces limites sont signalées afin de ne pas présenter des estimations comme des mesures parfaitement précises.

**Points méthodologiques à prendre en compte :**

- L’accessibilité physique ne reflète pas nécessairement la qualité ou la disponibilité des services publics.
- Les pondérations, les seuils et les formules de priorisation reposent sur des choix méthodologiques.
- Les résultats doivent être interprétés en complément de vérifications sur le terrain et des retours des acteurs locaux.

---

## Technologies utilisées

| Composant | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js |
| Base de données | SQLite |
| Traitement des données | Python |
| Analyse des données | NumPy, Pandas, SciPy, Scikit-learn |
| Visualisation géographique | Leaflet, OpenStreetMap |
| Intégration IA | Google Gemini API |
| Cartographie (optionnelle) | Google Maps |
| Itinéraires (optionnel) | Google Routes API |

---

## Architecture du projet

Le projet est organisé en modules distincts dédiés au traitement des données, au frontend, aux services backend et à la gestion de la base de données.

```text
RURALINK/
│
├── index.html
├── css/
├── js/
├── assets/
├── vendor/
│   └── leaflet/
│
├── data/
│   └── raw/
│
├── pipeline/
│   ├── indexation.py
│   ├── build_data.py
│   └── make_figures.py
│
├── server/
│   ├── server.js
│   ├── auth.js
│   ├── db.js
│   └── demo.js
│
├── database/
│   └── schema.sql
│
├── docs/
│
├── archive/
│
├── .env.example
├── package.json
└── README.md
```

### Rôle des principaux dossiers et fichiers

| Dossier / Fichier | Description |
|---|---|
| `index.html` | Point d’entrée principal de l’application web |
| `css/` | Feuilles de style de l’application |
| `js/` | Modules JavaScript du frontend |
| `assets/` | Images et ressources visuelles |
| `data/` | Jeux de données traités et résultats analytiques |
| `data/raw/` | Fichiers CSV sources |
| `pipeline/` | Pipeline Python de traitement et d’indexation |
| `server/` | Serveur backend, authentification et opérations sur la base de données |
| `database/` | Schéma et stockage SQLite |
| `docs/` | Documentation du projet et guides de déploiement |
| `archive/` | Anciens composants et éléments non utilisés |

---

## Installation et configuration

### Prérequis

- Node.js (version LTS).
- npm.
- Python 3 (uniquement pour régénérer les jeux de données analytiques).
- Une clé API Google Gemini (facultative, pour l’assistant IA).

### 1. Cloner le dépôt

```bash
git clone <URL_DE_VOTRE_DEPOT>
cd ruralink
```

### 2. Installer les dépendances

```bash
npm install
```

### 3. Configurer les variables d’environnement

Créer un fichier `.env` à la racine du projet.

```env
PORT=3000
GEMINI_API_KEY=votre_cle_api_gemini
```

Les autres options de configuration sont les suivantes :

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Clé API Gemini (facultative) |
| `GEMINI_MODEL` | Modèle IA principal |
| `GEMINI_FALLBACK_MODEL` | Modèle IA de secours |
| `PORT` | Port de l’application (3000 par défaut) |
| `RURALINK_ADMIN_CODE` | Active l’export CSV protégé |
| `GOOGLE_ROUTES_KEY` | Intégration facultative des distances routières et du calcul d’itinéraires |
| `SMTP_HOST` | Adresse du serveur SMTP |
| `SMTP_PORT` | Port du serveur SMTP |
| `SMTP_USER` | Nom d’utilisateur SMTP |
| `SMTP_PASS` | Mot de passe SMTP |
| `SMTP_FROM` | Adresse d’expédition des e-mails |
| `DB_FILE` | Emplacement personnalisé facultatif de la base SQLite |
| `RURALINK_DEMO` | Définir à `0` pour désactiver la création des comptes de démonstration |

L’assistant IA nécessite une clé API Gemini. Le reste de l’application peut fonctionner sans cette clé.

### 4. Lancer l’application

```bash
npm start
```

Ouvrir ensuite le navigateur à l’adresse :

```text
http://localhost:3000
```

La base de données SQLite est créée automatiquement lors du premier lancement.

---

## Comptes de démonstration

Deux comptes de démonstration sont automatiquement créés lors du premier lancement.

| Type de compte | Adresse e-mail | Mot de passe |
|---|---|---|
| Aidant | aidant@demo.ma | Demo1234 |
| Habitant | habitant@demo.ma | Demo1234 |

### Parcours de démonstration conseillé

1. Se connecter avec le compte habitant.
2. Déclarer un besoin pour une communauté.
3. Se déconnecter et accéder au compte aidant.
4. Sélectionner le besoin déclaré et le prendre en charge.
5. Démarrer l’intervention.
6. Marquer l’intervention comme réalisée.
7. Revenir au compte habitant et vérifier la mise à jour du statut.

Ces identifiants sont destinés uniquement aux démonstrations locales.

Pour réinitialiser la base de données locale, arrêter le serveur et supprimer le fichier :

`database/ruralink.db`

Pour désactiver la création automatique des comptes de démonstration, ajouter dans `.env` :

```env
RURALINK_DEMO=0
```

---

## Régénération des données analytiques

Pour régénérer les jeux de données et les résultats analytiques, installer les dépendances Python :

```bash
pip install numpy pandas scipy scikit-learn matplotlib playwright
```

### Exécuter le pipeline de traitement

```bash
python pipeline/build_data.py
```

### Générer les figures

```bash
python pipeline/make_figures.py
```

### Générer la documentation PDF

```bash
playwright install chromium
python docs/build_pdf.py
```

Les paramètres d’indexation, notamment les pondérations et les seuils, peuvent être modifiés dans :

```text
pipeline/indexation.py
```

Le pipeline utilise une graine aléatoire fixe afin de garantir la reproductibilité des résultats.

---

## Limites et perspectives

RURALINK est conçu pour soutenir l’analyse territoriale et la coordination des interventions d’aide. Certaines limites doivent toutefois être prises en considération :

- Certaines positions géographiques et distances sont estimées plutôt qu’exactes.
- L’accessibilité physique ne mesure pas directement la qualité des infrastructures ou des services locaux.
- La méthodologie de priorisation dépend des indicateurs, des pondérations et des seuils retenus.
- La fiabilité des besoins déclarés dépend des informations fournies par les utilisateurs.
- La plateforme doit être complétée par des vérifications sur le terrain et par les retours des acteurs locaux.

Ces considérations sont essentielles pour interpréter les résultats de manière responsable et orienter les évolutions futures du projet.

---

## Contexte du projet — Datathon Data-Territoires 2026

RURALINK a été développé dans le cadre du **Datathon Data-Territoires 2026**, organisé par le **Haut-Commissariat au Plan (HCP)** au Maroc.

Le projet explore la manière dont les données territoriales, les méthodes d’analyse et les technologies numériques peuvent contribuer à une meilleure compréhension des défis locaux et soutenir une prise de décision plus éclairée en matière de développement rural.

**Page officielle du Datathon :**  
https://www.hcp.ma/region-tanger/Datathon-Data-Territoires-2026_a804.html

---

## Remerciements

Nous remercions le Haut-Commissariat au Plan (HCP) pour l’organisation du Datathon Data-Territoires 2026 et pour cette occasion d’explorer des approches innovantes en matière d’analyse des données territoriales.

Nous remercions également les communautés open source et les ressources de données géographiques qui contribuent au développement de ce projet.

---

<p align="center">
  <strong>RURALINK</strong><br>
  <em>Des données territoriales à l’action concrète.</em>
</p>
