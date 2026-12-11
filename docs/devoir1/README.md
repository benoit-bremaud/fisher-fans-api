# Devoir 1 — Analyse et conception initiale

Rendu du 20 novembre 2026 (tâches, répartition, diagramme, questions). Ce dossier est une **archive** : les décisions en vigueur sont dans le [devoir 2](../devoir2/DEVOIR2_QUESTION.md) et le modèle actuel dans le [diagramme de classes](../class-diagram.md).

## Rendu officiel

[`Fisher_Fans_Devoir_1_Maximilian_Benoit_Clement.pdf`](Fisher_Fans_Devoir_1_Maximilian_Benoit_Clement.pdf) (5 pages) : lots de travail, répartition de l'équipe, diagramme de classes rendu et 14 questions au professeur. Ces questions ont été reprises, complétées et tranchées dans le devoir 2.

## Brouillon préparatoire (version 2)

Documents de travail rédigés avant le rendu. Ils sont conservés pour l'historique, sans mise à jour de leur contenu.

| Document | Contenu |
|---|---|
| [`DEVOIR_1.md`](DEVOIR_1.md) | Synthèse des 4 parties du brouillon |
| [`brouillon/01-identification-taches.md`](brouillon/01-identification-taches.md) | Découpage en tâches T01 à T10 |
| [`brouillon/02-repartition-equipe.md`](brouillon/02-repartition-equipe.md) | Répartition provisoire et fonctionnement Git prévu |
| [`brouillon/03-relations-ressources.md`](brouillon/03-relations-ressources.md) | Diagramme entités-associations (ERD) et cardinalités |
| [`brouillon/03-diagramme-ressources.mmd`](brouillon/03-diagramme-ressources.mmd) | Source Mermaid de l'ERD ([lien Mermaid Live](brouillon/lien-mermaid-live.txt)) |
| [`brouillon/04-questions-professeur.md`](brouillon/04-questions-professeur.md) | Questions Q01 à Q18 du brouillon |
| [`brouillon/05-regles-retenues.md`](brouillon/05-regles-retenues.md) | Règles d'équipe et tests métier envisagés |
| [`brouillon/class-diagram-v1-fr.svg`](brouillon/class-diagram-v1-fr.svg) | Export de la première version (en français) du diagramme de classes |

## Ce qui a changé depuis le brouillon

Plusieurs règles présentées comme définitives dans le brouillon ont été remplacées par les décisions du devoir 2. **Ne pas les réutiliser.**

| Brouillon du devoir 1 | Règle en vigueur |
|---|---|
| Permis obligatoire pour enregistrer **tout** bateau, canoë compris (BF27) | Permis exigé selon la motorisation, notamment au-delà de 4,5 kW (environ 6 CV) ; les embarcations non soumises à l'obligation s'enregistrent sans permis (Q3) |
| Propriétaire = organisateur = capitaine | L'organisateur doit être propriétaire du bateau (Q4). La notion de capitaine n'est pas modélisée |
| Convention d'équipe : 12 personnes au plus à bord, donc 11 places passagers | Convention non reprise dans le rendu ni dans le devoir 2 : les places proposées (`offeredSeats`) sont limitées par la capacité du bateau (`maxPassengers`) |
| Carnet de pêche 0..1, créé à la demande | Un seul carnet de pêche global par utilisateur (Q16) |
| Location d'un bateau entier : question ouverte | Location autonome abandonnée (Q17) |
| OpenAPI 3.1, Laravel et Sanctum envisagés | OpenAPI 3.2 (Q1), JWT en Bearer (Q2) ; le framework sera choisi au devoir 3 |
| Critères mesurables de performance à définir | Tests de performance et de charge retirés du périmètre ; HTTPS maintenu (Q19) |

## Source

Cahier des charges « Fisher Fans », formation Web Services, Laurent Pastorelli. **Il n'est pas versionné dans ce dépôt** : les références BF1 à BF27, BN1 à BN8 et aux annexes renvoient à ce document.
