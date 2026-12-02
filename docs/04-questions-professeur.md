# Fisher Fans — Devoir 1 : questions à poser au professeur

**Contexte :** le professeur a indiqué oralement que le cahier des charges devait être respecté tel quel, sans l'adapter aux pratiques réelles. Les règles qui en découlent (BF27 pour tout bateau, BF26, propriétaire = organisateur = capitaine) et la convention d'équipe des 12 personnes à bord sont décrites dans [les règles retenues](05-regles-retenues.md) et ne font pas l'objet de questions.

## Questions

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

## Points traités en interne

Les points suivants relèvent de choix techniques ou de conventions d'équipe. Ils seront définis lors de la spécification (devoir 2) ou de l'implémentation, sans être présentés comme validés par le professeur :

- format des erreurs JSON et codes d'erreur métier (BF25) ;
- traitement des cas limites de la recherche par bounding box (BF24) ;
- organisation technique de l'inscription et de l'authentification (BF1, BF3) ;
- chevauchement de deux sorties utilisant le même bateau ;
- possibilité pour un organisateur de réserver sa propre sortie.
