# Comedor Invisible

> Community food-sharing platform · Full-stack prototype

A prototype for sharing food portions within a local community, with map-based discovery, registration and sign-in, dish publishing and reservations.

## Architecture and status

The frontend JavaScript calls `/api/auth/` and `/api/dishes/` and requires Django to operate. The stack includes Django REST Framework, JWT, PostgreSQL/TimescaleDB and Nginx. Compose also starts Kafka and Zookeeper, but this does not establish a complete event pipeline.

## Local setup

Docker and Docker Compose are required. Host port 80 must be available; ports 5432 and 9092 are also published. Do not expose these ports to the Internet.

```bash
git clone https://github.com/albertomx2/comedor-invisible.git
cd comedor-invisible
```

Create a private development `.env` file:

```dotenv
SECRET_KEY=replace_with_a_long_random_value
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
POSTGRES_DB=comedor
POSTGRES_USER=comedor
POSTGRES_PASSWORD=replace_with_a_unique_password
POSTGRES_HOST=timescaledb
POSTGRES_PORT=5432
```

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs --tail=50 backend
```

Open http://localhost. Compose waits for PostgreSQL, runs migrations and collects static assets before starting Gunicorn. If an old Bitnami image is unavailable, review and update that portion of Compose. Image availability is not guaranteed.

Create an administrator account:

```bash
docker compose exec backend python manage.py createsuperuser
```

## Structure and data

- `frontend/`: pages, CSS and JavaScript.
- `backend/users`, `backend/dishes`: user and dish management.
- `nginx/conf.d`: static and API routing.

Map locations may reveal personal addresses. The database persists in `pgdata`. Use `docker compose down` to stop services; **`down -v` deletes volumes and their data.** Keep private backups of the database and settings.

## Verification

```bash
docker compose exec backend python manage.py check
docker compose exec backend python manage.py test
```

Test registration, sign-in, publishing and reservations in two sessions with synthetic data. Test files alone do not establish full coverage or successful results.

## Security and limitations

JWTs are stored in the browser. The current CORS configuration is permissive and the example environment enables DEBUG. Before production, restrict CORS and review authentication, authorization, validation, HTTPS, abuse prevention and location privacy. Leaflet, maps and fonts use third-party resources. The project has not been deployed or certified for real-world operation or food safety.
