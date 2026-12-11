# Fisher Fans — Devoir 2
## Questions consolidées et réponses

**Équipe :** Clément, Maximilian et Benoit  
**Date limite :** 15 janvier 2027 à 16 h 45

Ce document regroupe les questions soulevées lors de l'analyse du cahier des charges et de la rédaction de notre spécification OpenAPI. Il présente les réponses obtenues et les décisions retenues pour la première version de l'API.

**Légende :**
- **[RÉPONDUE]** — Une réponse ou une décision de conception a été retenue.
- **[NON RÉPONDUE]** — Une clarification reste nécessaire.

---

### Q1 — Version OpenAPI
**Statut : [RÉPONDUE]**  
**Référence :** BN5

**Question :** Quelle version de la spécification OpenAPI devons-nous utiliser ?

**Réponse :** OpenAPI Specification 3.2.

### Q2 — Authentification
**Statut : [RÉPONDUE]**  
**Référence :** BF1

**Question :** Quel mécanisme d'authentification utiliser pour sécuriser l'API ?

**Réponse :** Authentification par JWT, transmis sous forme de Bearer Token dans l'en-tête HTTP `Authorization`.

### Q3 — Permis bateau
**Statut : [RÉPONDUE]**  
**Référence :** BF27, annexe 2

**Question :** Le permis est-il obligatoire pour enregistrer un bateau, y compris un kayak ou un canoë ?

**Réponse :** Le permis sera exigé pour les embarcations motorisées soumises à l'obligation réglementaire, notamment au-delà de 4,5 kW (environ 6 CV). Les embarcations non soumises à cette obligation pourront être enregistrées sans numéro de permis.

Les modalités de vérification seront définies pendant le développement.

### Q4 — Organisateur et propriétaire
**Statut : [RÉPONDUE]**  
**Référence :** BF26

**Question :** L'organisateur doit-il être propriétaire du bateau utilisé ?

**Réponse :** Pour la V1, l'organisateur d'une sortie devra obligatoirement être propriétaire du bateau utilisé.

### Q5 — Filtres et recherche géographique
**Statut : [NON RÉPONDUE]**  
**Référence :** BF20–BF24

**Question :** Quels filtres doivent pouvoir être combinés lors de la recherche d'utilisateurs, de bateaux, de sorties et de réservations ? Quelles limites appliquer aux recherches par *bounding box*, notamment lorsqu'elles traversent le méridien 180° ?

**Réponse :** Aucune décision définitive n'a encore été prise sur les filtres et les limites géographiques.

### Q6 — Pagination
**Statut : [RÉPONDUE]**  
**Référence :** BF20–BF23

**Question :** Quelles règles de pagination appliquer aux listes de ressources ?

**Réponse :** Les listes seront paginées, avec une taille comprise entre 10 et 25 éléments par page. Les réponses seront au format JSON.

### Q7 — Règles de récurrence
**Statut : [RÉPONDUE]**  
**Référence :** Annexe 3

**Question :** Les sorties récurrentes doivent-elles être décrites par une liste de dates, des règles de calendrier ou les deux ? Plusieurs règles peuvent-elles appartenir à une sortie ?

**Réponse :** Le choix du mécanisme de récurrence est libre. L'organisation des règles et des dates sera définie pendant l'implémentation.

### Q8 — Modification des récurrences
**Statut : [RÉPONDUE]**  
**Référence :** Annexes 3–4

**Question :** Comment gérer les occurrences existantes lorsqu'une règle de récurrence est modifiée ?

**Réponse :** Les occurrences existantes seront conservées, qu'elles possèdent ou non des réservations. La modification d'une règle ne supprimera donc pas les occurrences précédemment créées.

### Q9 — Tarification globale
**Statut : [RÉPONDUE]**  
**Référence :** Annexes 3–4

**Question :** Comment calculer `totalPrice` en mode `GLOBAL` lorsqu'un utilisateur réserve seulement une partie des places ?

**Réponse :** Le prix total sera calculé à la volée lors de la réservation, selon les modalités tarifaires retenues. La formule précise sera définie lors de l'implémentation.

### Q10 — Réservation par l'organisateur
**Statut : [RÉPONDUE]**  
**Référence :** BF6, BF17

**Question :** L'organisateur peut-il réserver sa propre sortie ? Une réservation peut-elle changer d'occurrence ?

**Réponse :** Pour la V1, l'organisateur ne pourra pas réserver sa propre sortie. Il définira lui-même le nombre de places mises à disposition, afin de conserver les places nécessaires pour lui-même ou ses proches.

La gestion d'un changement d'occurrence sera précisée au moment de l'implémentation.

### Q11 — Réservations concurrentes
**Statut : [RÉPONDUE]**  
**Référence :** BF6, annexe 4

**Question :** Comment traiter plusieurs réservations demandant simultanément les dernières places disponibles ?

**Réponse :** Pour la V1, le principe sera « premier arrivé, premier servi ». Une réservation ne devra jamais entraîner un dépassement du nombre de places disponibles.

Un système de validation des réservations par l'organisateur pourra être étudié pour une V2.

### Q12 — Équipements et photos
**Statut : [RÉPONDUE]**  
**Référence :** Annexe 2

**Question :** Peut-on créer des équipements personnalisés et associer plusieurs photos à un bateau ?

**Réponse :** Les utilisateurs pourront créer des équipements personnalisés, avec un nom et une description, sans photographie associée.

Le modèle prévoit également la possibilité d'associer plusieurs photos à un même bateau.

### Q13 — Types de bateaux et motorisations
**Statut : [NON RÉPONDUE]**  
**Référence :** Annexe 2

**Question :** Le kayak et les motorisations électriques peuvent-ils être ajoutés aux valeurs définies dans l'annexe 2 ?

**Réponse :** Notre modèle contient déjà les kayaks et les moteurs électriques. Le contrôle du permis devra tenir compte de la puissance du moteur, notamment du seuil réglementaire d'environ 6 CV.

Les types supplémentaires n'ont pas encore fait l'objet d'une validation explicite.

### Q14 — Comptes professionnels
**Statut : [RÉPONDUE]**  
**Référence :** Annexe 1

**Question :** Quels contrôles doivent être appliqués aux informations des comptes professionnels, notamment au SIRET ?

**Réponse :** Pour la V1, aucune vérification externe du SIRET ne sera effectuée.

Une validation du format sera mise en place, notamment à l'aide d'une expression régulière permettant de vérifier la présence de 14 chiffres.

La vérification auprès d'une API officielle pourra être envisagée pour une V2.

### Q15 — Suppression et RGPD
**Statut : [RÉPONDUE]**  
**Référence :** BF8, BN6

**Question :** Quelles données doivent être supprimées ou anonymisées lors de la suppression d'un compte ? Que deviennent les anciennes sorties, réservations et embarcations ?

**Réponse :** Le traitement des suppressions respectera les obligations du RGPD.

Les données personnelles permettant d'identifier un utilisateur seront supprimées ou anonymisées selon les obligations de conservation applicables.

Les historiques de sorties et de réservations pourront être conservés sous une forme ne permettant plus d'identifier l'utilisateur, sous réserve de ne pas conserver indirectement des données personnelles identifiantes.

Les relations entre les ressources et les conséquences de la suppression seront prises en compte lors du développement.

### Q16 — Journal de pêche
**Statut : [RÉPONDUE]**  
**Référence :** BF7, BF12, BF16, BF18

**Question :** Comment organiser le journal de pêche et ses captures ? Faut-il créer plusieurs journaux pour un même utilisateur ?

**Réponse :** Chaque utilisateur disposera d'un seul carnet de pêche global.

Ce carnet regroupera toutes les captures de l'utilisateur, indépendamment des sorties effectuées.

Il n'y aura pas de carnet spécifique pour chaque sortie de pêche.

Les captures seront consultables et modifiables individuellement.

### Q17 — Location autonome de bateaux
**Statut : [RÉPONDUE]**  
**Référence :** Présentation, BF2

**Question :** Faut-il prévoir des locations de bateaux indépendantes des sorties de pêche ?

**Réponse :** La fonctionnalité de location autonome de bateaux est abandonnée pour ce projet.

Le périmètre de l'API sera centré sur les utilisateurs, les embarcations, les sorties de pêche, les réservations et les carnets de pêche.

### Q18 — Erreurs métier
**Statut : [RÉPONDUE]**  
**Référence :** BF25

**Question :** Quel format et quels codes HTTP utiliser pour les erreurs métier ?

**Réponse :** Les erreurs utiliseront une structure JSON commune comportant un code et un message explicatif.

Exemple :

```json
{
  "code": "BOOKING_CAPACITY_EXCEEDED",
  "message": "Le nombre de places disponibles est insuffisant."
}
```

Les principaux codes HTTP utilisés seront `400`, `401`, `403`, `404`, `409` et `422`.

### Q19 — HTTPS et performances
**Statut : [RÉPONDUE]**  
**Référence :** BN3, BN7, BN8

**Question :** Quel environnement de démonstration HTTPS et quels objectifs mesurables retenir pour le temps de réponse, la disponibilité et la montée en charge ?

**Réponse :** Les tests spécifiques de performance, les métriques de charge et les objectifs chiffrés de disponibilité sont retirés du périmètre de réalisation.

Aucune campagne dédiée de tests de charge ou de performance ne sera mise en place.

L'exigence HTTPS reste présente dans le cahier des charges et devra être prise en compte pour l'accès à l'API.

---

## Synthèse

**19 questions recensées :**
- **17 répondues**, avec des décisions retenues pour la V1 ou des choix d'implémentation laissés à l'équipe.
- **2 non répondues**, nécessitant encore une clarification.

Les principales décisions concernent l'authentification JWT, les règles de permis, la propriété des bateaux, les réservations, la pagination, les carnets de pêche et l'abandon de la location autonome.

Les deux points encore ouverts concernent les filtres de recherche géographique et la validation des types de bateaux et de motorisations supplémentaires.

Ces décisions serviront de référence pour la mise à jour de la spécification OpenAPI et la préparation du développement de l'API Fisher Fans.