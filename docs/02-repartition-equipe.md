# Fisher Fans — Devoir 1 : répartition des tâches

## 2. Répartition des tâches entre Benoît, Maximilian et Clément

Le groupe travaille dans un dépôt commun : [`benoit-bremaud/fisher-fans-api`](https://github.com/benoit-bremaud/fisher-fans-api).

Notre organisation repose sur trois pôles de responsabilité. Chaque membre prend en charge un ensemble de fonctionnalités et participe aux revues croisées pour conserver une API cohérente.

| Responsable | Périmètre principal | Contribution transversale |
|---|---|---|
| **Clément** — socle et utilisateurs | Structure générale de l'API, authentification, gestion des utilisateurs et des professionnels, accès et RGPD | Conventions communes, intégration et revue du modèle de données |
| **Maximilian** — bateaux et sorties | Bateaux, photos, équipements, localisation, annonces de sorties et planification des récurrences | Relations entre ressources, contrôles métier et scénarios de tests |
| **Benoît** — réservations et carnet de pêche | Réservations, nombre de places, calcul des tarifs et pages du carnet de pêche | Spécification OpenAPI, documentation et préparation de la recette |

### Actions collectives pour le devoir

1. Vérifier que `SORTIE.organisateur_id == BATEAU.proprietaire_id` et que le capitaine **n'est pas une entité distincte**.
2. Vérifier BF27 : permis obligatoirement renseigné **avant** l'enregistrement de tout bateau, canoë compris ; BF26 : bateau enregistré et possédé avant toute sortie.
3. Vérifier la convention de l'équipe : au plus **12 personnes à bord**, dont **1 capitaine**, donc au plus **11 places passagers**.
4. Valider ensemble les cardinalités et la modélisation des occurrences datées.
5. Relire les questions ouvertes et rendre les quatre éléments demandés.

### Fonctionnement Git

- **Dépôt unique :** `benoit-bremaud/fisher-fans-api`.
- **Branches séparées :** une branche par fonctionnalité ou par issue (par exemple `feature/auth-users`, `feature/boats-trips`, `feature/bookings-logbook`).
- **Pull Requests :** relecture croisée ; mise à jour du diagramme et des règles retenues lorsqu'une décision est documentée.
- **Intégration :** chaque membre écrit les tests et la documentation de son module ; la spécification OpenAPI et la recette finale sont relues par les trois membres.

> Les tâches T11 à T13 (devoirs 2, 3 et 4) restent collectives : Benoît coordonne la spécification OpenAPI et la recette, Maximilian prépare les scénarios de tests ; la répartition détaillée sera décidée à l'approche de chaque devoir.
