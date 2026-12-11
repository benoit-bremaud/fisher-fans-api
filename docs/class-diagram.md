# Fisher Fans : diagramme de classes UML (modèle métier)

**Source du diagramme :** [`diagrams/class-diagram.mmd`](diagrams/class-diagram.mmd). Le bloc du §2 en est une copie identique : modifiez d'abord le `.mmd`, puis recopiez-le ici.
**Version :** V3, alignée sur les décisions du [devoir 2](devoir2/DEVOIR2_QUESTION.md) et sur la spécification [`openapi.yaml`](../openapi.yaml).
**Sources, par ordre de priorité :** décisions du devoir 2 (références « Qn ») ; cahier des charges (BF, BN, annexes) ; [rendu du devoir 1](devoir1/README.md).

## 1. Présentation

Ce diagramme décrit le **domaine métier** de l'API : utilisateurs (particuliers et professionnels), bateaux et leurs photos, équipements, sorties de pêche, règles de récurrence et dates, réservations, carnet de pêche.

C'est un **modèle conceptuel**, indépendant du framework qui sera choisi au devoir 3 :

- pas de classes techniques (contrôleurs, services, requêtes) ni de méthodes CRUD : l'API expose ces opérations ;
- pas de clés étrangères en attributs : une association UML **est** la référence ;
- les règles métier sont décrites au §5, pas dans le diagramme.

**Conventions :** classes en `PascalCase`, attributs en `camelCase` (mêmes noms que dans `openapi.yaml`), valeurs d'énumération en `UPPER_SNAKE_CASE`. Le modèle est nommé en anglais ; la documentation est en français.

## 2. Diagramme

```mermaid
classDiagram
    direction TB

    %% Fisher Fans : diagramme de classes UML conceptuel (V3, aligné sur le devoir 2)
    %% Règles métier, choix de modélisation et points ouverts : docs/class-diagram.md
    %% Décisions de référence : docs/devoir2/DEVOIR2_QUESTION.md
    %% [PK] identifiant ; [0..1] attribut facultatif ; /attribut attribut dérivé (non stocké)

    class User {
        int id [PK]
        string firstName
        string lastName
        date birthDate
        string email [unique]
        string phone
        string address
        string postalCode
        string city
        string[1..*] languages
        string avatarUrl [0..1]
        string licenseNumber [0..1]
        string insuranceNumber [0..1]
        datetime anonymizedAt [0..1]
    }

    class ProfessionalUser {
        string companyName
        ActivityType activityType
        string siretNumber
        string commercialRegisterNumber
    }

    class Boat {
        int id [PK]
        string name
        string description
        string brand
        int manufactureYear
        BoatType boatType
        LicenseType requiredLicense [0..1]
        decimal depositAmount
        int maxPassengers
        int berthCount
        EngineType engineType
        decimal enginePowerHp [0..1]
    }

    class Location {
        <<valueObject>>
        string name
        decimal latitude
        decimal longitude
    }

    class BoatPhoto {
        int id [PK]
        string url
        int displayOrder
    }

    class Equipment {
        int id [PK]
        string name
        string description [0..1]
    }

    class FishingTrip {
        int id [PK]
        string title
        string practicalInfo
        TripType tripType
        PricingType pricingType
        decimal price
        int offeredSeats
    }

    class RecurrenceRule {
        int id [PK]
        DayOfWeek dayOfWeek
        int intervalWeeks
        date startDate
        date endDate
        time startTime
        time endTime
    }

    class TripOccurrence {
        int id [PK]
        datetime startAt
        datetime endAt
        int /availableSeats
    }

    class Booking {
        int id [PK]
        int seatCount
        decimal totalPrice
    }

    class FishingJournalEntry {
        int id [PK]
        string fishName
        string photoUrl [0..1]
        string comment [0..1]
        decimal lengthCm
        decimal weightKg
        string location
        date caughtOn
        bool released
    }

    User <|-- ProfessionalUser
    User "1" --> "0..*" Boat : owns
    Boat "1" *-- "1" Location : home port
    Boat "1" *-- "0..*" BoatPhoto : has
    Boat "0..*" --> "0..*" Equipment : equipped with
    User "0..1" --> "0..*" Equipment : creates
    User "1" --> "0..*" FishingTrip : organizes
    FishingTrip "0..*" --> "1" Boat : uses
    FishingTrip "1" *-- "0..*" RecurrenceRule : defines
    FishingTrip "1" *-- "0..*" TripOccurrence : schedules
    RecurrenceRule "0..1" --> "0..*" TripOccurrence : generates
    Booking "0..*" --> "1" TripOccurrence : targets
    User "1" --> "0..*" Booking : makes
    User "1" *-- "0..*" FishingJournalEntry : logs

    class ActivityType {
        <<enumeration>>
        RENTAL
        FISHING_GUIDE
    }

    class BoatType {
        <<enumeration>>
        OPEN
        CABIN
        CATAMARAN
        SAILBOAT
        JET_SKI
        CANOE
        KAYAK
    }

    class LicenseType {
        <<enumeration>>
        COASTAL
        RIVER
    }

    class EngineType {
        <<enumeration>>
        DIESEL
        GASOLINE
        ELECTRIC
        NONE
    }

    class TripType {
        <<enumeration>>
        DAILY
        RECURRING
    }

    class PricingType {
        <<enumeration>>
        GLOBAL
        PER_PERSON
    }

    class DayOfWeek {
        <<enumeration>>
        MONDAY
        TUESDAY
        WEDNESDAY
        THURSDAY
        FRIDAY
        SATURDAY
        SUNDAY
    }
```

| Notation | Signification |
|---|---|
| `[PK]` | Identifiant |
| `[unique]` | Valeur unique dans le système |
| `[0..1]` | Attribut facultatif (sans mention, l'attribut est obligatoire) |
| `type[1..*]` | Attribut multivalué (liste) |
| `/attribut` | Attribut dérivé : calculé, non stocké |
| `«valueObject»` | Objet sans identité propre, toujours porté par son propriétaire |
| `<\|--` | Héritage (spécialisation) |
| `*--` (losange plein) | Composition : la partie n'existe pas sans le tout |
| `-->` | Association navigable |

**Types conceptuels :** `int`, `string`, `bool`, `decimal` (montants, mesures, coordonnées), `date` (jour), `time` (heure locale), `datetime` (instant).

## 3. Classes et correspondance avec l'API

| Classe | Origine | Schémas OpenAPI | Responsabilité |
|---|---|---|---|
| `User` | Annexe 1 | `User`, `PublicUser`, `UserRegistration`, `UserUpdate` | Personne inscrite. Possède des bateaux, organise des sorties, réserve, tient son carnet. |
| `ProfessionalUser` | Annexe 1 | `userType = PROFESSIONAL` + `ProfessionalDetails` | Spécialisation de `User` : société, activité, SIRET, registre du commerce. |
| `Boat` | Annexe 2 | `Boat`, `BoatInput`, `BoatUpdate` | Embarcation enregistrée par son propriétaire. |
| `Location` | Annexe 2 | `Location` (`homePort`) | Port d'attache et coordonnées, utilisés par la recherche par bounding box (BF24). |
| `BoatPhoto` | Annexe 2, Q12 | `BoatPhoto` | Photos d'un bateau, plusieurs par bateau, ordonnées par `displayOrder`. |
| `Equipment` | Annexe 2, Q12 | `Equipment` | Équipement standard de l'annexe 2 ou équipement personnalisé (nom, description, sans photo). |
| `FishingTrip` | Annexe 3 | `FishingTrip` | Annonce de sortie : titre, informations, type, tarif, places proposées, bateau utilisé. |
| `RecurrenceRule` | Annexe 3, Q7 | `RecurrenceRule` | Règle de répétition hebdomadaire qui génère des occurrences (choix de l'équipe). |
| `TripOccurrence` | Annexes 3 et 4 | `TripOccurrence` | Date concrète d'une sortie : c'est l'objet réservé. |
| `Booking` | Annexe 4 | `Booking` | Réservation de une ou plusieurs places sur une occurrence. |
| `FishingJournalEntry` | Annexe 5, Q16 | `FishingJournalEntry` | Page du carnet : une capture (poisson, mesures, lieu, date, relâché ou non). |

**Couverture des annexes.** Les champs des annexes sont des attributs, sauf : photo du bateau → `BoatPhoto` ; équipements → `Equipment` ; port d'attache, latitude et longitude → `Location` ; dates et heures de la sortie → `RecurrenceRule` et `TripOccurrence` ; « sortie et date retenue » de la réservation → association `targets` ; bateaux, sorties, réservations et carnet de l'utilisateur → extrémités d'association. Attributs ajoutés par l'équipe : identifiants, `User.anonymizedAt` (RGPD) et l'attribut dérivé `TripOccurrence./availableSeats`.

### Énumérations

| Énumération | Valeurs (EN ← FR) | Statut |
|---|---|---|
| `ActivityType` | `RENTAL` ← location, `FISHING_GUIDE` ← guide de pêche | Annexe 1. `RENTAL` décrit l'activité d'un professionnel, pas une fonctionnalité de location (abandonnée, Q17) |
| `BoatType` | `OPEN`, `CABIN` ← cabine, `CATAMARAN`, `SAILBOAT` ← voilier, `JET_SKI`, `CANOE` ← canoë, `KAYAK` | Annexe 2 ; **`KAYAK` ajouté par l'équipe, non validé (Q13)** |
| `LicenseType` | `COASTAL` ← côtier, `RIVER` ← fluvial | Annexe 2 |
| `EngineType` | `DIESEL`, `GASOLINE` ← essence, `ELECTRIC`, `NONE` ← aucun | Annexe 2 ; **`ELECTRIC` ajouté par l'équipe, non validé (Q13)** |
| `TripType` | `DAILY` ← journalière, `RECURRING` ← récurrente | Annexe 3 |
| `PricingType` | `GLOBAL`, `PER_PERSON` ← par personne | Annexe 3 |
| `DayOfWeek` | `MONDAY` à `SUNDAY` | Choix de l'équipe pour `RecurrenceRule` (Q7) |

Les équipements de l'annexe 2 (sondeur, vivier, échelle, GPS, porte-cannes, radio VHF) ne forment plus une énumération : ce sont les équipements **standard** de la classe `Equipment` (sans créateur), complétés par les équipements personnalisés (Q12).

## 4. Relations et cardinalités

| Association | Cardinalités | Type | Lecture |
|---|---|---|---|
| `ProfessionalUser` → `User` | — | Héritage | Un professionnel est un utilisateur avec des informations d'entreprise. |
| `User` → `Boat` : `owns` | 1 — 0..* | Association | Un bateau a exactement un propriétaire. |
| `Boat` ◆ `Location` : `home port` | 1 — 1 | Composition | Chaque bateau a un port d'attache géolocalisé. |
| `Boat` ◆ `BoatPhoto` : `has` | 1 — 0..* | Composition | Plusieurs photos par bateau (Q12). |
| `Boat` → `Equipment` : `equipped with` | 0..* — 0..* | Association | Un équipement peut équiper plusieurs bateaux. |
| `User` → `Equipment` : `creates` | 0..1 — 0..* | Association | Un équipement personnalisé a un créateur ; un équipement standard n'en a pas. |
| `User` → `FishingTrip` : `organizes` | 1 — 0..* | Association | Une sortie a exactement un organisateur, propriétaire du bateau (Q4). |
| `FishingTrip` → `Boat` : `uses` | 0..* — 1 | Association | Une sortie utilise exactement un bateau. |
| `FishingTrip` ◆ `RecurrenceRule` : `defines` | 1 — 0..* | Composition | Une sortie récurrente peut porter plusieurs règles. |
| `FishingTrip` ◆ `TripOccurrence` : `schedules` | 1 — 0..* | Composition | Les dates sont ajoutées après la création de la sortie. |
| `RecurrenceRule` → `TripOccurrence` : `generates` | 0..1 — 0..* | Association | Une occurrence vient d'une règle ou a été ajoutée ponctuellement. |
| `Booking` → `TripOccurrence` : `targets` | 0..* — 1 | Association | Une réservation vise exactement une occurrence. |
| `User` → `Booking` : `makes` | 1 — 0..* | Association | Une réservation appartient à exactement un utilisateur. |
| `User` ◆ `FishingJournalEntry` : `logs` | 1 — 0..* | Composition | L'ensemble des pages d'un utilisateur forme son carnet global unique (Q16). |

**Associations simples plutôt que compositions** pour `owns`, `organizes`, `targets` et `makes` : les conséquences de la suppression d'un compte sur ses bateaux, sorties et réservations seront définies pendant le développement (Q15). Une composition imposerait une suppression en cascade.

**Pas d'association directe `Booking` → `FishingTrip` :** la sortie s'obtient par `booking.occurrence.trip`. Un lien direct serait redondant.

## 5. Règles métier

| ID | Règle | Source |
|---|---|---|
| R-BOAT-1 | Un numéro de permis (`User.licenseNumber`) est exigé pour enregistrer une embarcation motorisée soumise à l'obligation réglementaire, notamment au-delà de 4,5 kW (environ 6 CV). Les autres embarcations s'enregistrent sans permis. Les modalités de vérification seront définies pendant le développement. | BF27, **Q3** |
| R-BOAT-2 | `engineType = NONE` ⇒ `enginePowerHp` vide ; sinon `enginePowerHp` est obligatoire, car la règle de permis en dépend. | Proposée, conséquence de Q3 |
| R-BOAT-3 | `requiredLicense` est vide quand l'embarcation n'exige pas de permis. | Annexe 2, Q3 |
| R-BOAT-4 | Un bateau peut avoir plusieurs photos. | **Q12** |
| R-BOAT-5 | Un bateau utilisé par une sortie qui a des occurrences futures réservées ne peut pas être supprimé. | Proposée |
| R-EQUIP-1 | Un utilisateur peut créer des équipements personnalisés (nom, description, sans photo). Seul leur créateur les modifie ou les supprime ; les équipements standard ne sont pas modifiables. | **Q12** |
| R-TRIP-1 | Il faut posséder un bateau enregistré pour créer une sortie, et l'organisateur doit être **propriétaire** du bateau utilisé : `trip.organizer = trip.boat.owner`. | BF26, **Q4** |
| R-TRIP-2 | `offeredSeats` est fixé par l'organisateur, s'applique à chaque occurrence et ne dépasse pas `boat.maxPassengers`. | Annexe 3, **Q10** |
| R-TRIP-3 | Le mécanisme de récurrence est libre : règles hebdomadaires (`RecurrenceRule`) et occurrences ponctuelles. L'organisation précise des règles et des dates sera définie pendant l'implémentation. | **Q7** |
| R-TRIP-4 | Modifier une règle de récurrence **conserve toutes les occurrences existantes**, réservées ou non. Par cohérence, la suppression d'une règle conserve aussi ses occurrences (elles sont détachées de la règle). | **Q8** |
| R-TRIP-5 | `endAt > startAt` ; une occurrence qui a des réservations ne peut pas être supprimée. | Proposée |
| R-TRIP-6 | Après création, seuls le titre, les informations pratiques, le prix et `offeredSeats` sont modifiables ; `offeredSeats` ne descend pas sous les places déjà réservées. Un changement de prix ne modifie pas le `totalPrice` des réservations existantes. | Proposée, cohérente avec Q9 |
| R-BOOK-1 | `seatCount >= 1` ; une réservation vise une occurrence précise. | Annexe 4 |
| R-BOOK-2 | Pour une occurrence, Σ `seatCount` ≤ `trip.offeredSeats` ; `/availableSeats = offeredSeats − Σ seatCount`. | Annexe 4, **Q11** |
| R-BOOK-3 | Réservations concurrentes : premier arrivé, premier servi, sans jamais dépasser les places disponibles (contrôle et création atomiques). | **Q11** |
| R-BOOK-4 | L'organisateur ne peut pas réserver sa propre sortie. | **Q10** |
| R-BOOK-5 | `totalPrice` est calculé par le serveur lors de la réservation puis enregistré ; le client ne peut pas le fournir. `PER_PERSON` ⇒ `price × seatCount` ; `GLOBAL` ⇒ formule définie pendant l'implémentation. | **Q9** |
| R-BOOK-6 | Une occurrence déjà passée ne peut pas être réservée. | Proposée |
| R-PRO-1 | Un professionnel renseigne `companyName`, `activityType`, `siretNumber` et `commercialRegisterNumber`. Le SIRET est contrôlé sur son format (14 chiffres), sans vérification externe en V1. | Annexe 1, **Q14** |
| R-LOG-1 | Chaque utilisateur a **un seul carnet de pêche global**, qui regroupe toutes ses captures indépendamment des sorties. Il n'existe pas de carnet par sortie. Les pages se consultent et se modifient individuellement. | BF7, BF12, BF16, BF18, **Q16** |
| R-GDPR-1 | La suppression d'un compte supprime ou anonymise les données personnelles identifiantes (`anonymizedAt` renseigné) ; l'historique des sorties et réservations peut être conservé sous une forme non identifiante. | BF8, BN6, **Q15** |
| R-SCOPE-1 | Pas de location autonome de bateaux : aucune classe de location. | **Q17** |

## 6. Choix de modélisation

| ID | Sujet | Décision | Raison |
|---|---|---|---|
| D1 | Dates réservables | `TripOccurrence`, cible des réservations | Permet de réserver une date précise d'une sortie récurrente et de compter les places date par date. |
| D2 | Récurrence | `RecurrenceRule` (jour de la semaine, intervalle en semaines, période, horaires) qui génère des occurrences, plus des occurrences ponctuelles | Le choix est libre (Q7). Couvre les sorties journalières et récurrentes de l'annexe 3. |
| D3 | Carnet de pêche | Pas de classe `FishingLog` : les pages sont reliées directement à `User` | Le carnet est unique et global (Q16) et n'a aucun attribut propre. Une classe de plus n'apporterait rien ; le carnet existe implicitement dès la création du compte (BF7). |
| D4 | Professionnels | Héritage `ProfessionalUser` → `User` ; dans l'API, `userType` et `professionalDetails` | Modèle du rendu du devoir 1. Les champs professionnels ne concernent que ces comptes. |
| D5 | Port d'attache | Objet valeur `Location` | Regroupe nom, latitude et longitude, utilisés ensemble par la recherche géographique. |
| D6 | Équipements | Classe `Equipment` au lieu d'une énumération | Nécessaire pour les équipements personnalisés (Q12). |
| D7 | Montants et mesures | `decimal` | Évite les erreurs d'arrondi. `enginePowerHp` est décimal pour les petits moteurs (9,9 CV) et le seuil d'environ 6 CV (Q3). |
| D8 | Suppression de compte | Anonymisation (`anonymizedAt`) | Respecte le RGPD sans casser l'historique des autres utilisateurs (Q15). |
| D9 | Organisateur | Association `organizes` conservée, alors qu'elle se déduit du propriétaire du bateau | L'annexe 3 demande l'organisateur ; une règle d'intégrité (R-TRIP-1) empêche toute divergence. |
| D10 | Photos | `BoatPhoto.url` référence une image par son URL | L'envoi de fichiers n'est pas décrit par le contrat V1 ; il pourra s'ajouter sans changer le modèle. |

## 7. Points ouverts

| Sujet | État | Réf. |
|---|---|---|
| Filtres combinables par ressource, limites de la bounding box, boîte traversant le méridien 180° | Non répondu | Q5 |
| Validation des valeurs `KAYAK` et `ELECTRIC` | Non répondu | Q13 |
| Modalités de vérification du permis ; contrôle éventuel du type de permis de l'utilisateur par rapport à `requiredLicense` (le profil ne porte qu'un numéro) | À définir pendant le développement | Q3 |
| Formule de `totalPrice` en tarif `GLOBAL` | À définir pendant l'implémentation | Q9 |
| Changement d'occurrence d'une réservation | À définir pendant l'implémentation | Q10 |
| Conséquences de la suppression d'un compte sur ses bateaux, sorties et réservations | À définir pendant le développement | Q15 |
| Sort des sorties et occurrences non réservées d'un bateau supprimé | Non décidé | — |
| Fuseau horaire appliqué aux heures des règles de récurrence | À définir pendant l'implémentation | Q7 |
| Passage d'un compte particulier à professionnel (et inversement) | Non décidé | — |

## 8. Évolution du modèle

| Version | Description | Emplacement |
|---|---|---|
| ERD du brouillon (20 novembre 2026) | Diagramme entités-associations en français | [`devoir1/brouillon/03-diagramme-ressources.mmd`](devoir1/brouillon/03-diagramme-ressources.mmd) |
| V1 (10 décembre 2026) | Premier diagramme de classes, en français (`Utilisateur`, `ProfilProfessionnel`…) | [`devoir1/brouillon/class-diagram-v1-fr.svg`](devoir1/brouillon/class-diagram-v1-fr.svg) |
| Rendu du devoir 1 | Modèle en anglais avec `Equipment`, `BoatPhoto`, `Location`, `RecurrenceRule`, `ProfessionalUser` | [PDF du devoir 1](devoir1/Fisher_Fans_Devoir_1_Maximilian_Benoit_Clement.pdf), page 3 |
| V2 (brouillon non publié) | Variante qui rouvrait des questions depuis tranchées (permis, propriété, carnet) | Non retenue |
| **V3 (actuelle)** | Rendu du devoir 1, aligné sur le devoir 2 et sur `openapi.yaml` | Ce document |

**Modifications de la V3 par rapport au rendu du devoir 1 :**

1. **`Boat.requiredLicense`** (`LicenseType`) et **`FishingTrip.tripType`** (`TripType`) ajoutés : ces champs figurent dans les annexes 2 et 3 du CDC mais manquaient au rendu.
2. **`enginePowerHp`** passe de `int` à `decimal` (D7).
3. **`FishingTrip` ◆ `TripOccurrence`** passe de `1..*` à `0..*` : une sortie est créée avant ses dates, comme dans l'API.
4. **`User` → `Equipment` : `creates`** passe de `1` à `0..1` : les équipements standard de l'annexe 2 n'ont pas de créateur.
5. Attributs facultatifs marqués `[0..1]`, `User.email` marqué `[unique]`, `/availableSeats` ajouté sur `TripOccurrence`.

## 9. Vérification

| Contrôle | Méthode |
|---|---|
| Syntaxe Mermaid du `.mmd` et du bloc §2 | Rendu PNG sans erreur avec `@mermaid-js/mermaid-cli` 12.2.0 |
| Synchronisation `.mmd` / bloc §2 | Comparaison textuelle (`diff`) |
| Cohérence avec `openapi.yaml` | Script de comparaison : chaque attribut du diagramme existe dans le schéma OpenAPI correspondant |

Le rendu Mermaid de GitHub peut différer légèrement de celui de `mermaid-cli` : contrôler l'affichage sur GitHub après publication.
