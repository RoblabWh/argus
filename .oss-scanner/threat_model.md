# ARGUS threat model

## What it is

ARGUS documents and analyses drone imagery for rescue operations. It is a FastAPI backend (`api/`), a React
frontend (`frontend/`), PostgreSQL, Redis, and Celery workers for mapping, detection, LLM descriptions and 3D
reconstruction. It runs on a laptop or server in the field and is reached by browsers on the same local network.

## Trust boundaries

- **The API has no authentication, by design.** Anyone who can reach the API port on the local network is a
  full user. Missing authentication, missing authorization between reports, and `allow_origins=["*"]` are known
  and not findings by themselves.
- **Files are the main untrusted input.** Images, thermal images, videos and report ZIPs come from drones, from
  other teams and from other ARGUS installations. A crafted file must not be able to compromise the host.

## Where untrusted input enters

- Image and video upload (`api/app/routers/images.py`, `reconstruction.py`): file names, JPEG/thermal R-JPEG
  content, and EXIF/XMP metadata parsed by exiftool, Pillow, OpenCV and `api/app/services/thermal/`.
- Report import (`api/app/routers/transfer.py` → `services/report_transfer.py`): ZIP archives from other
  installations. Path traversal (zip-slip), symlinks and unbounded extraction are in scope.
- Text rendered by the frontend: report and group names, image metadata, LLM-generated descriptions, and
  responses from external services (weather API, WebODM, DRZ backend).
- File paths built from request parameters anywhere under `reports_data/`.

## Out of scope

- The ML and reconstruction workers' model code (`detection/`, `detection_yolo/`, `reconstruction_*`) and git
  submodules (third-party code), except where they parse uploaded files.
- Denial of service through large or many uploads, or slow processing.
- The example credentials in `.env.example` (local database only, changed per install).
- Settings endpoints that make the server contact a URL the user configures (WebODM, DRZ backend): users are
  trusted with these.

## Severity

- **Critical:** code execution, or writing files outside `reports_data/`, from a crafted upload or report ZIP.
- **High:** reading arbitrary files on the host; zip-slip that overwrites application files.
- **Medium:** stored XSS through file names, metadata, report fields or LLM output.
- **Low:** crashes or excessive resource use from a malformed file.

## Running it in the scanner image

```
service postgresql start && redis-server --daemonize yes
cd /src/api && uvicorn app.main:app --host 127.0.0.1 --port 8000   # OpenAPI docs at /docs
```

Settings come from `/src/api/.env`. Uploaded data is stored in `/src/api/reports_data/`. The mapping worker
runs with `celery -A app.services.mapping.processing_manager worker -Q mapping` from `/src/api`.
