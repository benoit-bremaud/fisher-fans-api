# Fisher Fans : diagramme de classes UML (modèle métier)

**Source du diagramme :** [`diagrams/class-diagram.mmd`](diagrams/class-diagram.mmd). Le bloc ci-dessous en est une copie à l'identique ; modifiez d'abord le fichier `.mmd`, puis recopiez-le ici.
**Statut :** proposition de conception à relire par l'équipe, puis à valider avec le professeur sur les points listés au §7.
**Complète :** l'ERD du Devoir 1 ([`03-diagramme-ressources.mmd`](03-diagramme-ressources.mmd)) et les règles retenues ([`05-regles-retenues.md`](05-regles-retenues.md)).

## 1. Présentation

Ce diagramme décrit les **entités métier** de l'API Fisher Fans : utilisateurs (particuliers ou professionnels), bateaux, sorties de pêche et leurs dates, réservations, carnets de pêche et leurs pages. C'est un **modèle conceptuel** et non le schéma physique de la base de données :

- il ne contient ni contrôleurs, ni services, ni Form Requests, ni aucun autre composant Laravel ;
- il ne contient pas de méthodes CRUD : l'API expose ces opérations, mais elles n'appartiennent pas au modèle métier ;
- les clés étrangères ne figurent pas parmi les attributs. Une association UML **est** la référence. Le nom de colonne prévu est seulement rappelé entre parenthèses sur le libellé de l'association, pour faciliter le passage aux migrations ;
- les attributs multivalués (`langues`, `equipements`) restent des attributs ; le choix de leur stockage (colonne JSON ou table de liaison) relève du schéma physique ;
- les attributs dérivés (préfixe `/`) sont calculés et ne sont pas stockés.

### ⚠️ Limite des sources

**Le cahier des charges Fisher Fans (PDF de 23 pages) ne figure pas dans le dépôt**, ni ailleurs sur le poste de travail utilisé. Je n'ai donc pas pu relire moi-même le texte des 27 besoins fonctionnels (BF), des 8 besoins non fonctionnels (BN) et des 5 annexes.

Ce modèle s'appuie sur ce que l'équipe a extrait du CDC dans le dépôt : `DEVOIR_1.md`, `docs/03-relations-ressources.md` (correspondance avec les annexes 1 à 5), `docs/04-questions-professeur.md` et `docs/05-regles-retenues.md`. Les points qui en dépendent sont signalés par **[à vérifier dans le CDC]**. Les **valeurs des énumérations** en particulier ne figurent nulle part dans le dépôt : il faut les comparer aux annexes 1 et 2 avant toute implémentation (§4.3).

## 2. Diagramme

```mermaid
classDiagram
    direction TB

    %% =========================================================
    %% Fisher Fans : diagramme de classes UML (modèle métier)
    %% Source de vérité : docs/class-diagram.md (hypothèses, ambiguïtés)
    %% [PK] = identifiant ; les clés étrangères sont indiquées entre
    %% parenthèses sur le libellé des associations (aide au mapping).
    %% <<proposition>> = classe ajoutée par rapport aux annexes du CDC.
    %% =========================================================

    class Utilisateur {
        Long id [PK]
        String nom
        String prenom
        Date dateNaissance
        String email [unique]
        String telephone
        String adresse
        String codePostal
        String ville
        String[1..*] langues
        String avatarUrl [0..1]
        String numeroPermis [0..1]
        String numeroAssurance [0..1]
        StatutUtilisateur statut
        DateTime anonymiseLe [0..1]
    }

    class ProfilProfessionnel {
        <<proposition>>
        Long id [PK]
        String nomSociete
        TypeActivite typeActivite
        String numeroSiret
        String numeroRegistreCommerce
    }

    class Bateau {
        Long id [PK]
        String nom
        String description
        String marque
        Integer anneeFabrication
        String photoUrl [0..1]
        TypePermis typePermisRequis
        TypeBateau typeBateau
        Equipement[0..*] equipements
        Decimal montantCaution
        Integer capacitePassagersMax
        Integer nombreCouchages
        String portAttache
        Decimal latitude
        Decimal longitude
        Motorisation motorisation
        Integer puissanceCv [0..1]
    }

    class Sortie {
        Long id [PK]
        String titre
        String informationsPratiques
        TypeSortie typeSortie
        TypeTarif typeTarif
        Decimal prix
        Integer nombrePassagersProposes
    }

    class OccurrenceSortie {
        <<proposition>>
        Long id [PK]
        DateTime dateHeureDebut
        DateTime dateHeureFin
        Integer /placesRestantes
    }

    class Reservation {
        Long id [PK]
        Integer nombrePlaces
        Decimal prixTotal
    }

    class CarnetPeche {
        Long id [PK]
        Integer /nombrePages
    }

    class PageCarnet {
        Long id [PK]
        String nomPoisson
        String photoUrl [0..1]
        String commentaire [0..1]
        Decimal tailleCm
        Decimal poidsKg
        String lieuPeche
        Date datePeche
        Boolean relache
    }

    %% ---------------- Associations ----------------
    Utilisateur "1" *-- "0..1" ProfilProfessionnel : est complété par (utilisateur_id)
    Utilisateur "1" --> "0..*" Bateau : possède (proprietaire_id)
    Utilisateur "1" --> "0..*" Sortie : organise et pilote (organisateur_id)
    Sortie "0..*" --> "1" Bateau : utilise (bateau_id)
    Sortie "1" *-- "1..*" OccurrenceSortie : est planifiée en (sortie_id)
    Reservation "0..*" --> "1" OccurrenceSortie : porte sur (occurrence_sortie_id)
    Reservation "0..*" --> "1" Utilisateur : est effectuée par (utilisateur_id)
    Utilisateur "1" *-- "0..1" CarnetPeche : tient (proprietaire_id)
    CarnetPeche "1" *-- "0..*" PageCarnet : contient (carnet_peche_id)

    %% ---------------- Contraintes principales ----------------
    note for Sortie "C1 (BF26) : organisateur = bateau.proprietaire<br>C2 : nombrePassagersProposes <= bateau.capacitePassagersMax<br>C3 : JOURNALIERE => 1 occurrence ; RECURRENTE => 1..* occurrences"
    note for Bateau "C4 (BF27) : creation interdite si proprietaire.numeroPermis absent<br>C5 (convention equipe) : 0 <= capacitePassagersMax <= 11<br>(capitaine exclu, 12 personnes max a bord)"
    note for Reservation "C6 : somme des nombrePlaces par occurrence <= sortie.nombrePassagersProposes<br>C7 : prixTotal = prix x nombrePlaces si PAR_PERSONNE (GLOBAL : a clarifier)"

    %% ---------------- Énumérations ----------------
    class StatutUtilisateur {
        <<enumeration>>
        PARTICULIER
        PROFESSIONNEL
    }

    class TypeActivite {
        <<enumeration>>
        LOCATION
        GUIDE_DE_PECHE
    }

    class TypePermis {
        <<enumeration>>
        COTIER
        FLUVIAL
    }

    class TypeBateau {
        <<enumeration>>
        OPEN
        CABINE
        CATAMARAN
        VOILIER
        JET_SKI
        CANOE
    }

    class Equipement {
        <<enumeration>>
        SONDEUR
        VIVIER
        ECHELLE
        GPS
        PORTE_CANNES
        RADIO_VHF
    }

    class Motorisation {
        <<enumeration>>
        DIESEL
        ESSENCE
        AUCUNE
    }

    class TypeSortie {
        <<enumeration>>
        JOURNALIERE
        RECURRENTE
    }

    class TypeTarif {
        <<enumeration>>
        GLOBAL
        PAR_PERSONNE
    }
```

**Conventions de lecture**

| Notation | Signification |
|---|---|
| `[PK]` | Identifiant de l'entité |
| `[unique]` | Valeur unique dans tout le système |
| `[0..1]` | Attribut facultatif (en l'absence de mention, l'attribut est obligatoire) |
| `Type[1..*]`, `Type[0..*]` | Attribut multivalué |
| `/attribut` | Attribut dérivé, calculé et non stocké |
| `«proposition»` | Classe absente des annexes, ajoutée comme proposition de conception |
| `*--` (losange plein) | Composition : la partie n'existe pas sans le tout et disparaît avec lui |
| `-->` | Association navigable |
| `(xxx_id)` sur une association | Clé étrangère prévue dans le schéma physique |
| Notes C1 à C7 | Contraintes métier détaillées au §5 |

## 3. Description des classes

| Classe | Origine | Rôle |
|---|---|---|
| `Utilisateur` | Annexe 1 | Personne inscrite. Selon la situation, elle est propriétaire de bateaux, organisatrice et capitaine de sorties, auteure de réservations, ou titulaire d'un carnet de pêche. |
| `ProfilProfessionnel` | Annexe 1 (champs), **classe proposée** | Regroupe les informations propres aux professionnels : société, activité, SIRET, registre du commerce. |
| `Bateau` | Annexe 2 | Embarcation enregistrée par son propriétaire, avec ses caractéristiques, sa capacité et la position de son port d'attache (BF24). |
| `Sortie` | Annexe 3 | Offre de sortie de pêche : titre, tarif, places proposées, bateau utilisé. |
| `OccurrenceSortie` | **Classe proposée** (dates et heures de l'annexe 3) | Un créneau daté d'une sortie. Une sortie journalière en a un ; une sortie récurrente en a plusieurs. |
| `Reservation` | Annexe 4 | Réservation de places par un utilisateur, sur **une occurrence précise** d'une sortie. |
| `CarnetPeche` | BF7 (« créer un carnet ») | Carnet personnel d'un utilisateur. Il regroupe ses pages. |
| `PageCarnet` | Annexe 5 | Une capture : poisson, mesures, lieu, date, poisson relâché ou non. |

**Énumérations :** `StatutUtilisateur`, `TypeActivite`, `TypePermis`, `TypeBateau`, `Equipement`, `Motorisation`, `TypeSortie`, `TypeTarif`. Leur vérification est traitée au §4.3.

## 4. Couverture des annexes

Ce tableau reprend les champs que l'équipe a relevés dans les annexes (voir `03-relations-ressources.md` et l'ERD du Devoir 1). Leur fidélité au texte original **[à vérifier dans le CDC]**.

### 4.1 Attributs

| Annexe | Champ relevé | Représentation dans le diagramme |
|---|---|---|
| 1 | Nom, prénom, date de naissance | `Utilisateur.nom`, `prenom`, `dateNaissance` |
| 1 | E-mail, téléphone, adresse, code postal, ville | `email [unique]`, `telephone`, `adresse`, `codePostal`, `ville` |
| 1 | Langues parlées | `String[1..*] langues` |
| 1 | Photo / avatar | `avatarUrl [0..1]` |
| 1 | Numéro de permis (8 chiffres) | `numeroPermis [0..1]` (format contrôlé en validation) |
| 1 | Numéro d'assurance (12 caractères) | `numeroAssurance [0..1]` |
| 1 | Statut particulier / professionnel | `statut : StatutUtilisateur` |
| 1 | Société, type d'activité, SIRET, n° RC | `ProfilProfessionnel.*` |
| 1 | Bateaux, sorties, réservations, carnet de l'utilisateur | **Extrémités d'association**, pas d'attributs (voir I9) |
| 2 | Nom, description, marque, année de fabrication, photo | `Bateau.nom`, `description`, `marque`, `anneeFabrication`, `photoUrl` |
| 2 | Type de permis requis | `typePermisRequis : TypePermis` |
| 2 | Type de bateau | `typeBateau : TypeBateau` |
| 2 | Équipements | `Equipement[0..*] equipements` |
| 2 | Montant de la caution | `montantCaution : Decimal` |
| 2 | Capacité maximale (en passagers) | `capacitePassagersMax : Integer` |
| 2 | Nombre de couchages | `nombreCouchages : Integer` |
| 2 | Port d'attache, latitude, longitude | `portAttache`, `latitude`, `longitude` |
| 2 | Type de motorisation, puissance (CV) | `motorisation : Motorisation`, `puissanceCv [0..1]` |
| 2 | Propriétaire | Association `Utilisateur → Bateau` |
| 3 | Titre, informations pratiques | `Sortie.titre`, `informationsPratiques` |
| 3 | Type de sortie (journalière / récurrente) | `typeSortie : TypeSortie` |
| 3 | Type de tarif (global / par personne), prix | `typeTarif : TypeTarif`, `prix : Decimal` |
| 3 | Dates de début / fin, heures de départ / fin | `OccurrenceSortie.dateHeureDebut`, `dateHeureFin` (D2) |
| 3 | Nombre de passagers | `nombrePassagersProposes : Integer` |
| 3 | Organisateur, bateau | Associations `organise et pilote` et `utilise` |
| 4 | Sortie et date retenue | Association `Reservation → OccurrenceSortie` (D3) |
| 4 | Nombre de places, prix total | `nombrePlaces`, `prixTotal` |
| 4 | Utilisateur | Association `Reservation → Utilisateur` |
| 5 | Nom du poisson, photo, commentaire | `PageCarnet.nomPoisson`, `photoUrl`, `commentaire` |
| 5 | Taille, poids | `tailleCm`, `poidsKg` |
| 5 | Lieu, date de pêche | `lieuPeche`, `datePeche` |
| 5 | Relâché | `relache : Boolean` |

### 4.2 Éléments ajoutés au CDC (propositions)

| Élément | Raison |
|---|---|
| `OccurrenceSortie` | Représenter chaque date d'une sortie récurrente et donner une cible précise aux réservations (D2, D3) |
| `ProfilProfessionnel` | Isoler les champs réservés aux professionnels (D5) |
| `Utilisateur.anonymiseLe` | Supprimer un compte (BF8) sans casser l'historique, conformément au RGPD (BN6) (D7) |
| `OccurrenceSortie./placesRestantes` | Valeur dérivée utile au contrôle des places (C6) ; non stockée |
| `CarnetPeche./nombrePages` | Valeur dérivée ; non stockée |
| Les identifiants `id [PK]` | Les annexes ne citent pas d'identifiants |
| Contraintes C2, C3, C5, C6, C7 | Elles formalisent des règles implicites ou une convention d'équipe (voir §5) |

### 4.3 Énumérations : à vérifier

Les **valeurs** des énumérations `TypeActivite`, `TypePermis`, `TypeBateau`, `Equipement` et `Motorisation` **ne figurent pas dans le dépôt**. Elles reprennent les valeurs habituellement associées au sujet Fisher Fans, sans avoir pu être comparées à l'annexe 2. Il faut les corriger à partir du CDC, notamment pour savoir si le **kayak** fait partie des types de bateau.

`StatutUtilisateur`, `TypeSortie` et `TypeTarif` correspondent en revanche aux valeurs citées dans les documents de l'équipe.

## 5. Associations, cardinalités et contraintes

### 5.1 Associations

| Association | Cardinalités | Type | Justification |
|---|---|---|---|
| Utilisateur — ProfilProfessionnel | 1 — 0..1 | Composition | Le profil n'existe que pour un utilisateur professionnel et disparaît avec le compte (D5) |
| Utilisateur — Bateau (possède) | 1 — 0..* | Association | Annexes 1 et 2. Un bateau a exactement un propriétaire. Ce n'est pas une composition : le sort des bateaux à la suppression d'un compte reste ouvert (Q04) |
| Utilisateur — Sortie (organise et pilote) | 1 — 0..* | Association | Annexe 3. Organisateur = capitaine (R03) |
| Sortie — Bateau (utilise) | 0..* — 1 | Association | Annexe 3 et BF26 : une sortie utilise toujours un bateau enregistré |
| Sortie — OccurrenceSortie | 1 — 1..* | Composition | Une date n'a pas de sens sans sa sortie (D2) |
| Reservation — OccurrenceSortie (porte sur) | 0..* — 1 | Association | Annexe 4 (« date retenue ») (D3). Ce n'est pas une composition : la politique d'annulation est ouverte (Q07) |
| Reservation — Utilisateur (effectuée par) | 0..* — 1 | Association | Annexe 4 |
| Utilisateur — CarnetPeche | 1 — 0..1 | Composition | BF7. `0..1` car le carnet est créé à la demande (D4, Q08) |
| CarnetPeche — PageCarnet | 1 — 0..* | Composition | Annexe 5. Une page n'existe pas hors de son carnet |

La **sortie** d'une réservation n'est pas une association directe : elle s'obtient par `reservation.occurrence.sortie`. Ajouter un lien direct créerait une redondance qui pourrait diverger.

### 5.2 Contraintes (notes du diagramme)

| ID | Contrainte | Source |
|---|---|---|
| C1 | `sortie.organisateur = sortie.bateau.proprietaire` | BF26 et décision R03 (propriétaire = organisateur = capitaine) |
| C2 | `sortie.nombrePassagersProposes <= sortie.bateau.capacitePassagersMax` | Implicite dans les annexes 2 et 3 ; règle proposée |
| C3 | Sortie `JOURNALIERE` : exactement 1 occurrence ; `RECURRENTE` : 1..* occurrences | Proposition liée à D2 |
| C4 | Créer un bateau est interdit si `proprietaire.numeroPermis` est absent | BF27 (voir I1 : portée à confirmer) |
| C5 | `0 <= capacitePassagersMax <= 11` (12 personnes à bord au maximum, capitaine compris) | **Convention d'équipe R04, absente du CDC** |
| C6 | Pour une occurrence, la somme des `nombrePlaces` des réservations est `<= sortie.nombrePassagersProposes` | Implicite (annexes 3 et 4) |
| C7 | `prixTotal = sortie.prix × nombrePlaces` si `PAR_PERSONNE` ; cas `GLOBAL` à clarifier | Proposition (voir I4, Q03) |
| C8 | `statut = PROFESSIONNEL` ⇔ un `ProfilProfessionnel` existe | Proposition liée à D5 (non affichée dans le diagramme) |
| C9 | Après anonymisation (`anonymiseLe` renseigné), les données personnelles de l'utilisateur sont effacées ou remplacées | BN6, proposition D7 (non affichée) |

## 6. Hypothèses de modélisation

| ID | Hypothèse |
|---|---|
| H1 | Le permis est une **propriété de l'utilisateur** (un numéro), et non une entité. Aucune annexe ne décrit de type, de date ou de validité du permis. |
| H2 | Le capitaine n'est pas un passager : les réservations ne consomment que des places passagers. |
| H3 | Un utilisateur possède au plus **un** carnet de pêche. |
| H4 | Une réservation concerne une seule occurrence. Réserver plusieurs dates nécessite plusieurs réservations. |
| H5 | `prix` désigne le prix d'une occurrence (une date), et non celui de toute la série récurrente. |
| H6 | Les identifiants techniques (`id`) sont des entiers générés ; les annexes n'en mentionnent pas. |
| H7 | L'authentification (BF1/BF3) utilise des données d'identification (mot de passe haché, jetons) qui relèvent de l'infrastructure et ne sont pas représentées dans le modèle métier. |
| H8 | Les propriétés « particulier / professionnel » ne changent pas les droits d'accès, seulement les champs du profil (Q12 ouverte). |

## 7. Ambiguïtés et incohérences du CDC à faire valider

Ces points sont relevés à partir des documents de l'équipe. Ils seront à reconfirmer sur le texte du CDC.

| ID | Constat | Conséquence sur le modèle | Question liée |
|---|---|---|---|
| **I1** | **BF27 impose un permis pour enregistrer un bateau**, alors que l'annexe 2 permet un canoë (et peut-être un kayak) et une motorisation `AUCUNE`. En pratique, ces embarcations ne demandent pas de permis. Le dépôt indique une **consigne orale** du professeur : appliquer BF27 à tous les bateaux (R01). Cette consigne n'est que **rapportée** ; il faut la faire confirmer par écrit. | La règle est une **contrainte (C4)**, pas une structure : `numeroPermis` reste `[0..1]`. On peut ensuite limiter C4 (par exemple aux bateaux motorisés) sans toucher au modèle. | R01 |
| **I2** | Le bateau a un `typePermisRequis` (côtier / fluvial), mais l'utilisateur n'a qu'un **numéro** de permis, sans type. On ne peut donc pas vérifier que le permis du capitaine correspond au bateau. | Pas de type de permis sur `Utilisateur` (H1). Si le contrôle est attendu, il faudra ajouter `typePermis` à l'utilisateur. | Nouvelle |
| **I3** | L'annexe 3 donne des **listes** de dates et d'heures pour une sortie, alors que l'annexe 4 parle d'une « date retenue ». Le CDC ne décrit pas la règle de récurrence (fréquence, jours). | Ajout de `OccurrenceSortie` (D2, D3). | Q02 |
| **I4** | Avec un tarif `GLOBAL`, le calcul du `prixTotal` d'une réservation de N places n'est pas défini : tout le prix revient-il au premier réservant ? Le tarif global implique-t-il de privatiser la sortie ? | C7 est laissée ouverte pour le cas `GLOBAL`. | Q03 |
| **I5** | L'annexe 3 demande l'organisateur **et** le bateau, mais R03 impose organisateur = propriétaire du bateau. L'information est donc redondante. | Les deux associations sont gardées (fidélité au CDC), avec la contrainte C1. Variante possible : un organisateur **dérivé** (`/organisateur`). | R03 |
| **I6** | La « capacité maximale en nombre de passagers » ne précise pas si le capitaine est compté. Le plafond de 12 personnes est une **convention d'équipe**, absente du CDC. | `capacitePassagersMax` exclut le capitaine ; C5 est marquée comme une convention. | R04 |
| **I7** | La présentation du CDC annonce la **location d'un bateau entier**, mais aucun BF ni aucune annexe ne la décrit. | **Non modélisée.** Si elle est attendue, il faudra une classe `Location` reliée à `Bateau` (dates, caution). | Q01 |
| **I8** | BF16 et BF18 semblent décrire la même modification de page. Aucun BF ne prévoit explicitement la création d'une page de carnet. | Le modèle permet de créer des pages (composition `0..*`). C'est l'API qui reste à préciser. | Q08, Q09 |
| **I9** | L'annexe 1 cite les bateaux, sorties, réservations et carnet comme des **attributs** de l'utilisateur. | En UML, ce sont des **extrémités d'association**. Les recopier en attributs créerait une redondance. | — |
| **I10** | BF8 (supprimer un utilisateur) contredit BN6 (RGPD) et l'intégrité de l'historique : réservations, sorties et pages d'autres utilisateurs pointent vers ce compte. | Anonymisation proposée (D7). Les cardinalités `1` restent valides. | Q04 |
| **I11** | Un bateau peut-il servir à deux occurrences qui se chevauchent ? | Contrainte non posée, en attente de la réponse. | Q10 |
| **I12** | Le CDC ne prévoit pas de statut de réservation (annulée, confirmée), alors que BF11 et BF17 autorisent suppression et modification. | Aucun statut ajouté. À réintroduire si l'annulation doit laisser une trace. | Q07 |

## 8. Décisions de conception proposées

| ID | Sujet | Décision proposée | Alternatives écartées |
|---|---|---|---|
| D1 | **Permis bateau** | `numeroPermis [0..1]` sur `Utilisateur`, avec la contrainte C4 vérifiée à la création d'un bateau. La structure ne dépend pas de la réponse à I1. | Une entité `Permis` (aucun attribut dans le CDC) ; un permis rendu obligatoire à l'inscription (contraire à BF27, qui ne l'exige que pour enregistrer un bateau). |
| D2 | **Sorties récurrentes** | Classe `OccurrenceSortie` en **composition** (1..*). Chaque occurrence porte sa date et son heure de début et de fin, en `DateTime`, pour gérer les sorties qui passent la nuit (un bateau peut avoir des couchages). | Des listes de dates sur `Sortie` (on ne peut pas réserver une date précise) ; une règle de récurrence de type cron (non décrite dans le CDC et trop complexe). |
| D3 | **Cible d'une réservation** | Une réservation pointe vers une **occurrence**, pas vers une sortie. La sortie s'en déduit. Cela permet de contrôler les places date par date (C6). | Sortie + date libre sur la réservation (aucune garantie que la date fasse partie de la sortie). |
| D4 | **Carnet de pêche** | Classe `CarnetPeche` **gardée** : BF7 décrit sa création comme une opération à part, et les opérations sur les pages (BF12, BF16, BF18, BF19) sont exprimées par rapport au carnet. Le carnet donne aussi un point d'ancrage pour de futurs attributs (visibilité, nom). | Pages reliées directement à l'utilisateur. Ce serait plus simple, mais BF7 n'aurait alors plus de sens. Option de repli acceptable si le professeur juge BF7 implicite. |
| D5 | **Professionnels** | `statut` sur `Utilisateur` et une **composition 0..1** vers `ProfilProfessionnel` (C8). Dans le schéma physique, ces champs peuvent rester des colonnes nulles de `users` : le diagramme de classes n'impose pas une table séparée. | Un héritage `Particulier` / `Professionnel` : trop lourd, le statut pourrait changer et Eloquent gère mal l'héritage, sans bénéfice puisque H8 ne prévoit aucun comportement propre. |
| D6 | **Capacité** | Deux notions distinctes : `Bateau.capacitePassagersMax` (limite physique, C5) et `Sortie.nombrePassagersProposes` (offre de l'organisateur, C2). Les places restantes sont dérivées par occurrence (C6). | Une seule capacité, sur le bateau (empêche de proposer moins de places que la capacité). |
| D7 | **Suppression et RGPD** | Une suppression de compte **anonymise** l'utilisateur (`anonymiseLe`, C9) : les données personnelles sont effacées, la ligne reste pour ne pas casser les réservations et les sorties passées. Le carnet et le profil professionnel, qui sont des compositions, sont **réellement supprimés**. Le sort des bateaux et des sorties à venir reste à décider (Q04). | Une suppression en cascade (perte de l'historique des autres utilisateurs) ; un *soft delete* seul (ne répond pas au droit à l'effacement). |
| D8 | **Organisateur** | Association explicite gardée, avec la contrainte C1 (fidélité à l'annexe 3). | Organisateur dérivé du propriétaire du bateau : plus sûr, mais s'éloigne du texte de l'annexe. À décider en équipe. |

## 9. Écarts avec l'ERD du Devoir 1

| ERD (`03-diagramme-ressources.mmd`) | Diagramme de classes | Raison |
|---|---|---|
| Champs professionnels directement sur `UTILISATEUR` | `ProfilProfessionnel` (composition 0..1) | D5 (peut rester une seule table en base) |
| Clés étrangères en colonnes (`proprietaire_id`, etc.) | Associations UML, nom de la clé étrangère rappelé sur le libellé | Modèle conceptuel, pas physique |
| `string langues`, `string equipements` | Attributs multivalués typés | Fidèle à l'annexe ; stockage décidé plus tard |
| `string statut`, `type_bateau`… | Énumérations | Valeurs fermées |
| `caution_eur`, `prix_eur`, `siret`, `numero_rc` | `montantCaution`, `prix`, `numeroSiret`, `numeroRegistreCommerce` | Nommage camelCase ; la devise reste l'euro par hypothèse |
| — | `anonymiseLe`, attributs dérivés | D7, C6 |

Les cardinalités sont **identiques** à celles de l'ERD.

## 10. Vérification

- **Syntaxe Mermaid :** voir le résultat de la validation automatique ci-dessous.
- **Cohérence :** chaque association du §5.1 apparaît dans le diagramme avec les mêmes cardinalités. Chaque contrainte affichée (C1 à C7) renvoie à une source ou est signalée comme proposition.
- **Couverture des annexes :** tous les champs relevés par l'équipe (§4.1) sont représentés. Leur exhaustivité par rapport au CDC original n'a **pas** pu être vérifiée (voir §1).

**Résultat de la validation automatique (2026-12-10)** : `@mermaid-js/mermaid-cli` 12.2.0 (`mmdc`), installé hors du dépôt.

- `docs/diagrams/class-diagram.mmd` est rendu en SVG et en PNG sans erreur de syntaxe.
- Le bloc `mermaid` de ce document, extrait par `mmdc` depuis le Markdown, est lui aussi rendu sans erreur.
- Le rendu sur GitHub n'a pas été testé : GitHub utilise sa propre version de Mermaid, qui peut différer. Il faudra vérifier l'affichage des notes (retours à la ligne `<br>`) après le push.
