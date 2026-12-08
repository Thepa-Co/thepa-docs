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

## 08/12/2026 : rendu R2, API REST et CRUD

### Travail collectif

- Conventions de code et format d'erreur communs : structure `src/<ressource>/`, nommage en anglais, URI au pluriel, erreurs au format RFC 7807.

### Contributions par personne

- **Thomas PIET** :
  - Socle de l'API : Express 5 et TypeScript, structure par ressource (route, service, repository, schema), pool `pg` sur Neon et helper `withTransaction`, script de migration (`npm run db:migrate`), gestionnaire d'erreurs centralisé au format RFC 7807, Dockerfile et `docker-compose.yml`.
  - CRUD complet de la ressource Users sous `/api/v1/users` : création (201 + `Location`), liste, lecture, remplacement (PUT), modification partielle (PATCH) et suppression (204), avec les erreurs 400, 404 et 409.
  - Migration `001_create_users.sql` appliquée sur Neon : email unique sans tenir compte de la casse, rôle, `cinema_id` réservé au staff.
  - Sécurité des données : requêtes SQL paramétrées, mots de passe hachés avec `scrypt`, hash jamais renvoyé dans les réponses.

### Dépôts et version

- API : [#1 socle](https://github.com/Thepa-Co/web-services-thepa-api/pull/1), [#7 CRUD Users](https://github.com/Thepa-Co/web-services-thepa-api/pull/7) et [#14 PUT, préfixe `/api/v1` et structure](https://github.com/Thepa-Co/web-services-thepa-api/pull/14).