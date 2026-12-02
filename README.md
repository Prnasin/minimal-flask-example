# Minimal Flask Application for RESTful APIs
![Swagger UI API documentation](swagger_ui.png)
This repository offers a minimal Flask application for RESTful APIs and can help you to quickly set up a REST API.

The following features are included in the application:

* Usage of endpoint blueprints
* Automated endpoint tests via pytest
* Production configuration for uwsgi
* API documentation using the OpenAPI 3 specification and Swagger UI

For more information, read [my blog post on Flask APIs](https://www.datascienceblog.net/post/programming/flask-api-development/).

## Setup

To set up the application, you need Python 3. After cloning the repository change to the project directory and install the dependencies via:

```
python3 -m pip install -r requirements.txt
```

## Development

To start the app in development mode, execute

```
./run_app_dev.sh
```

The application will then be available at `localhost:5000`. You can test the functionality manually using `curl`, e.g. via

```
curl localhost:5000/api/v1/path_for_blueprint_x/test
```

or through the automated tests, by running

```
pytest
```

The commands should output
```
{
  "msg": "I'm the test endpoint from blueprint_x."
}
```

and 

```
test/test_endpoints.py ....

============= 4 passed in 0.14s ==============
```

respectively.

To view the API documentation through the Swagger user interface, navivate your browser to `localhost:5000/api/docs`. 

## Production

To run the app in production, execute
```
./run_app_prod.sh
```

Now the application is served on `localhost:8600`. To run the automated tests for the production host, use

```
pytest --host http://localhost:8600
```

## Docker (Production Multi-Stage Build)

> **Compatibility & Production Notes:** [`src/api_spec.py`](src/api_spec.py) was updated to pass `metadata={"description": ...}` for `marshmallow==4.4.0` compatibility, and [`requirements.txt`](requirements.txt) pins tested runtime/test dependencies (with `gunicorn==27.0.1` in `Dockerfile` replacing `uwsgi`).

Build the production image (uses `python:3.11-slim`, Gunicorn on port `8600`, and non-root user `appuser`):

```bash
docker build -t minimal-flask-api:prod .
```

Verify the non-root container user and start the container mapped to host port `8080` (avoiding common host port `5000` collisions):

```bash
docker run --rm minimal-flask-api:prod id
docker run -d \
  --name flask-api-prod \
  -p 8080:8600 \
  --restart unless-stopped \
  minimal-flask-api:prod
```

Check container health (`(healthy)` after ~10s) and inspect Gunicorn logs:

```bash
docker ps --filter "name=flask-api-prod"
docker logs flask-api-prod
```

Verify endpoints and Swagger UI:

```bash
curl -i http://localhost:8080/api/v1/path_for_blueprint_x/test
curl -I http://localhost:8080/api/docs/
```

Open `http://localhost:8080/api/docs` in a browser to explore the interactive Swagger UI, or run the pytest suite against the running container:

```bash
python3 -m venv .test-venv && source .test-venv/bin/activate
pip install pytest requests openapi-spec-validator
pytest --host http://localhost:8080
deactivate && rm -rf .test-venv
```

Stop and remove the container when finished:

```bash
docker stop flask-api-prod && docker rm flask-api-prod
```
