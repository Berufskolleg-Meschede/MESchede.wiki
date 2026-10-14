# Deployment

*This page is also available fully in English: [Deployment-English](Deployment-English)*

## Dev vs. Prod Compose

| | `docker-compose.yaml` (Dev) | `docker-compose.prod.yml` (Prod) |
|---|---|---|
| Postgres-Image | `postgres:18.3-alpine3.23` | `postgres:18.1-alpine3.23` *(abweichende Patch-Version — beim Aktualisieren beide im Blick behalten)* |
| Backend/Frontend | lokal gebaut (`build: ./backend`), Frontend separat per `npm run dev` | vorgefertigte GHCR-Images, hinter Traefik, eigenes `SmartFactory`-Netzwerk |
| Netzwerk | Standard-Bridge | `mes-backend` (intern) + `SmartFactory` (für Traefik-Routing) |

## CI: Image-Build (`.github/workflows/docker-publish.yml`, „Build and Push Docker Images to GHCR“)

- **Trigger:** `push` auf `main`, `pull_request` gegen `main`, `workflow_dispatch`.
- **Zwei Jobs** (`build-backend`, `build-frontend`), bauen aus `./backend`/`./frontend` mit dem jeweiligen `Dockerfile`.
- **Images:** `ghcr.io/<owner, kleingeschrieben>/meschede-backend` und `…meschede-frontend`, mit den Tags `:latest` und `:sha-<7-stelliger Commit-SHA>`.
- **Push-Bedingung:** Images werden auch bei PRs **gebaut** (zur Validierung), aber nur bei `push`/`workflow_dispatch` tatsächlich nach GHCR **gepusht** (`push: ${{ github.event_name != 'pull_request' }}`).
- `docker-compose.prod.yml` referenziert exakt diese Images über `${MES_IMAGE_TAG:-latest}` — zum Pinnen auf einen bestimmten Commit kann `MES_IMAGE_TAG=sha-xxxxxxx` gesetzt werden.

## Traefik-Routing (Prod)

- Backend: `Host(mes-api.smartfactory.local)` → Port 8000
- Frontend: `Host(mes.smartfactory.local)` → Port 3000

## Betrieb auf dem NAS

RabbitMQ läuft als eigener Docker-Container auf dem Synology-NAS (AMQP-Port `50450`, Web-UI `50451` — siehe [README → RabbitMQ Integration](https://github.com/Berufskolleg-Meschede/MESchede#rabbitmq-integration)). Die echten Zugangsdaten liegen nicht im Repository.

## Environment-Dateien

Siehe [Konfiguration](Konfiguration) für die vollständige Variablenliste aus `backend/.env.example`, `backend/.env.db.example` und `frontend/.env.example`.
