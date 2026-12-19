# Taskly Platform

**[Accéder à la démo en ligne](https://taskly-platform.onrender.com/)** · [Catalogue des services](https://taskly-platform.onrender.com/services.html) · [Annuaire des artisans](https://taskly-platform.onrender.com/artisans.html)

Taskly met en relation des particuliers et des artisans en Algérie. Un client peut trouver un professionnel par métier et par localité, lui envoyer une demande et suivre son intervention jusqu’à l’avis. L’artisan reçoit et traite ses demandes depuis son espace personnel.

## Essayer la démo

Le catalogue et l’annuaire sont accessibles sans compte. Choisissez un service, comme la plomberie ou la climatisation, puis filtrez les résultats par wilaya, commune ou mot-clé. Ouvrez un profil pour consulter la spécialité de l’artisan, son expérience et les avis disponibles.

L’envoi d’une demande et l’accès aux tableaux de bord nécessitent un compte. La page d’inscription propose un compte client ou artisan.

## Parcours utilisateur

### Côté client

1. Créez un compte client et connectez-vous.
2. Recherchez un artisan et ouvrez son profil. Décrivez le travail souhaité, indiquez l’adresse de l’intervention et ajoutez une date souhaitée si vous en avez une.
3. Suivez la réponse dans votre tableau de bord. Vous pouvez annuler une demande encore en attente.
4. Quand l’artisan marque l’intervention comme terminée, publiez une note de 1 à 5 et, si vous le souhaitez, un commentaire. Chaque intervention terminée peut recevoir un seul avis.

### Côté artisan

1. Créez un compte artisan et renseignez votre service, votre commune et votre expérience.
2. Consultez vos demandes dans le tableau de bord. Pour chaque demande en attente, vous pouvez l’accepter ou la refuser.
3. Après l’intervention, marquez la demande acceptée comme terminée. Si l’intervention ne peut pas avoir lieu, vous pouvez annuler la demande acceptée et indiquer le motif.
4. Mettez à jour votre profil et consultez les avis reçus depuis votre espace.

### Administration et support

Le tableau de bord d’administration permet de consulter l’activité de la plateforme, de gérer le catalogue, de bloquer ou réactiver des comptes et de consulter les signalements liés aux demandes. L’équipe peut aussi traiter les messages du support. L’auteur d’un message peut suivre son traitement avec son numéro de suivi et son adresse e-mail.

## Installation locale

Cette procédure installe une instance indépendante de la démo Render. Elle nécessite **Git**, **Node.js 22 ou 24 avec npm** et un serveur **MySQL** accessible.

### 1. Cloner le dépôt et installer les dépendances

```bash
git clone https://github.com/vbdouu/taskly-platform.git
cd taskly-platform
npm ci
```

### 2. Préparer la base de données

Importez le [schéma MySQL](database/taskly_db.sql) avec un compte autorisé à créer la base et ses tables. Remplacez `root` par votre compte d’administration MySQL si nécessaire.

```bash
mysql --user=root --password < database/taskly_db.sql
```

Le schéma crée une base vide. Pour tester l’inscription artisan, ajoutez au moins un service. Ouvrez une session MySQL sur cette base avec `mysql --user=root --password taskly_db`, puis exécutez cette requête.

```sql
INSERT INTO services (nom, description, image)
VALUES ('Plomberie', 'Installation et réparation de plomberie', '/images/services/plomberie.jpg');
```

### 3. Configurer l’application

Créez un fichier `.env` à la racine du dépôt. Utilisez un compte MySQL ayant accès à `taskly_db` et remplacez les valeurs d’exemple. Pour générer le secret de session, vous pouvez utiliser `node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"`.

```dotenv
PORT=3000
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=taskly_user
DB_PASSWORD=mot_de_passe_mysql
DB_NAME=taskly_db
DB_SSL=false
SESSION_SECRET=remplacer_par_le_secret_genere
```

Utilisez `DB_SSL=true` si votre serveur MySQL exige une connexion TLS. Git ignore le fichier `.env`.

### 4. Démarrer et vérifier

```bash
npm start
```

Ouvrez [http://localhost:3000](http://localhost:3000). Le catalogue de votre instance doit afficher le service ajouté à l’étape 2. Pour tester une demande de bout en bout, créez un compte client et un compte artisan dans deux sessions de navigateur distinctes, puis suivez les parcours ci-dessus.

## Architecture technique

Le serveur **Node.js et Express 5** sert les pages HTML, CSS et JavaScript ainsi que l’API JSON sous `/api`. Les scripts de l’interface appellent cette API sur la même origine. Côté serveur, les routes délèguent aux contrôleurs, qui appliquent les règles métier et utilisent les modèles pour interroger **MySQL** via `mysql2`.

| Chemin | Responsabilité |
| --- | --- |
| [`client/public/`](client/public/) | Pages, styles, scripts de l’interface et ressources statiques |
| [`server/server.js`](server/server.js) et [`server/app.js`](server/app.js) | Démarrage HTTP, configuration d’Express et montage des routes |
| [`server/routes/`](server/routes/) et [`server/controllers/`](server/controllers/) | Définition des endpoints, traitement des requêtes et règles métier |
| [`server/middleware/`](server/middleware/) | Contrôles de session et de rôle, réception des photos de profil |
| [`server/models/`](server/models/) et [`server/config/db.js`](server/config/db.js) | Accès aux données et pool de connexions MySQL |
| [`database/taskly_db.sql`](database/taskly_db.sql) | Schéma des comptes, profils, services, demandes, avis, signalements et messages du support |

L’authentification repose sur un cookie de session géré par `express-session`. Les mots de passe sont hachés avec `bcrypt`. Les routes privées vérifient la session et, selon l’opération, le rôle `client`, `artisan` ou `admin`. Les photos de profil sont reçues via `Multer` et enregistrées dans `client/public/uploads/profiles/`.

### API

| Préfixe | Fonction |
| --- | --- |
| `/api/auth` | Inscription, connexion, déconnexion et gestion du profil |
| `/api/services` | Liste et détail des services |
| `/api/artisans` | Recherche d’artisans et consultation des profils |
| `/api/demandes` | Envoi d’une demande et suivi de son statut côté client et artisan |
| `/api/avis` | Publication d’un avis après une intervention et consultation des avis d’un artisan |
| `/api/signalements` | Signalement d’un participant à une demande |
| `/api/contact` | Envoi d’un message au support et consultation de son statut |
| `/api/admin` | Statistiques et gestion des services, comptes et messages du support |

Par exemple, `GET /api/services` renvoie le catalogue en JSON. La recherche publique `GET /api/artisans` accepte les filtres `serviceId`, `wilaya`, `ville` et `recherche`.
