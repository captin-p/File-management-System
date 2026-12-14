# Document Management System (DMS)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Framework: Django](https://img.shields.io/badge/Django-5.2-green.svg)](https://www.djangoproject.com/)
[![Database: PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791.svg)](https://www.postgresql.org/)

The Document Management System (DMS) is a self-hosted application for organizing, indexing, searching, and managing organizational documents. It combines Django-based document workflows, optical character recognition (OCR), organizational access controls, and structured file storage in a single application.

I established this project to address the challenges associated with fragmented document storage, manual indexing, and inefficient document retrieval. My objective is to develop a practical, maintainable foundation that organizations and developers can adapt to their document management requirements without depending exclusively on proprietary platforms.

## Project objectives

The project aims to centralize document management, make scanned records searchable, provide structured organizational access, and support independently managed deployments. I prioritize maintainable architecture, responsible information handling, reproducible development, and contributions that deliver measurable improvements to the application.

## Current functionality

| Capability | Description |
| --- | --- |
| Authentication and roles | The application provides user authentication and administrator, manager, and staff roles. |
| Organizational structure | Administrators can organize users and documents by company, department, and unit. |
| Document management | Authorized users can upload, browse, edit, and delete documents through the application. |
| OCR processing | Tesseract extracts text from supported images and PDF documents, with Poppler providing PDF rendering through `pdf2image`. |
| Search and indexing | Users can search document titles, tags, extracted text, departments, and dates. |
| Structured storage | Uploaded files are organized by department, year, and document type. |
| Document APIs | Authenticated JSON endpoints provide document listing and detail access. |
| Self-hosted deployment | Docker Compose configurations are provided for development and a PostgreSQL, Gunicorn, and Nginx deployment stack. |

The project is under active development as a codebase. This repository does not claim independent security certification, guaranteed regulatory compliance, or a particular level of adoption. Evaluate the software against your operational and security requirements before deploying it.

## Technical architecture

The application uses Django for request handling, authentication, business logic, and server-rendered interfaces. PostgreSQL is the primary database. The application stores uploaded documents on a local filesystem or Docker-managed volume and uses Tesseract and Poppler to support OCR processing.

| Component | Technology or responsibility |
| --- | --- |
| Application framework | Django 5.2, as specified by the current dependency range. |
| Database | PostgreSQL, with SQLite available as an explicit local development fallback. |
| Document processing | Tesseract, Pillow, Poppler, and `pdf2image`. |
| Frontend | Django templates and static assets. |
| Application server | Gunicorn for the supplied production configuration. |
| Reverse proxy | Nginx in the supplied production stack. |
| Containers | Docker and Docker Compose. |

```text
dms_project/              Django configuration and entry points
accounts/                 Authentication and organizational models
documents/                Document models, workflows, search, OCR, and APIs
templates/                Server-rendered application interfaces
static/                   Application static assets
media/                    Local uploaded-file storage
nginx/                    Reverse proxy configuration
Dockerfile                Container image definition
docker-compose.yml        Local development stack
docker-compose.prod.yml   Production-oriented stack
requirements.txt          Python dependencies
```

The `media/` directory is generated or populated at runtime and should not be committed to source control.

## Local development

### Prerequisites

Install a Python version supported by the selected Django release, pip, Git, Tesseract OCR, and Poppler. Install PostgreSQL for development that needs production database compatibility. Docker and Docker Compose provide an alternative to manual installation.

On Debian or Ubuntu, install the OCR and PDF utilities with:

```bash
sudo apt-get update
sudo apt-get install -y tesseract-ocr poppler-utils
```

### Installation

Clone the repository and create an isolated Python environment.

```bash
git clone https://github.com/captin-p/File-management-System.git
cd File-management-System
python -m venv .venv
```

Activate the environment on Linux or macOS with:

```bash
source .venv/bin/activate
```

On Windows PowerShell, use:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the Python dependencies.

```bash
python -m pip install -r requirements.txt
```

### Configuration

Create a local `.env` file from `.env.example`. On Linux or macOS, run `cp .env.example .env`. On Windows PowerShell, run `Copy-Item .env.example .env`.

The application loads configuration from environment variables and the local `.env` file.

| Variable | Purpose |
| --- | --- |
| `DJANGO_SECRET_KEY` | This value supplies the Django signing secret and must be unique for each deployment. |
| `DJANGO_DEBUG` | Set this value to `True` for local development and `False` for production. |
| `DJANGO_ALLOWED_HOSTS` | This comma-separated value specifies the permitted application hostnames. |
| `DJANGO_USE_SQLITE` | Set this value to `True` only when intentionally using SQLite for local development or testing. |
| `POSTGRES_DB` | This value identifies the PostgreSQL database. |
| `POSTGRES_USER` | This value identifies the database user. |
| `POSTGRES_PASSWORD` | This value supplies the database password and must be replaced with a strong secret. |
| `POSTGRES_HOST` | This value identifies the database host. |
| `POSTGRES_PORT` | This value identifies the database port, normally 5432. |

For local PostgreSQL development, create the database and user before running migrations. Never commit your real environment file or reuse sample secrets in production.

Apply migrations, create an administrator, and start the development server.

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) and use the Django administration interface at [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/) to configure companies, departments, units, and users.

### Docker development

The development Compose configuration starts a PostgreSQL database and a Django development server. Its sample credentials and debug configuration are intended exclusively for local use.

```bash
docker compose up -d --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

After the database is ready and migrations succeed, access the application at [http://127.0.0.1:8000/](http://127.0.0.1:8000/). Use `docker compose logs -f web` to inspect application logs during development.

## Document API

The application exposes the following authenticated endpoints.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/documents/` | This endpoint returns a document listing according to application permissions and supported filters. |
| GET | `/api/documents/<id>/` | This endpoint returns the details of an accessible document. |

The endpoints use the application's existing authentication and authorization mechanisms. They should not be treated as an independently versioned or public integration contract.

## Testing

The repository includes Django tests for organizational models, document upload workflows, authentication requirements, archive navigation, and API tag filtering.

After configuring an isolated development database, run:

```bash
python manage.py check
python manage.py test
python manage.py makemigrations --check --dry-run
```

Use a dedicated test database and synthetic documents. Test PostgreSQL-dependent changes against PostgreSQL rather than relying solely on SQLite. The presence of automated tests does not establish complete security coverage.

## Production deployment

The repository includes a production-oriented Docker Compose configuration using PostgreSQL, Gunicorn, and Nginx. This configuration is a starting point for deployment and requires environment-specific review and hardening.

Create a local `.env` from the example, configure unique credentials, set `DJANGO_DEBUG=False`, set the database hostname to `db` for the supplied Compose network, and configure the permitted hostnames.

```bash
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml exec web python manage.py migrate
docker compose -f docker-compose.prod.yml exec web python manage.py createsuperuser
docker compose -f docker-compose.prod.yml exec web python manage.py collectstatic --noinput
```

The supplied reverse proxy listens on HTTP port 80. Configure TLS and restrict network exposure before making a deployment accessible beyond a controlled environment.

Before processing confidential or personal information, review the complete authorization model, protected file delivery, file validation, database configuration, storage permissions, backups, logging, dependency security, and recovery procedures. Validate access control for users belonging to different organizational units, and perform an independent security assessment. Refer to the [Security Policy](SECURITY.md) for additional guidance.

## Development priorities

I intend to prioritize stronger authorization testing, secure document delivery, more robust OCR processing, deployment hardening, improved documentation, and a consistent automated testing workflow. These priorities describe intended improvements and should not be interpreted as functionality that has already been implemented.

## Contributing

I welcome focused contributions that improve the reliability, security, accessibility, and maintainability of this project. Please review the [Contribution Guidelines](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md) before submitting changes.

Report ordinary defects and feature requests through [GitHub Issues](https://github.com/captin-p/File-management-System/issues). Report suspected vulnerabilities privately in accordance with the [Security Policy](SECURITY.md).

## Maintainer and governance

I, Bright Konadu, maintain the project and oversee its technical direction, contribution review, documentation standards, and release decisions. I assess proposed changes against the project's objectives, the quality of the implementation, security implications, and long-term maintainability.

The project is independently maintained. External contributions are welcome, but acceptance remains subject to technical review.

**Maintainer:** [Bright Konadu (captin-p)](https://github.com/captin-p).

## License

The project's original source code and documentation are distributed under the [MIT License](LICENSE). Third-party dependencies and materials remain subject to their respective licenses.

Copyright (c) 2026 Bright Konadu.
