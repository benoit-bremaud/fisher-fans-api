# Fisher Fans API

API de l'application mobile fictive « Fisher Fans », réalisée pour le projet de groupe du cours Web Services (Ynov, M2, 2026-2027).

Fisher Fans permet à des passionnés de pêche en mer de partager des sorties de pêche, de réserver des places sur ces sorties et de tenir un carnet de pêche. Le projet est pédagogique : le cahier des charges (CDC) est appliqué tel quel, y compris lorsque certaines exigences s'écartent des pratiques réelles du domaine maritime.

## Équipe

- Benoît Bremaud ([@benoit-bremaud](https://github.com/benoit-bremaud))
- Maximillien
- Clément ([@yazii](https://github.com/yazii))

## Fonctionnalités principales

- **Utilisateurs :** inscription, authentification, profil (particulier ou professionnel), modification, suppression.
- **Bateaux :** enregistrement, consultation, modification, suppression, recherche par zone géographique.
- **Sorties de pêche :** création avec un bateau de l'organisateur, dates ponctuelles ou récurrentes, tarifs.
- **Réservations :** réservation de places sur une occurrence de sortie, contrôle des places disponibles.
- **Carnets de pêche :** carnet personnel et pages décrivant les captures.
- **Recherche :** filtres combinables sur les utilisateurs, bateaux, sorties et réservations.

## Livrables

- Devoir 1 : compréhension du CDC (tâches, répartition, diagramme des ressources, questions).
- Devoir 2 : spécification de l'API en OpenAPI Specification (OAS) 3.1.
- Devoir 3 : comparaison de frameworks REST et justification du choix.
- Devoir 4 : scripts de test pour la recette client.
- Code source et tests de l'API (ce dépôt).
- Documentation de l'API.
- PDF de la soutenance.

## Planning

Rendu final et soutenance le 2027-03-19 ; seul le dernier commit avant cette date compte.

```mermaid
gantt
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Devoirs
    Devoir 1 - Compréhension du CDC      :d1, 2026-11-20, 2026-12-10
    Devoir 2 - Spécification OAS 3.1     :d2, 2026-12-10, 2027-01-15
    Devoir 3 - Choix du framework        :d3, 2026-12-11, 2027-01-15
    Devoir 4 - Scripts de test           :d4, 2027-02-25, 2027-03-18
    section Réalisation
    Développement de l'API               :dev, 2027-01-15, 2027-03-12
    Documentation et diapositives        :doc, 2027-03-01, 2027-03-18
    section Jalons
    Rendu et soutenance                  :milestone, 2027-03-19, 0d
```

## Documents du devoir 1

- [Synthèse du devoir 1](DEVOIR_1.md)
- [1. Identification des tâches](docs/01-identification-taches.md)
- [2. Répartition des tâches](docs/02-repartition-equipe.md)
- [3. Relations entre les ressources](docs/03-relations-ressources.md) ([source Mermaid](docs/03-diagramme-ressources.mmd), [lien Mermaid Live](docs/lien-mermaid-live.txt))
- [4. Questions au professeur](docs/04-questions-professeur.md)
- [Règles retenues](docs/05-regles-retenues.md)

## Règles métier retenues

1. **BF27 :** un numéro de permis doit être renseigné dans le profil avant l'enregistrement de **tout** bateau, sans exception selon le type d'embarcation (canoë et bateaux non motorisés compris).
2. **BF26 :** un utilisateur doit posséder un bateau enregistré pour créer une sortie ; le bateau choisi doit lui appartenir.
3. **Identité des rôles :** propriétaire du bateau = organisateur de la sortie = capitaine. Il n'existe pas de conducteur distinct (`SORTIE.organisateur_id == BATEAU.proprietaire_id`).
4. **Capacité (convention d'équipe, absente du CDC) :** 12 personnes maximum à bord, capitaine inclus, soit au plus 11 places passagers ; la capacité réelle d'un bateau peut être inférieure.

`OCCURRENCE_SORTIE` est un choix de modélisation destiné à représenter les dates des sorties récurrentes et le créneau visé par une réservation ; ce n'est pas une fonctionnalité supplémentaire.

## Orientation technique

API REST JSON, base de données relationnelle, HTTPS en local, versionnement `/api/v1`, spécification OpenAPI 3.1, tests et intégration continue. Laravel est l'orientation privilégiée ; le choix du framework sera justifié dans le devoir 3, après comparaison d'au moins cinq frameworks REST.

Aucun secret, fichier `.env` ni donnée personnelle réelle ne doit être versionné dans ce dépôt public.
