# TP2 Backend : API REST sécurisée (JWT + Prisma)

API REST construite avec **Node.js** et **Express**. Elle gère l'inscription, la connexion et la gestion des utilisateurs, avec une authentification par **JSON Web Token (JWT)** et un accès aux données via **Prisma**.

## Fonctionnalités

- Inscription et connexion des utilisateurs
- Mots de passe hachés avec **bcrypt**
- Authentification par **JWT** et routes protégées par un middleware
- Opérations CRUD sur les utilisateurs
- Validation des données avec **express-validator**
- Sécurité : **helmet**, **CORS** et limitation du nombre de requêtes (**express-rate-limit**)
- Journalisation des requêtes avec **morgan**
- Gestion centralisée des erreurs

## Technologies

| Domaine | Outils |
|---|---|
| Serveur | Node.js, Express |
| Base de données | Prisma ORM (adaptateur libSQL) |
| Sécurité | JWT, bcrypt, helmet, rate limit |
| Validation | express-validator |
| Développement | nodemon, dotenv |

## Structure du projet

```
src/
  app.js           Configuration d'Express et des middlewares
  server.js        Point d'entrée du serveur
  routes/          Routes d'authentification et d'utilisateurs
  controllers/     Logique métier
  middlewares/     Authentification, limitation, erreurs
  validators/      Règles de validation
  utils/           Fonctions utilitaires
prisma/            Schéma de la base de données
```

## Installation

```bash
git clone https://github.com/DJERANEDJIMASNGAR/tp2-backend.git
cd tp2-backend
npm install
cp .env.example .env   # puis renseignez vos valeurs
npx prisma generate
npm run dev
```

Le serveur démarre avec nodemon. La route `GET /` renvoie un message confirmant que l'API fonctionne.

## Points d'entrée de l'API

| Méthode | Route | Description | Protégée |
|---|---|---|---|
| POST | `/api/auth/register` | Créer un compte | Non |
| POST | `/api/auth/login` | Se connecter et recevoir un token | Non |
| GET | `/api/users/profile` | Profil de l'utilisateur connecté | Oui |
| GET | `/api/users` | Liste des utilisateurs | Oui |
| GET | `/api/users/:id` | Détail d'un utilisateur | Oui |
| PUT | `/api/users/:id` | Modifier un utilisateur | Oui |
| DELETE | `/api/users/:id` | Supprimer un utilisateur | Oui |

Pour les routes protégées, envoyez l'en-tête `Authorization: Bearer <token>`.

## Auteur

**Djimasngar Djerane**, étudiant en 3e année de Développement d'Applications Web et Mobiles, N'Djamena (Tchad).

- GitHub : [DJERANEDJIMASNGAR](https://github.com/DJERANEDJIMASNGAR)
