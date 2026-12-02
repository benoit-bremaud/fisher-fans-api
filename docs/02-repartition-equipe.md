# Fisher Fans — Devoir 1 : répartition des tâches

## 2. Répartition des tâches entre Benoît, Maximillien et Clément

Le groupe travaille dans un dépôt commun : [`benoit-bremaud/fisher-fans-api`](https://github.com/benoit-bremaud/fisher-fans-api).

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
