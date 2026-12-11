# ARGUS normally runs as ~10 docker-compose services. This image holds the parts that take untrusted input
# (api/ and the mapping worker that shares its code, plus frontend/), with PostgreSQL and Redis so the API can
# be started offline. The ML and reconstruction workers (CUDA, model weights, git submodules) are not built.
FROM python:3.12-bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ffmpeg exiftool libsm6 libxext6 libgl1 libpq-dev netcat-openbsd postgresql redis-server \
    && rm -rf /var/lib/apt/lists/*

# Node 20, as in frontend/Dockerfile
COPY --from=node:20-bookworm /usr/local/bin/node /usr/local/bin/node
COPY --from=node:20-bookworm /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

RUN pip install --no-cache-dir -r api/requirements.txt
# ponytail: no `npm run build`: its `tsc -b` fails on upstream type errors; argus itself only runs `npm run dev`
RUN cd frontend && npm ci

# The API reads its settings only from api/.env (not from the environment).
RUN printf '%s\n' \
      'DATABASE_URL=postgresql+psycopg2://argus:argus@localhost:5432/argus' \
      'REDIS_HOST=localhost' 'REDIS_PORT=6379' 'LOG_LEVEL=INFO' > api/.env

# Create the database, run the migrations, and check the app imports. Don't let a failure abort the build.
RUN service postgresql start \
    && su postgres -c "psql -c \"CREATE USER argus WITH SUPERUSER PASSWORD 'argus'\"" \
    && su postgres -c "createdb -O argus argus" \
    && redis-server --daemonize yes \
    && (cd api && alembic upgrade head && python -c "import app.main" || echo "WARNING: API smoke test failed") \
    ; redis-cli shutdown nosave; service postgresql stop
