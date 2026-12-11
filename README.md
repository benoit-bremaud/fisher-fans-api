# Fisher Fans API

API de l'application mobile fictive **Fisher Fans**, réalisée pour le projet de groupe du cours Web Services (Ynov, M2, 2026-2027).

Fisher Fans permet à des passionnés de pêche en mer de proposer des sorties de pêche sur leur bateau, de réserver des places sur ces sorties et de tenir un carnet de leurs captures. Le projet est pédagogique : le cahier des charges (CDC) du professeur fait référence, complété par les décisions consignées dans le [devoir 2](docs/devoir2/DEVOIR2_QUESTION.md).

## Objectif

Concevoir, spécifier, développer et tester une API REST privée, au format JSON, servie en HTTPS et versionnée (`/api/v1`). Le rendu final (code, spécification OpenAPI, documentation et support de soutenance) est attendu pour la **soutenance du 19 mars 2027** ; seul le dernier commit avant cette date compte.

## Fonctionnalités prévues (V1)

- **Comptes :** inscription, authentification par JWT (Bearer Token), profil particulier ou professionnel, modification, suppression avec anonymisation (RGPD).
- **Bateaux :** enregistrement, modification, suppression, photos multiples, équipements standard ou personnalisés, recherche par zone géographique (bounding box). Permis exigé selon la motorisation.
- **Sorties de pêche :** création par le propriétaire du bateau, dates ponctuelles ou règles de récurrence, tarif global ou par personne, places proposées.
- **Réservations :** réservation de plusieurs places sur une date précise, contrôle des places disponibles (premier arrivé, premier servi).
- **Carnet de pêche :** un carnet global par utilisateur, dont chaque page décrit une capture.
- **Recherche :** filtres cumulables sur les utilisateurs, bateaux, sorties et réservations ; listes paginées de 10 à 25 éléments.

## Périmètre actuel

| Inclus | Exclu |
|---|---|
| Utilisateurs, bateaux, équipements, photos, sorties, récurrences, réservations, carnet de pêche | Location autonome de bateaux (abandonnée, Q17) |
| Format d'erreur JSON commun (`code`, `message`) | Tests de charge et objectifs chiffrés de performance (Q19) |
| HTTPS | Vérification externe du SIRET (envisagée en V2, Q14) |
| | Validation des réservations par l'organisateur (envisagée en V2, Q11) |

Deux questions restent ouvertes : les filtres combinables et les limites de la recherche géographique (Q5), et la validation des types de bateaux et motorisations ajoutés par l'équipe (Q13).

## Structure du dépôt

```text
fisher-fans-api/
├── README.md                         Présentation du projet (ce fichier)
├── openapi.yaml                      Spécification OpenAPI 3.2 (livrable du devoir 2)
├── redocly.yaml                      Configuration du validateur OpenAPI
└── docs/
    ├── class-diagram.md              Diagramme de classes, règles métier, choix de modélisation
    ├── diagrams/
    │   └── class-diagram.mmd         Source Mermaid du diagramme de classes
    ├── devoir1/                      Archive du devoir 1
    │   ├── README.md                 Index et évolutions depuis le devoir 1
    │   ├── Fisher_Fans_Devoir_1_Maximilian_Benoit_Clement.pdf   Rendu officiel
    │   ├── DEVOIR_1.md               Synthèse du brouillon
    │   └── brouillon/                Documents de travail préparatoires
    └── devoir2/
        └── DEVOIR2_QUESTION.md       Questions, réponses et décisions métier (référence)
```

## Devoirs

| Devoir | Objet | Échéance | Documents |
|---|---|---|---|
| 1 | Compréhension du CDC : tâches, répartition, diagramme, questions | 20 novembre 2026 | [Index du devoir 1](docs/devoir1/README.md), [rendu PDF](docs/devoir1/Fisher_Fans_Devoir_1_Maximilian_Benoit_Clement.pdf) |
| 2 | Spécification de l'API en OpenAPI 3.2 | 15 janvier 2027, 16 h 45 | [`openapi.yaml`](openapi.yaml), [questions et décisions](docs/devoir2/DEVOIR2_QUESTION.md) |
| 3 | Comparaison de frameworks REST et justification du choix | 15 janvier 2027 | À venir |
| 4 | Scripts de test pour la recette | 18 mars 2027 | À venir |

**Sources de vérité :** les décisions du devoir 2 priment ; le CDC s'applique pour tout ce qu'elles ne modifient pas ; les documents du devoir 1 sont des archives. Le CDC n'est pas versionné dans ce dépôt.

## Diagramme de classes

Le modèle métier est décrit dans [`docs/class-diagram.md`](docs/class-diagram.md) : diagramme Mermaid (affiché directement par GitHub), correspondance avec les schémas OpenAPI, règles métier, choix de modélisation et points ouverts. La source modifiable est [`docs/diagrams/class-diagram.mmd`](docs/diagrams/class-diagram.mmd).

## Spécification OpenAPI

[`openapi.yaml`](openapi.yaml), à la racine du dépôt, est le livrable principal du devoir 2. Il décrit 46 opérations réparties en 8 tags (authentification, utilisateurs, bateaux, équipements, sorties, occurrences, réservations, carnet de pêche), avec paramètres, corps de requête, réponses, exemples et schémas réutilisables. Chaque règle tranchée renvoie à sa question du devoir 2 (« Qn »).

Conventions du contrat :

- **Ressources d'un utilisateur (BF19) :** `/users/{userId}/boats`, `/fishing-trips`, `/bookings` et `/journal-entries`. Les collections `/boats`, `/fishing-trips` et `/bookings` servent à la recherche multicritère (BF20 à BF24).
- **Création, modification, représentation :** chaque ressource a un schéma de réponse, un schéma `…Input` (création) et un schéma `…Update` (modification partielle, `PATCH`). Les schémas d'entrée refusent les propriétés inconnues : le client ne peut pas imposer un identifiant, un propriétaire ou un `totalPrice`.
- **Listes :** toutes paginées (`page`, `perPage` entre 10 et 25), au format `{ data, pagination }`.
- **Valeurs absentes :** dans les réponses, un champ facultatif est présent avec la valeur `null`.

Validation :

```bash
npx @redocly/cli@2 lint openapi.yaml
```

Le document est valide (vérifié avec Redocly CLI 2.90.0). Il reste deux avertissements de style assumés : serveur `localhost` et absence de licence. [`redocly.yaml`](redocly.yaml) désactive un faux positif de la règle `no-invalid-media-type-examples` sur les schémas conditionnels (`if`/`then`/`else`).

## État d'avancement

| Étape | État |
|---|---|
| Devoir 1 : analyse du CDC et modèle initial | Rendu |
| Devoir 2 : questions consolidées (17 répondues, 2 ouvertes) | Rédigé |
| Devoir 2 : spécification OpenAPI 3.2 | Rédigée, en relecture par l'équipe |
| Diagramme de classes aligné sur le devoir 2 | Fait (V3) |
| Devoir 3 : choix du framework | À faire |
| Développement de l'API | Non commencé (aucun code dans le dépôt) |
| Devoir 4 : scripts de test et recette | À faire |

## Organisation de l'équipe

| Membre | Responsabilité principale | Contribution transversale |
|---|---|---|
| **Clément** ([@yazii](https://github.com/yazii)) | Socle de l'API, authentification, utilisateurs et professionnels, accès et RGPD | Conventions communes, intégration, revue du modèle de données |
| **Maximilian** | Bateaux, photos, équipements, localisation, sorties et récurrences | Relations entre ressources, contrôles métier, scénarios de test |
| **Benoit** ([@benoit-bremaud](https://github.com/benoit-bremaud)) | Réservations, places, tarifs et carnet de pêche | Spécification OpenAPI, documentation, préparation de la recette |

Répartition issue du rendu du devoir 1. Le travail est centralisé dans ce dépôt unique : tickets, branches de développement et revues croisées entre membres.

## Planning

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Devoirs
    Devoir 1 - Compréhension du CDC      :d1, 2026-11-20, 2026-12-10
    Devoir 2 - Spécification OAS 3.2     :d2, 2026-12-10, 2027-01-15
    Devoir 3 - Choix du framework        :d3, 2026-12-11, 2027-01-15
    Devoir 4 - Scripts de test           :d4, 2027-02-25, 2027-03-18
    section Réalisation
    Développement de l'API               :dev, 2027-01-15, 2027-03-12
    Documentation et diapositives        :doc, 2027-03-01, 2027-03-18
    section Jalons
    Rendu et soutenance                  :milestone, 2027-03-19, 0d
```

## Choix techniques

Seuls sont arrêtés : API REST JSON, HTTPS, versionnement `/api/v1`, OpenAPI 3.2 et authentification JWT. **Le framework, la base de données et l'outillage de test ne sont pas encore choisis** : ils seront comparés et justifiés dans le devoir 3. Une base relationnelle et Laravel ont été évoqués comme pistes, sans validation.

## Règles du dépôt

Le dépôt est public : aucun secret, jeton, fichier `.env` ni donnée personnelle réelle ne doit y être versionné. Les exemples utilisent des données fictives.
