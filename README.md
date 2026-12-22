# Academico

Open-source school management for small and medium institutions: courses, enrollments, attendance, grades, invoicing and reports.

[![CI](https://github.com/academico-sis/academico/actions/workflows/ci.yml/badge.svg)](https://github.com/academico-sis/academico/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/academico-sis/academico)](https://github.com/academico-sis/academico/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Website](https://academico-sis.github.io/www/) · [Documentation](https://academico-sis.github.io/www/docs/) · [Discussions](https://github.com/academico-sis/academico/discussions) · [Hosted version](https://academico-sis.github.io/www/#open-source)

| Dashboard | Enrollments | Attendance |
|---|---|---|
| ![The administrator dashboard, with the figures of the period and the calendar of the day](.github/screenshots/admin-dashboard.png) | ![The list of enrollments, with filters by period, status and scholarship](.github/screenshots/enrollments.png) | ![The attendance monitor, with the absences per student and the courses with missing attendance](.github/screenshots/attendance-monitor.png) |

## Getting started

This application runs in Docker using FrankenPHP (a modern PHP application server built on Caddy) and MariaDB.

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/), or Docker Engine with the Compose plugin

Nothing else is needed on your machine: PHP, Composer and Node run inside the containers.

### Quick start

1. Clone the repository:

```bash
cd academico
```

2. Start the containers and wait until the application is ready:

```bash
docker compose up -d --wait
```

The first run builds the image and installs the dependencies, which takes a few minutes. You can follow the progress with `docker compose logs -f app`.

This starts three services:
- **app** — the FrankenPHP application server on `http://localhost:8080`
- **assets** — builds the frontend assets, and rebuilds them when you edit `resources/css`
- **mariadb** — a MariaDB 11 database server on port `3306`

On startup, the app container creates `.env` from `.env.example` if it does not exist, installs the Composer dependencies, generates the application key and runs the database migrations.

3. Create the administrator account and the reference data:

```bash
docker compose exec app php artisan db:seed
```

4. Open `http://localhost:8080` in your browser and log in with `admin@academico.test` / `secret`.

5. Go to **Settings > General settings** to enter your institution's name, logo, language, timezone and currency, and to enable the features you need, such as certificates. These settings are stored in the database, not in `.env`.

### Sample data

To explore the application with sample courses, students and enrollments, rebuild the database with the test seeder instead. **This deletes all existing data.**

```bash
docker compose exec app php artisan migrate:fresh --seeder=TestSeeder
```

Then log in with `admin@academico.test` / `secret`. The test seeder also creates `secretary@academico.test`, `teacher@academico.test` and `student@academico.test`, with the same password.

### Changing the ports

If port `8080` or `3306` is already used on your machine, set other ports when starting the containers:

```bash
APP_PORT=8081 FORWARD_DB_PORT=3307 docker compose up -d --wait
```

You can also add these two variables to your `.env` file.

### Running commands inside the container

All PHP and artisan commands should be run inside the `app` container:

```bash
# Run tests (they use an in-memory SQLite database, not the MariaDB data)
docker compose exec app php artisan test

# Run the linter
docker compose exec app ./vendor/bin/pint

# Run any artisan command
docker compose exec app php artisan <command>
```

### How the development setup works

Your checkout is mounted into the containers, so code changes are visible immediately. The `vendor` and `node_modules` directories are kept in Docker volumes rather than on your machine, which avoids slow file sharing on macOS and Windows. These two directories therefore stay empty on the host.

After pulling changes that modify `composer.lock` or `package-lock.json`, restart the containers to install the new dependencies:

```bash
docker compose restart
```

Set `AUTO_MIGRATE=false` in the `app` service environment if you prefer to run the migrations yourself.

### Stopping the environment

```bash
docker compose down          # Stop containers (data is preserved in Docker volumes)
docker compose down -v       # Stop containers and delete the database and dependency volumes
```

## Reporting bugs and asking questions

- **You have found a bug and can describe it**: [open an issue](https://github.com/academico-sis/academico/issues/new/choose) with the bug report form. Say what happened and what you expected instead, how to reproduce it, and which version you run. Search the [existing issues](https://github.com/academico-sis/academico/issues) first.
- **You are not sure, you have a question, or something does not work and you cannot tell why**: start a [discussion](https://github.com/academico-sis/academico/discussions) instead, and the developers of the project will help you find out what is going on. This is also the right place if you cannot fill in the bug report form, for example because you cannot reproduce the problem or do not know which version you run. If the discussion uncovers a bug, it becomes an issue.
- **You have an idea or a need**: share it in the [Ideas](https://github.com/academico-sis/academico/discussions/categories/ideas) category of the discussions.
- **You have found a security problem**: do not post it publicly, follow the [security policy](SECURITY.md).

Do not post personal data (names, emails, phone numbers of students) or secrets in issues and discussions: remove them from screenshots and logs first.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to submit changes. The [documentation](docs/README.md) explains the vocabulary of the domain and the business rules behind the features, and lists open questions that make good first contributions. Notable changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Open source and the hosted version

Academico is fully open source: every feature is in this repository, under the MIT license, and there is no paid edition with extra features. You can self-host it for free.

A [hosted version](https://academico-sis.github.io/www/#open-source) is also offered, for schools that prefer not to run a server. It sells the service around the software (hosting, setup, data migration, backups, updates and support), not the software itself. Even though the pricing is calculated to cover the hosting costs, the small margin that is generated from the SaaS revenue help funds the maintenance of this project.

## Hosting in production

`docker-compose.yml` is meant for development. Production runs the image built from the same `Dockerfile`, published on Docker Hub as [`academicosis/academico`](https://hub.docker.com/r/academicosis/academico). The documentation explains how to [serve several institutions from one install](docs/hosting/multi-tenancy.md), including behind Traefik, and how to [upgrade from a Backpack version](docs/hosting/upgrading-from-backpack.md) (before 2026).

## License

Academico is open-source software licensed under the [MIT License](LICENSE).
