# Yanspect

A product catalog API built for Yandex Backend School in 2022. The service imports products and nested categories, serves catalog trees, and tracks price changes. It uses FastAPI, PostgreSQL, and Nginx.

## Run locally

Requires Docker Compose and a free port 80.

```bash
docker network inspect yanspect >/dev/null 2>&1 || docker network create yanspect
docker compose up -d --build
```

Open the [API docs](http://localhost/docs) when the containers are ready. The repository also includes the original [OpenAPI specification](openapi.yaml).

Run the integration checks against the local test database. They import and delete sample catalog entries.

```bash
python3 my_unit_test.py http://localhost
```
