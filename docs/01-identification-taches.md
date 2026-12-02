# Fisher Fans — Devoir 1 : identification des tâches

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

**Reste à préciser :** occurrences des sorties récurrentes, tarif global, modifications et annulations, droits d'accès, conservation des données après suppression (voir [les questions au professeur](04-questions-professeur.md)).
