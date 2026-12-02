# Cloud Intern Assignment Submission: Containerizing a Flask REST API with Docker

**Submitted To:** AlgoAnalytics (Cloud Intern Technical Assignment)  
**Candidate:** APARNA SINGH  
**Date:** December 2, 2026  
**Upstream Repository:** https://github.com/mattheiter/minimal-flask-example  
**Forked Repository:** https://github.com/Prnasin/minimal-flask-example  
**Environment:** `Docker version 29.10.1, build c48360f51c` (`buildx v0.39.1`, Engine `29.5.2`, `linux/arm64`)

---

## 1. Objective & Architecture Summary

Containerized and verified the `minimal-flask-example` REST API (Flask Blueprints + OpenAPI 3 specification + Swagger UI) using a production-hardened, multi-stage Docker build served by Gunicorn.

### Key Engineering & Production Decisions
- **Multi-stage build (`python:3.11-slim`):** Isolates virtualenv creation and dependency installation in `/opt/venv` inside a `builder` stage before copying only `/opt/venv` and runtime files (`src/`, `wsgi.py`) into a minimal `runtime` image—cutting disk footprint from `1.72GB` (`433MB` content size) on a single-stage `python:3.11` baseline to `314MB` (`67.7MB` content size), an **81.7% reduction**.
- **Deterministic dependencies & `.dockerignore`:** Pinned all runtime/test dependencies in `requirements.txt` and `gunicorn==27.0.1` in `Dockerfile` (removing unused `uwsgi`), while `.dockerignore` excludes `.git`, virtual environments, tests, and local artifacts (`5.83kB` initial context; `11.7s` clean build).
- **Production WSGI server:** Replaced Flask's single-threaded dev server with Gunicorn (`27.0.1`, `2` `gthread` workers) bound to `0.0.0.0:8600` with access and error logs streamed to `stdout`/`stderr`.
- **Least privilege & health checks:** Runs as non-root `appuser` (`UID 10001`, `GID 10001`) with a zero-dependency Python stdlib `HEALTHCHECK` polling `/api/v1/path_for_blueprint_x/test`.

---

## 2. Final `Dockerfile`

```dockerfile
# Stage 1: Builder (isolated virtualenv & dependencies)
FROM python:3.11-slim AS builder
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /build
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt \
    && pip install --no-cache-dir gunicorn==27.0.1

# Stage 2: Minimal Runtime Image
FROM python:3.11-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PATH="/opt/venv/bin:$PATH"
WORKDIR /app
RUN groupadd --gid 10001 appgroup \
    && useradd --uid 10001 --gid appgroup --shell /usr/sbin/nologin --create-home appuser
COPY --from=builder /opt/venv /opt/venv
COPY --chown=appuser:appgroup src/ ./src/
COPY --chown=appuser:appgroup wsgi.py ./
USER appuser
EXPOSE 8600
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8600/api/v1/path_for_blueprint_x/test', timeout=3)" || exit 1
CMD ["gunicorn", "--bind", "0.0.0.0:8600", "--workers", "2", "--threads", "2", \
     "--access-logfile", "-", "--error-logfile", "-", "wsgi:app"]
```

## 3. Commands Executed

| # | Purpose | Command |
|---|---|---|
| 1 | Clone forked repository | `git clone https://github.com/Prnasin/minimal-flask-example.git` |
| 2 | Build multi-stage production image | `docker build -t minimal-flask-api:prod .` |
| 3 | Benchmark vs. `python:3.11` baseline | `docker images minimal-flask-api && docker rmi minimal-flask-api:baseline` |
| 4 | Verify non-root container identity | `docker run --rm minimal-flask-api:prod id` |
| 5 | Start detached container (`8080 -> 8600`) | `docker run -d --name flask-api-prod -p 8080:8600 --restart unless-stopped minimal-flask-api:prod` |
| 6 | Confirm `(healthy)` state & inspect logs | `docker ps --filter "name=flask-api-prod" && docker logs flask-api-prod` |
| 7 | Smoke test API & Swagger UI via `curl` | `curl -i http://localhost:8080/api/v1/path_for_blueprint_x/test && curl -I http://localhost:8080/api/docs/` |
| 8 | Run automated API & OpenAPI test suite | `pytest -v test/test_endpoints.py --host http://localhost:8080` |
| 9 | Container cleanup (post-verification) | `docker stop flask-api-prod && docker rm flask-api-prod` |

---

## 4. Verification Results

### Image Footprint, Non-Root Identity & Health Status
```text
IMAGE                        ID             DISK USAGE   CONTENT SIZE
minimal-flask-api:baseline   e9b2574b0e03       1.72GB          433MB
minimal-flask-api:prod       bdaa17f71463        314MB         67.7MB

$ docker run --rm minimal-flask-api:prod id
uid=10001(appuser) gid=10001(appgroup) groups=10001(appgroup)

$ docker ps --filter "name=flask-api-prod"
CONTAINER ID   IMAGE                    COMMAND                  STATUS                        PORTS                                         NAMES
b0c01d26eec6   minimal-flask-api:prod   "gunicorn --bind 0.0…"   Up About a minute (healthy)   0.0.0.0:8080->8600/tcp, [::]:8080->8600/tcp   flask-api-prod
```

### HTTP Smoke Tests (`curl`) & Automated Suite (`pytest`)
```text
$ curl -i http://localhost:8080/api/v1/path_for_blueprint_x/test
HTTP/1.1 200 OK
Server: gunicorn
Content-Type: application/json
Content-Length: 50

{"msg":"I'm the test endpoint from blueprint_x."}

$ curl -I http://localhost:8080/api/docs/
HTTP/1.1 200 OK
Server: gunicorn
Content-Type: text/html; charset=utf-8
Content-Length: 1375
```

```text
$ pytest -v test/test_endpoints.py --host http://localhost:8080
collected 5 items

test/test_endpoints.py::test_blueprint_x_test PASSED [ 20%]
test/test_endpoints.py::test_blueprint_y_test PASSED [ 40%]
test/test_endpoints.py::test_blueprint_x_plus PASSED [ 60%]
test/test_endpoints.py::test_blueprint_x_minus PASSED [ 80%]
test/test_endpoints.py::test_swagger_specification PASSED [100%]

======================== 5 passed, 2 warnings in 0.58s =========================
```

### Gunicorn Startup & HTTP Access Logs (`docker logs flask-api-prod`)
```text
[2026-12-02 15:27:44 +0000] [1] [INFO] Starting gunicorn 27.0.1
[2026-12-02 15:27:44 +0000] [1] [INFO] Listening at: http://0.0.0.0:8600 (1)
[2026-12-02 15:27:44 +0000] [1] [INFO] Using worker: gthread
[2026-12-02 15:27:44 +0000] [7] [INFO] Booting worker with pid: 7
[2026-12-02 15:27:44 +0000] [8] [INFO] Booting worker with pid: 8
127.0.0.1 - - [02/Dec/2026:15:27:49 +0000] "GET /api/v1/path_for_blueprint_x/test HTTP/1.1" 200 50 "-" "Python-urllib/3.11"
172.17.0.1 - - [02/Dec/2026:15:28:58 +0000] "GET /api/v1/path_for_blueprint_x/test HTTP/1.1" 200 50 "-" "curl/8.7.1"
172.17.0.1 - - [02/Dec/2026:15:28:58 +0000] "HEAD /api/docs/ HTTP/1.1" 200 0 "-" "curl/8.7.1"
172.17.0.1 - - [02/Dec/2026:15:28:59 +0000] "POST /api/v1/path_for_blueprint_x/plus HTTP/1.1" 200 31 "-" "python-requests/2.32.5"
172.17.0.1 - - [02/Dec/2026:15:28:59 +0000] "GET /api/swagger.json HTTP/1.1" 200 1700 "-" "Python-urllib/3.9"
```

### Browser Verification (`http://localhost:8080/api/docs/#/`)
![Swagger UI Verification](swagger_ui_verification.png)

---

## 5. Problems Faced & Resolutions

| # | Problem Observed | Root Cause | Resolution |
|---|---|---|---|
| 1 | Container entered a crash loop (`Restarting (1)`) on initial startup with `TypeError: Field.__init__() got an unexpected keyword argument 'description'` in `src/api_spec.py` (`HaltServer: <HaltServer 'Worker failed to boot.' 3>`). | Upstream `requirements.txt` did not pin versions, resolving `marshmallow==4.4.0`, which removed legacy keyword arguments on `Field.__init__()`. | Migrated `InputSchema` and `OutputSchema` in `src/api_spec.py` to `metadata={"description": "..."}`, pinned all tested dependencies in `requirements.txt`, rebuilt, and confirmed `(healthy)`. |
| 2 | Upstream `app.ini` binds uWSGI `http-socket` to `127.0.0.1:8600` and requires C compilation, while `wsgi.py` defaults to Flask's dev server. | Loopback binding inside a container blocks host port-forwarding (`-p 8080:8600`), and unused uWSGI adds unnecessary build dependencies. | Replaced `uwsgi` with pinned `gunicorn==27.0.1` bound to `0.0.0.0:8600` inside a non-root (`appuser`, UID `10001`) multi-stage `python:3.11-slim` image (`314MB` disk / `67.7MB` content). |
| 3 | `test/test_endpoints.py` requires OpenAPI schema validation (`openapi_spec_validator.validate_spec_url`) in addition to endpoint HTTP checks. | The test suite includes 5 tests (adding `test_swagger_specification` against `/api/swagger.json`) rather than the 4 documented in upstream `README.md`. | Installed `openapi-spec-validator` alongside `pytest` and `requests` in an isolated test environment; all 5 tests passed (`5 passed in 0.58s`). |
