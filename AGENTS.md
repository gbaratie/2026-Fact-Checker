# Règles pour les agents — 2026-Fact-Checker

Collecte et exploration des données sur les candidats à la présidentielle 2026 (interviews YouTube, votes parlementaires, presse). Le README détaille sources, API et déploiement : s'y référer plutôt que dupliquer.

## Architecture
- `backend/` : FastAPI + SQLAlchemy async + Alembic, Python 3.12.
  - `app/api/routes.py` : routes publiques en lecture ; toute route d'écriture dépend de `require_ingestion_secret`.
  - `app/connectors/` : une source externe par module (YouTube, parlement, presse, programmes).
  - `app/ingestion/` : orchestration lancée par `.github/workflows/ingest.yml` (quotidien).
  - `app/services/` : logique métier (cohérence, classification LLM).
- `frontend/` : React + Vite + TypeScript, publié sur GitHub Pages.

## Commandes
- `make up` / `make down` : Postgres local (docker compose).
- `make migrate`, `make seed`, `make ingest`.
- `make test`, `make lint` (ruff). Front : `cd frontend && npm run build` (inclut `tsc`).

## Déploiement
- API sur Render (Docker), base Neon. Render ne redéploie qu'après un CI vert (`autoDeployTrigger: checksPass`).
- Front publié par `deploy-frontend.yml` seulement après un CI vert sur `main`.

## Règles
- Toute nouvelle route qui écrit ou déclenche un appel payant (OpenAI, YouTube) est protégée par `require_ingestion_secret`.
- Jamais de secret dans le dépôt ; en production, l'API refuse de démarrer sans `INGESTION_SECRET`.
- Nouvelle migration Alembic pour tout changement de modèle ; tester avec `make test` avant de pousser.
- Rester factuel et neutre : le contenu concerne des candidats réels, chaque donnée garde sa source.
