# Architecture EPT Quiz App

## Modèle de données SQLite (Client Flutter)

### Table `questions`
- `id` (String, Primary Key)
- `matiere` (String)
- `annee` (Integer)
- `enonce` (String)
- `has_latex` (Integer/Boolean)
- `has_image` (Integer/Boolean)
- `image_path` (String, nullable)
- `choix_a` (String)
- `choix_b` (String)
- `choix_c` (String)
- `choix_d` (String)
- `bonne_reponse` (String)

### Table `sessions_solo`
- `id` (String, Primary Key)
- `matiere` (String)
- `score` (Integer)
- `duree_sec` (Integer)
- `joue_le` (DateTime/Timestamp)
- `user_id` (String, nullable)

## Modèle de données PostgreSQL (Serveur Hono.js)

### Table `users`
- `id` (UUID, Primary Key)
- `pseudo` (String, Unique)
- `email` (String, Unique)
- `password_hash` (String)
- `created_at` (Timestamp)
- `score_total` (Integer)

### Table `sessions_online`
- `id` (UUID, Primary Key)
- `room_code` (String, Unique)
- `matiere` (String)
- `joue_le` (Timestamp)
- `gagnant_id` (UUID, nullable, Foreign Key -> users.id)

### Table `participations`
- `id` (UUID, Primary Key)
- `session_id` (UUID, Foreign Key -> sessions_online.id)
- `user_id` (UUID, Foreign Key -> users.id)
- `score` (Integer)
- `forfait` (Boolean)

## Routes REST Backend

- `POST /auth/register` : Inscription
- `POST /auth/login` : Connexion
- `POST /auth/refresh` : Rafraîchir le token
- `POST /auth/logout` : Déconnexion
- `POST /rooms` : Créer une room
- `POST /rooms/:code/join` : Rejoindre une room
- `GET /rooms/:code` : Infos de la room
- `PATCH /rooms/:code/matiere` : Changer la matière de la room
- `POST /rooms/:code/start` : Lancer la partie
- `POST /scores` : Soumettre un score
- `GET /leaderboard` : Classement global
- `GET /leaderboard/me` : Classement du joueur

## Événements WebSocket

### Serveur -> Client
- `room_update` : Mise à jour de la liste des joueurs
- `game_start` : La partie commence
- `question_change` : Nouvelle question
- `score_update` : Mise à jour des scores
- `player_forfeit` : Un joueur s'est déconnecté
- `game_end` : Fin de la partie

### Client -> Serveur
- `ready` : Le joueur est prêt
- `answer` : Le joueur soumet une réponse
