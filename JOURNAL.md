# Journal du projet Thépa


## 19/11/2026 : cadrage R1

### Travail collectif

- Élaboration de la fiche de cadrage R1 : domaine, équipe, pile technique, ressources et endpoints prévus.

### Contributions par personne

- **Théo SALY** : Création des dépôts Git, mise en place de l'organisation GitHub [Thepa-Co](https://github.com/Thepa-Co) et initialisation du projet web.
- **Inacio RODRIGUES** : mise en place de la base de données Neon, mise en forme de la note de cadrage et mise en place du backlog du projet.
- **Hayat MEGHLAT** : réalisation de la maquette de la base de données.
- **Olivier DICK** : initialisation du projet mobile.
- **Thomas PIET** : initialisation du projet API.

### Dépôts et version

- Dépôt documentaire : [Thepa-Co/thepa-docs](https://github.com/Thepa-Co/thepa-docs), configuré comme remote `origin`.
- Dépôts applicatifs : [API](https://github.com/Thepa-Co/web-services-thepa-api), [application web](https://github.com/Thepa-Co/web-services-thepa-web-app) et [application mobile](https://github.com/Thepa-Co/web-services-thepa-mobile-app).
- Note de cadrage : [Fiche_Cadrage_R1_Theo_Saly_Inacio_Rodrigues_Hayat_Meghlat_Olivier_Dick_Thomas_Piet.pdf](https://github.com/Thepa-Co/thepa-docs/blob/main/Fiche_Cadrage_R1_Theo_Saly_Inacio_Rodrigues_Hayat_Meghlat_Olivier_Dick_Thomas_Piet.pdf).
- Journal : [JOURNAL.md](https://github.com/Thepa-Co/thepa-docs/blob/main/JOURNAL.md).
- Commit du cadrage créé et marqué par le tag `r1`.


## 08/12/2026 : CRUD + choix d’authentification R2

### Travail collectif

- Réflexion du choix d'authentification, autorisation et d'erreurs.
.

### Contributions par personne

- **Théo SALY** : Mise en place du CRUD complet "movies" + création de plusieurs collections Postman, organisés par ressource et avec leurs codes de réponse attendus, élaboration de la fiche des choix d'authentification, autorisation et erreurs
 et mise en forme du document.
- **Inacio RODRIGUES** : CRUD complet "screenings" (filtres film, cinéma et date ; `endsAt` calculé côté serveur) avec 17 tests Supertest, migration `005_create_screenings` et renumérotation des migrations 003 et 004 sur Neon, collection Postman "Screenings" (52 assertions), Node 24 imposé à l'équipe pour corriger les tests Testcontainers, relecture et validation des PR de l'équipe sur l'API (#7, #13, #14, #25, #26, #27, #29, #30, #31, #32).
- **Hayat MEGHLAT** : Mise en place de l'outillage de tests (Vitest + Supertest, base de test isolée via Testcontainers, migrations appliquées au démarrage, helper resetDb() avant chaque test), CRUD « bookings » (création, consultation, liste par utilisateur, PUT et PATCH) avec la migration bookings / booking_seats et 17 tests Supertest (PR #13, #27, #38), relecture et validation PR.
- **Olivier DICK** : Page d'accueil de l'application mobile (Ionic React), CRUD complet "rooms" (création, liste par cinéma, PATCH, PUT, suppression, 409 sur un nom déjà pris ou un changement de taille), CRUD "check-ins" (contrôle des billets à l'entrée), migration rooms et seats appliquée sur Neon, ajout dans la collection Postman d'un dossier "Tests Rooms" (37 requêtes : cas nominaux et cas d'échec 400, 404 et 409, erreurs vérifiées au format RFC 7807).
- **Thomas PIET** : Mise en place du socle de l'API (Express et TypeScript, structure par ressource, pool `pg` sur Neon, script de migration, erreurs au format RFC 7807, Docker), CRUD complet "users" (dont PUT et PATCH, mot de passe haché, hash jamais renvoyé), CRUD complet "cinemas" avec 8 tests Supertest, migrations `users` et `cinemas` appliquées sur Neon, ajout des requêtes PUT et des exemples de réponses (200, 400, 404, 409) dans la collection Postman.

### Dépôts et version

- Fiche des choix d'authentification, autorisation et d'erreurs : [Thepa-Co/thepa-docs](./Fiche_authentification_autorisation_et_erreurs_R2_Theo_Saly_Inacio_Rodrigues_Hayat_Meghlat_Olivier_Dick_Thomas_Piet.pdf)
- Documentation de l'API : [THEPA API Endpoints v1](https://thepa.docs.buildwithfern.com/thepa-api-endpoints-v-1/introduction).
- Postman : [Postman](https://www.postman.com/ynov00/thepa/collection/jsncmkn/thpa-api-endpoints-api-v1?sideView=agentMode).
- Commit et marqué par le tag `r2`.



## 11/12/2026 : Erreurs, validation, tests et OpenAPI

### Travail collectif

- Réflexion des choix d'erreurs, validation et tests


### Contributions par personne

- **Théo SALY** : Création des routes d’authentification, intégration de la page d’accueil web et développement des pages de connexion et d’inscription web, reliées à l’API.
- **Inacio RODRIGUES** : Contrat d'erreur RFC 7807 centralisé avec tests unitaires et documentation dans le README (#56), préfixe d'URI unique `/api/v1` et vérification des en-têtes `Location` (#60), formalisation des décisions communes sur les erreurs et le nommage des schémas Zod (thepa-docs#2), préparation de la clôture R3, relecture et validation des PR de l'équipe sur l'API (#50, #52, #53, #55, #57, #58, #59) et le web (#3, #4, #5).
- **Hayat MEGHLAT** : Documentation OpenAPI générée depuis les schémas Zod (zod-to-openapi, registre commun et schéma d'erreur Problem RFC 7807), documentation des routes Users avec exemples et réponses d'erreur, Swagger UI sur /docs et contrat brut sur /docs/openapi.json, test de validité du contrat avec swagger-parser lancé par npm test, section OpenAPI ajoutée au README, relecture et validation PR.
- **Olivier DICK** : Application mobile : pages de connexion, d'inscription et de compte reliées à l'API (contexte d'authentification et redirection après connexion), onglets Cinémas, Billets et Contrôle (réservé au staff), parcours de réservation (détail film et cinéma, choix de la séance et des places, paiement, billet) avec un test e2e Playwright connexion → réservation → paiement → billet (mobile#4). API : test de workflow complet sur Users (POST → GET → PATCH → DELETE → GET 404) (#53), `npm test` lancé à froid depuis un clone neuf de `develop` et section Tests du README (prérequis Node 24 et Docker, commandes, problèmes connus) (#55).
- **Thomas PIET** : Schémas Zod de Users (création, remplacement, modification partielle, paramètre `id` et représentation renvoyée sans mot de passe ni hash), corps stricts qui refusent un champ inconnu et le nomment dans `errors`, middleware de validation `validateBody` réutilisable et 12 tests Supertest du CRUD Users dont les cas 400, 404 et 409 (#34), nettoyage des entrées avec l'email normalisé avant validation (espaces retirés, minuscules) et son test (#52), exemples d'erreur RFC 7807 dans l'OpenAPI de Users pour chaque cas 400, 404 et 409, exemples de requête et de réponse pour PUT et PATCH, et test qui vérifie que chaque réponse documentée a un exemple (#59).

### Dépôts et version

- Commit et marqué par le tag `r3`.
