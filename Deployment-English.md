# Deployment

*[Diese Seite ist auch auf Deutsch verfügbar: Deployment](Deployment)*

## Dev vs. prod Compose

| | `docker-compose.yaml` (dev) | `docker-compose.prod.yml` (prod) |
|---|---|---|
| Postgres image | `postgres:18.3-alpine3.23` | `postgres:18.1-alpine3.23` *(different patch version — keep both in mind when upgrading)* |
| Backend/Frontend | built locally (`build: ./backend`), frontend started separately via `npm run dev` | prebuilt GHCR images, behind Traefik, own `SmartFactory` network |
| Network | default bridge | `mes-backend` (internal) + `SmartFactory` (for Traefik routing) |

## CI: image build (`.github/workflows/docker-publish.yml`, "Build and Push Docker Images to GHCR")

- **Trigger:** `push` to `main`, `pull_request` against `main`, `workflow_dispatch`.
- **Two jobs** (`build-backend`, `build-frontend`), building from `./backend`/`./frontend` with their respective `Dockerfile`.
- **Images:** `ghcr.io/<owner, lowercased>/meschede-backend` and `…meschede-frontend`, tagged `:latest` and `:sha-<7-char commit SHA>`.
- **Push condition:** images are also **built** on PRs (for validation), but are only actually **pushed** to GHCR on `push`/`workflow_dispatch` (`push: ${{ github.event_name != 'pull_request' }}`).
- `docker-compose.prod.yml` references exactly these images via `${MES_IMAGE_TAG:-latest}` — to pin to a specific commit, set `MES_IMAGE_TAG=sha-xxxxxxx`.

## Traefik routing (prod)

- Backend: `Host(mes-api.smartfactory.local)` → port 8000
- Frontend: `Host(mes.smartfactory.local)` → port 3000

## Operations on the NAS

RabbitMQ runs as its own Docker container on the Synology NAS (AMQP port `50450`, web UI `50451` — see [README → RabbitMQ Integration](https://github.com/Berufskolleg-Meschede/MESchede#rabbitmq-integration)). The real credentials are not in the repository.

## Environment files

See [Configuration](Configuration-English) for the full variable list from `backend/.env.example`, `backend/.env.db.example`, and `frontend/.env.example`.
