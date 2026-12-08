# Fisher Fans — Devoir 1 : compréhension du cahier des charges

**Équipe :** Benoît, Maximillien, Clément\
**Référence :** cahier des charges Fisher Fans, Laurent Pastorelli, 23 pages\
**Dépôt du groupe :** [benoit-bremaud/fisher-fans-api](https://github.com/benoit-bremaud/fisher-fans-api)\
**Remise :** Moodle, 10 décembre 2026 à 16h45

**Cadre retenu :** conformément à la consigne orale du professeur, le CDC est appliqué tel quel. Un numéro de permis est requis pour enregistrer **tout** bateau (BF27) ; une sortie ne peut être créée qu'avec un bateau enregistré appartenant à l'organisateur (BF26) ; **propriétaire = organisateur = capitaine**. Par convention d'équipe, la capacité totale à bord est plafonnée à 12 personnes, capitaine compris. Le détail figure dans [les règles retenues](docs/05-regles-retenues.md).

---

## 1. Identification des tâches à réaliser

**Méthode :** couvrir BF1–BF27, BN1–BN8 et les annexes du CDC sans modifier les règles de permis, de propriété et d'organisation retenues par le groupe. La création d'une sortie nécessite un bateau possédé par l'organisateur (BF26) ; l'enregistrement d'un bateau nécessite un numéro de permis renseigné dans le profil (BF27).

| Axe | Travaux | Exigences CDC | Dépendances |
|---|---|---|---|
| T01 — Analyse et décisions | Lire le CDC ; recenser les BF/BN ; consigner les règles retenues et les ambiguïtés restantes ; questions au professeur | Tous | Aucune |
| T02 — Modèle des ressources | Diagramme des ressources, cardinalités, attributs, clés et contrôle `organisateur_id = proprietaire_id` | BF2, BF26–BF27, annexes 1–5 | T01 |
| T03 — Dépôt et socle API | Dépôt GitHub commun, branches et Pull Requests ; installation du socle technique avec le framework retenu en T12 (Laravel est l'orientation privilégiée) : base SQL, API `/api/v1`, JSON, HTTPS local, CI | BN1–BN5 | T01 (dépôt) ; T12 (socle) |
| T04 — Utilisateurs et accès | Inscription, authentification, profil, édition, suppression/anonymisation, filtrage | BF1, BF3, BF8, BF13, BF19–BF20, BN6 | T02, T03, T11 |
| T05 — Bateaux | CRUD (annexe 2), possession, numéro de permis obligatoire **pour tout bateau**, capacité passagers 0–11, recherche par localisation | BF4, BF9, BF14, BF19, BF21, BF24, BF27 | T04 |
| T06 — Sorties | CRUD, vérification du bateau enregistré et appartenant au créateur, capitaine = propriétaire = organisateur, dates et récurrence | BF5, BF10, BF15, BF22, BF26, annexe 3 | T05 |
| T07 — Réservations | Création, modification, suppression ; prix et places ; contrôle des places disponibles et des accès concurrents | BF6, BF11, BF17, BF23, annexe 4 | T06 |
| T08 — Carnets de pêche | Création du carnet ; ajout de pages/captures (opération non décrite explicitement par un BF, voir Q08) ; consultation ; modification des pages ; suppression des pages ; contrôle de propriété | BF7, BF12, BF16, BF18–BF19, annexe 5 | T04 |
| T09 — Recherches et erreurs | Filtres combinables sur utilisateurs, bateaux, sorties et réservations ; bounding box ; erreurs métier | BF19–BF25 | T04–T08 |
| T10 — Qualité et livraison | Tests internes pendant le développement, sécurité, RGPD, performances, documentation de l'API, support de soutenance | BN3–BN8, livrables | Transversal |
| T11 — Spécification OpenAPI 3.1 (devoir 2) | Rédaction du contrat de l'API en YAML : ressources, endpoints, paramètres, schémas de requête et de réponse, erreurs, tags | Tous les BF, livrables | T01, T02 |
| T12 — Comparaison et choix du framework (devoir 3) | Étude d'au moins cinq frameworks REST ; matrice avantages/inconvénients ; évaluation par rapport aux besoins de Fisher Fans ; justification écrite du choix final | BN1–BN8 | T01 |
| T13 — Scripts de recette client (devoir 4) | Choix de l'outil d'exécution automatique des tests ; scripts de recette pour BF1 à BF7, BF9, BF14, BF21 et BF24 à BF27 ; BN1, BN4 et BN5 vérifiés manuellement lors de la recette. Ces scripts sont distincts des tests internes de T10 | BF1–BF7, BF9, BF14, BF21, BF24–BF27, BN1, BN4, BN5 | T11 (rédaction) ; T04–T09 (exécution) |

**Chemin critique :** T01 → T02 → T11 et T12 (en parallèle) → T03 → T04 → T05 → T06 → T07. Les carnets de pêche (T08), les tests internes, la documentation (T10) et la rédaction des scripts de recette (T13) avancent en parallèle du développement dès que leurs prérequis sont disponibles.

**Validation fonctionnelle ciblée :** aucun bateau créé sans permis renseigné ; aucune sortie sans bateau possédé ; aucune sortie organisée par un autre utilisateur que le propriétaire du bateau ; aucune capacité supérieure à 12 personnes à bord (1 capitaine + 11 passagers au maximum).

**Reste à préciser :** occurrences des sorties récurrentes, tarif global, modifications et annulations, droits d'accès, conservation des données après suppression (voir [les questions au professeur](#4-liste-des-questions-à-poser)).

---

## 2. Répartition des tâches

| Membre | Pour le devoir 1 | Développement principal prévu | Relecture par un autre membre |
|---|---|---|---|
| **Benoît** | Contrôler utilisateurs et bateaux dans le diagramme et relever les exigences des annexes 1–2 ; documenter BF27 sans exception et le plafond de capacité | Socle technique, comptes et authentification, bateaux et permissions | Maximillien relit le module bateaux ; Clément vérifie les règles de capacité |
| **Maximillien** | Contrôler les sorties, la récurrence et l'annexe 3 ; vérifier la règle propriétaire = organisateur = capitaine ; revoir les cardinalités | Sorties, occurrences et carnets de pêche | Clément relit sorties et récurrence ; Benoît relit le carnet |
| **Clément** | Assembler les quatre documents ; maintenir le diagramme Mermaid ; traiter les réservations et l'annexe 4, les questions et le rendu | Réservations, filtres géographiques, intégration, OpenAPI, documentation et recette | Benoît relit les réservations ; Maximillien relit le diagramme |

### Actions collectives pour le devoir

1. Vérifier que `SORTIE.organisateur_id == BATEAU.proprietaire_id` et que le capitaine **n'est pas une entité distincte**.
2. Vérifier BF27 : permis obligatoirement renseigné **avant** l'enregistrement de tout bateau, canoë compris ; BF26 : bateau enregistré et possédé avant toute sortie.
3. Vérifier la convention de l'équipe : au plus **12 personnes à bord**, dont **1 capitaine**, donc au plus **11 places passagers**.
4. Valider ensemble les cardinalités et la modélisation des occurrences datées.
5. Relire les questions ouvertes et rendre les quatre éléments demandés.

### Fonctionnement Git

- **Dépôt unique :** `benoit-bremaud/fisher-fans-api`.
- **Branches séparées :** une branche par fonctionnalité ou par issue (par exemple `feature/auth-boats`, `feature/trips-log`, `feature/bookings-search`).
- **Pull Requests :** relecture croisée ; mise à jour du diagramme et des règles retenues lorsqu'une décision est documentée.
- **Intégration :** chaque membre écrit les tests et la documentation de son module ; la spécification OpenAPI et la recette finale sont relues par les trois membres.

> Les tâches T11 à T13 (devoirs 2, 3 et 4) sont des travaux collectifs. Leur répartition détaillée sera décidée à l'approche de chaque devoir, en s'appuyant sur les responsabilités ci-dessus.

---

## 3. Diagramme de relation entre les ressources

**Éditeur :** [Mermaid Live — diagramme modifiable](https://mermaid.live/edit#pako:eNqdVttu2zAM_RXDz-0P5C3LvK3Y0Ba57GmAwMhMIsyWVIoKWqT999Gx08aRvXbzQxCLpESdQx76kGtXYj7JkT4b2BLUv2wmz2p58-NmMV0Wq3n2_Hx97Q7ZJ3mbrrJJ5l0IWOKo4-JuvrwpxNHRFqwJqJCVN5XjLqbb6dIdA6vIpmoivIvUOnfmxvn5kN3NZqv5vLidFeo1TjvLBi23_qlHd868WBTzn9Plzd2tBBFqZ3j0Dn1n3GxQcxy78nM2m85vi6W6L2bfmoxKPEuoZ-u2v59-LVRr6F0gPeDQLjWPsZyZMrv__rYUmIzdZtbVyZon7C2XwHj8URZMCGA1JjFYg6myVXoAY4V-52waAiWhlEOy3pSVsBgYqsS2N1WVRlRgtxFDesIeGEhFSjeysUZyyiPVJoxZIYRIg9eV5DjyEJoqOG2Q0xB-8qhAs9mbAWswhDyWB-nW8tJrgr_z2yx5cp4kGZDNldi_fIz_EoMm49k4m9hqoIeI_WPAWkS1gTUZDYNRUgDsBnk4otKyoAgf4gAZR5e1lB_EtOwkwmMtHXAWV6I2NVSZhthko_AkCKeENXjQwoLywjBskYKq4bHvI8CsBTXtot6JS5qWd8QKmEHvMD27EiA4lkMWZ7cXphO2AhKZcAHhKc7HrveU3vfKodOq98uhE1VBMtJlOTT2FuORQpHrUJqysRtH9THjoDzJn4ehRjxSGAQwM9IX0qZmM0jAG0VNNbuAA0RLkT--sfwypubvI9SmeIlAI31s6k4Dd3IQqhLX5_0_5LIxtpfQ-WD4AFlaRxIh1jhEVTvsRpk8YVeBHsWLnQhsglpv5PyPwlydZkC34fm8en8_DWRl5I9qlcwF6YJ_Uhjt6kYfmgxTJGRZBorS9QBIzpRB_d6m08ZgFMnqt_3riLwwrJ2rEKx8NFRvQiHQ5Fe5SLsMzTKfHHLeiYbJp1SJG4gV5y9XuWiXWzxZnU-YIl7l0Tfbd19a7eLLH_jc9mI)\
**Source :** [`docs/03-diagramme-ressources.mmd`](docs/03-diagramme-ressources.mmd) — justification détaillée des cardinalités dans [`docs/03-relations-ressources.md`](docs/03-relations-ressources.md)

```mermaid
erDiagram
    UTILISATEUR ||--o{ BATEAU : possede
    UTILISATEUR ||--o{ SORTIE : organise_et_pilote
    BATEAU ||--o{ SORTIE : est_utilise_pour
    SORTIE ||--|{ OCCURRENCE_SORTIE : contient
    OCCURRENCE_SORTIE ||--o{ RESERVATION : recoit
    UTILISATEUR ||--o{ RESERVATION : effectue
    UTILISATEUR ||--o| CARNET_PECHE : detient
    CARNET_PECHE ||--o{ PAGE_CARNET : contient

    UTILISATEUR {
        int id PK
        string nom
        string prenom
        date date_naissance
        string email UK
        string telephone
        string adresse
        string code_postal
        string ville
        string langues
        string avatar_url
        string numero_permis
        string numero_assurance
        string statut
        string nom_societe
        string type_activite
        string siret
        string numero_rc
    }
    BATEAU {
        int id PK
        int proprietaire_id FK
        string nom
        string description
        string marque
        int annee_fabrication
        string photo_url
        string type_permis_requis
        string type_bateau
        string equipements
        decimal caution_eur
        int capacite_passagers_max
        int nombre_couchages
        string port_attache
        decimal latitude
        decimal longitude
        string motorisation
        decimal puissance_cv
    }
    SORTIE {
        int id PK
        int organisateur_id FK
        int bateau_id FK
        string titre
        string informations_pratiques
        string type_sortie
        string type_tarif
        int nombre_passagers_proposes
        decimal prix_eur
    }
    OCCURRENCE_SORTIE {
        int id PK
        int sortie_id FK
        datetime date_heure_debut
        datetime date_heure_fin
    }
    RESERVATION {
        int id PK
        int occurrence_id FK
        int utilisateur_id FK
        int nombre_places
        decimal prix_total_eur
    }
    CARNET_PECHE {
        int id PK
        int proprietaire_id FK,UK
    }
    PAGE_CARNET {
        int id PK
        int carnet_id FK
        string nom_poisson
        string photo_url
        string commentaire
        decimal taille_cm
        decimal poids_kg
        string lieu_peche
        date date_peche
        boolean relache
    }
```

**Invariant à contrôler :** `SORTIE.organisateur_id == BATEAU.proprietaire_id`. Cette personne est aussi le capitaine, sans entité séparée. **BF27 :** permis renseigné dans le profil pour tout bateau. **Capacité :** 12 personnes maximum à bord dont 1 capitaine, donc 11 places passagers au maximum, et jamais plus que la capacité réelle du bateau. `OCCURRENCE_SORTIE` est une hypothèse de modélisation qui relie les dates des sorties récurrentes aux réservations ; ce n'est pas une exigence supplémentaire. `langues` et `equipements` sont des listes de valeurs dont le stockage sera choisi à l'implémentation.

**Valeurs autorisées par le CDC** (attributs typés `string` dans le diagramme) :

| Attribut | Valeurs autorisées | Source |
|---|---|---|
| `UTILISATEUR.statut` | particulier, professionnel | Annexe 1 |
| `UTILISATEUR.type_activite` | location, guide de pêche | Annexe 1 |
| `BATEAU.type_permis_requis` | côtier, fluvial | Annexe 2 |
| `BATEAU.type_bateau` | open, cabine, catamaran, voilier, jet-ski, canoë | Annexe 2 |
| `BATEAU.equipements` (liste) | sondeur, vivier, échelle, GPS, porte-cannes, radio VHF | Annexe 2 |
| `BATEAU.motorisation` | diesel, essence, aucun | Annexe 2 |
| `SORTIE.type_sortie` | journalière, récurrente | Annexe 3 |
| `SORTIE.type_tarif` | global, par personne | Annexe 3 |

Le choix oui/non de l'annexe 5 (« poisson relâché ? ») est représenté par le booléen `PAGE_CARNET.relache`.

---

## 4. Liste des questions à poser

| ID | Thème | Référence | Question |
|---|---|---|---|
| Q01 | Périmètre | Page 10, BF2, annexe 4 | La location d'un bateau entier, mentionnée dans la présentation du projet, doit-elle être implémentée indépendamment des réservations de places sur les sorties de pêche ? |
| Q02 | Sorties | Annexes 3 et 4 | Une sortie récurrente correspond-elle à plusieurs créneaux définis par l'organisateur, chaque réservation étant associée à un créneau précis ? |
| Q03 | Réservations | Annexes 3 et 4 | Lorsque le type de tarif d'une sortie est global, comment doit être calculé le prix total d'une réservation ? S'agit-il du prix de la sortie entière ou d'un montant à répartir entre les participants ? |
| Q04 | Données | BF8–BF11, BN6 | Lorsqu'un utilisateur, un bateau ou une sortie est supprimé, que doivent devenir les sorties et réservations associées ? Quelles données doivent être conservées ou anonymisées ? |
| Q05 | Droits d'accès | BF1, BF8–BF23 | Un utilisateur authentifié peut-il consulter les réservations et carnets de pêche des autres utilisateurs ? Quelles données personnelles doivent être consultables et utilisables comme critères de recherche ? Les modifications et suppressions sont-elles réservées aux propriétaires des ressources ? |
| Q06 | Réservations | BF6, BF17 | Un utilisateur peut-il effectuer plusieurs réservations pour un même créneau de sortie ? |
| Q07 | Sorties et réservations | BF10, BF11, BF15, BF17 | Quelles modifications sont autorisées sur une sortie possédant déjà des réservations ? Que deviennent les réservations si la date, le prix ou la capacité de la sortie est modifié ? |
| Q08 | Carnet de pêche | BF7, BF12, annexe 5 | Un utilisateur possède-t-il un seul carnet de pêche ? Le carnet doit-il être créé explicitement ? L'API doit-elle également proposer une opération permettant d'ajouter de nouvelles pages ? |
| Q09 | Carnet de pêche | BF16, BF18 | Les besoins BF16 et BF18 correspondent-ils à la même opération de modification d'une page du carnet de pêche ? |
| Q10 | Utilisateurs | Annexe 1 | Le statut professionnel implique-t-il des fonctionnalités ou des permissions supplémentaires, ou uniquement des informations complémentaires dans le profil utilisateur ? |
| Q11 | Données | Annexes 1 à 5 | En dehors des formats explicitement indiqués dans les annexes, existe-t-il des contraintes particulières concernant les champs obligatoires, facultatifs ou uniques ? |
| Q12 | Évaluation | BN7, BN8 | Existe-t-il des objectifs chiffrés ou des conditions de test attendues pour démontrer la conformité de l'API aux exigences de performance et de montée en charge ? |
| Q13 | Cohérence des règles | BF13, BF14, BF26, BF27 | Si un utilisateur retire son numéro de permis après avoir enregistré un bateau, celui-ci doit-il rester utilisable ? Si la capacité d'un bateau est réduite, que doivent devenir les sorties et réservations existantes qui dépassent cette nouvelle capacité ? |

**Points traités en interne**, sans être présentés comme validés par le professeur :

- format des erreurs JSON et codes d'erreur métier (BF25) ;
- traitement des cas limites de la recherche par bounding box (BF24) ;
- organisation technique de l'inscription et de l'authentification (BF1, BF3) ;
- chevauchement de deux sorties utilisant le même bateau ;
- possibilité pour un organisateur de réserver sa propre sortie.
