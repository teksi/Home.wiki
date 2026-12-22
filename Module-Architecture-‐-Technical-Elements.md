# Features and files :

## 1. Datamodel bootstrap and schema setup
- Feature: Initializes the base database structure for the template project.
- Necessary files:
  - datamodel/.pum.yaml
  - datamodel/changelogs/2026.0.1/00_db_extensions.sql
  - datamodel/changelogs/2026.0.1/01_schema.sql
  - datamodel/changelogs/2026.0.1/02_value_list_base.sql
- What it does:
  - Creates the core schemas: temp_sys, temp_vl, temp_od
  - Enables PostGIS and hstore
  - Defines base value-list tables
  - Configures install parameters and permissions

## 2. Application schema generation for the app layer
- Feature: Creates the temp_app schema dynamically during installation.
- Necessary files:
  - datamodel/.pum.yaml
  - datamodel/app/create_app.py
  - datamodel/app/__init__.py
- What it does:
  - Generates the app schema during datamodel install
  - Supports SRID and language configuration
  - Prepares the structure for app-specific SQL generation

## 3. Demo-data support
- Feature: Adds support for optional demo-data imports.
- Necessary files:
  - datamodel/.pum.yaml
  - datamodel/demo_data/template_demo.sql
  - .github/workflows/datamodel-dumps-documentation.yml
- What it does:
  - Allows a demo dataset to be installed with the datamodel
  - Adds reference to demo data in the dump/documentation workflow

## 4. Automated testing for schema integrity
- Feature: Adds test coverage to validate that the generated schemas are correct.
- Necessary files:
  - datamodel/tests/test_schemas.py
  - datamodel/tests/utils.py
  - datamodel/tests/static_tests.sh
  - datamodel/tests/README.md
  - datamodel/requirements-test.txt
- What it does:
  - Verifies schema layouts and no unexpected database objects
  - Provides reusable database test helpers
  - Runs static checks against model definitions

## 5. CI/CD workflow for datamodel validation and documentation output
- Feature: Ensures the datamodel is validated in GitHub Actions and generated artifacts are documented.
- Necessary files:
  - .github/workflows/datamodel-test.yml
  - .github/workflows/datamodel-dumps-documentation.yml
- What it does:
  - Installs and tests the datamodel in automation
  - Creates dump artifacts and documentation-related database exports

## 6. Developer quality and project maintenance automation
- Feature: Standardizes linting, formatting, dependency maintenance, and issue hygiene.
- Necessary files:
  - .pre-commit-config.yaml
  - .github/dependabot.yml
  - .github/workflows/stale.yml
  - .github/ISSUE_TEMPLATE/testbook.md
  - .github/PULL_REQUEST_TEMPLATE.md
- What it does:
  - Runs pre-commit formatting/linting
  - Keeps dependencies up to date
  - Automatically marks stale issues
  - Adds standard issue and PR templates

## 7. Local Docker / QGIS test environment
- Feature: Makes local development and testing easier in Dockerized QGIS-based setups.
- Necessary files:
  - .env.example
  - plugin/.docker/Dockerfile
  - plugin/.docker/run-docker-tests.sh
- What it does:
  - Sets up a database and QGIS test container
  - Provides a simple runner for plugin tests
  - Defines local environment variables for PostgreSQL and service config
