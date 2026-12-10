# Fisher Fans — Règles retenues pour le devoir 1

**Source de référence :** cahier des charges du professeur, pages 11 à 23.\
**Consigne orale du professeur :** respecter les exigences du CDC telles quelles, sans les adapter aux usages réels.

## Décisions retenues

| ID | Règle appliquée | Fondement | Conséquence dans notre modèle |
|---|---|---|---|
| R01 | Tout utilisateur doit avoir un **numéro de permis renseigné dans son profil** avant de créer **n'importe quel bateau**, y compris un canoë. | **BF27**, consigne orale du professeur | Création BATEAU refusée si `UTILISATEUR.numero_permis` est absent. Pas d'exception selon le type ou la motorisation. |
| R02 | Seul un utilisateur possédant déjà un bateau enregistré peut créer une sortie de pêche. | **BF26** | Une SORTIE doit référencer un BATEAU enregistré appartenant à l'utilisateur qui la crée. |
| R03 | **Propriétaire du bateau = organisateur de la sortie = capitaine de la sortie** (une seule personne). | Interprétation du CDC retenue par l'équipe | `SORTIE.organisateur_id == BATEAU.proprietaire_id`. Pas d'entité conducteur/capitaine et pas de délégation. |
| R04 | On retient un plafond de **12 personnes réellement à bord**, capitaine/organisateur compris. | Convention d'équipe ; **ne figure pas sous cette forme dans le CDC** | Si 1 capitaine est présent, au plus 11 places pour des passagers : `capacite_passagers_max <= 11` ; `1 + capacite_passagers_max <= 12`. |
| R05 | **Un seul dépôt GitHub** pour le groupe : `benoit-bremaud/fisher-fans-api`. | Modalités p. 5 + décision de l'équipe | Tout le travail passe par des branches et des Pull Requests sur ce dépôt. |

### Interprétation exacte de la capacité

L'annexe 2 prévoit une capacité maximale **en nombre de passagers**. Nous la représentons par `BATEAU.capacite_passagers_max` (hors capitaine) et calculons la capacité réelle à bord comme `1 + capacite_passagers_max`. Cette interprétation traduit la convention d'équipe des 12 personnes à bord en restant proche du libellé de l'annexe.

Exemple : un bateau doté de 11 places passagers accueille 11 passagers + 1 capitaine, soit 12 personnes à bord. Si le bateau possède 5 places passagers, la sortie ne peut pas en proposer 6, même si le plafond du projet est 12.

### Règles de cohérence dérivées

- À la création d'une SORTIE, vérifier que le créateur est le propriétaire du BATEAU choisi (R02, R03).
- Le capitaine n'occupe **pas une réservation de passager** : les réservations consomment les places passagers uniquement.
- La capacité d'une sortie `nombre_passagers_proposes` ne dépasse pas `BATEAU.capacite_passagers_max` ; les réservations actives d'une occurrence ne doivent pas excéder les places proposées (modalités d'annulation à préciser, Q07).
- Prévenir les incohérences si un bateau est supprimé ou si son propriétaire change alors qu'il existe des sorties (BF9, BF14, BF15) ; la politique exacte est à préciser (Q04, Q13).

## Hypothèses non validées par le professeur

- H01 — `OCCURRENCE_SORTIE` représente chaque créneau daté pour les sorties journalières ou récurrentes (annexe 3) et sert de cible unique à une réservation (annexe 4).
- H02 — Un utilisateur a au plus un carnet, dont les pages correspondent aux captures (BF7, annexe 5 ; Q08).
- H03 — Les règles de tarif global, de modification et d'annulation, de confidentialité et de conservation des données après suppression restent à préciser (Q03 à Q07).
- H04 — Laravel, PostgreSQL, Sanctum, tests, CI et conventions REST sont des orientations techniques privilégiées, non exigées par le CDC (hormis JSON, HTTPS, versionnement et OpenAPI 3.1). Le choix du framework sera justifié dans le devoir 3.

## Tests métier à préparer

| Test | Action | Résultat attendu |
|---|---|---|
| TC-BF27-01 | Créer un bateau sans numéro de permis dans le profil | Refus, quel que soit le type de bateau |
| TC-BF27-02 | Créer un canoë avec numéro de permis renseigné | Contrôle BF27 satisfait |
| TC-BF26-01 | Créer une sortie sans bateau enregistré | Refus |
| TC-OWN-01 | Créer une sortie avec le bateau d'un autre utilisateur | Refus : organisateur différent du propriétaire |
| TC-OWN-02 | Créer une sortie avec son propre bateau | Contrôles BF26 et propriété satisfaits |
| TC-CAP-01 | Déclarer un bateau de 12 places passagers | Refus (convention de 12 personnes à bord, capitaine compris) |
| TC-CAP-02 | Déclarer un bateau de 11 places passagers | Capacité totale de 12 personnes, autorisée |
| TC-CAP-03 | Proposer 8 places sur un bateau limité à 5 passagers | Refus |

> Ces scénarios vérifient uniquement les règles ciblées : une requête peut être refusée pour une autre raison de validation.
