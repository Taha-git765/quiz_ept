# Conventions EPT Quiz App

## Structure de dossiers

### Flutter (`app/`)
- `lib/features/auth/`
- `lib/features/quiz/`
- `lib/features/online/`
- `lib/features/leaderboard/`
- `lib/core/`

### Hono.js (`backend/`)
- `src/routes/`
- `src/websocket/`
- `src/db/`

## Règle Critique
La validation des réponses se fait UNIQUEMENT côté serveur backend. Le client Flutter n'effectue jamais de validation des réponses.

## Logique de jeu
Les 7 questions d'une session sont tirées aléatoirement dans la banque de la matière choisie.

## Format JSON des questions
Le fichier `questions.json` doit être un tableau d'objets respectant exactement le schéma de la table `questions` (voir `plan.md`).

Exemple :
```json
[
  {
    "id": "q1",
    "matiere": "Mathématiques",
    "annee": 2021,
    "enonce": "Quelle est la valeur de x...",
    "has_latex": 1,
    "has_image": 0,
    "image_path": null,
    "choix_a": "1",
    "choix_b": "2",
    "choix_c": "3",
    "choix_d": "4",
    "bonne_reponse": "b"
  }
]
```
