# Course

A Laravel 12 application starter repository.

This repository currently contains the standard Laravel application foundation and its default welcome page. It is a development starting point, not a published course platform or learning management system.

[النسخة العربية](README.ar.md) · [Laravel Documentation](https://laravel.com/docs)

## Technology stack

- PHP `^8.2`
- Laravel Framework `^12.0`
- Laravel Tinker `^2.10.1`
- Vite `^7.0.7`
- Tailwind CSS `^4.0.0`
- Axios `^1.11.0`
- PHPUnit `^11.5.50` (development dependency)

The exact installed dependency versions are defined by `composer.lock` and `package-lock.json`, when present.

## Current repository scope

The current codebase includes:

- Laravel's default web route serving the welcome view.
- The standard User model and its factory.
- Default users, cache, and jobs migrations.
- Basic Vite, JavaScript, and Tailwind CSS entry points.
- Example unit and feature tests.

No course-management, enrollment, lesson, instructor, or student workflows are currently implemented in the inspected application code. This README intentionally describes only the verified starter functionality.

## Requirements

- PHP 8.2 or later, with the extensions required by Laravel 12.
- Composer 2.
- Node.js and npm.
- A database supported by Laravel, or SQLite for local development.

## Setup

Clone the repository and install the dependencies:

```bash
git clone https://github.com/Alomary-Ali/course.git
cd course
composer install
```

Create the environment file and application key:

```bash
cp .env.example .env
php artisan key:generate
```

Configure your database connection in `.env`, then run migrations:

```bash
php artisan migrate
```

Install frontend dependencies and start Vite:

```bash
npm install
npm run dev
```

In a separate terminal, start the Laravel development server:

```bash
php artisan serve
```

Open the local URL printed by Artisan.

> On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp` if the shell does not resolve the Unix-style command.

## Useful commands

| Command | Purpose |
| --- | --- |
| `php artisan serve` | Start the local PHP development server |
| `php artisan migrate` | Run database migrations |
| `php artisan test` | Run the Laravel test suite |
| `./vendor/bin/pint` | Format PHP code |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build frontend assets for production |

The repository defines a Composer `setup` script and a concurrent `dev` script. Review their commands before using them in environments with existing data or services.

## Project structure

```text
app/
  Http/Controllers/
  Models/
  Providers/
database/
  factories/
  migrations/
  seeders/
resources/
  css/
  js/
  views/
routes/
  console.php
  web.php
tests/
  Feature/
  Unit/
```

## Testing

Run the existing test suite with:

```bash
php artisan test
```

The repository includes Laravel example tests. No current test result or coverage percentage is claimed by this README.

## Security

- Never commit `.env`, credentials, API tokens, or private keys.
- Keep `.env.example` limited to placeholder values.
- Review dependencies and apply security updates regularly.
- Report suspected vulnerabilities privately to the repository maintainer.

## Contributing

1. Create a focused branch for your change.
2. Keep changes consistent with Laravel conventions.
3. Add or update tests for behavior changes.
4. Run the relevant tests and frontend build before opening a pull request.
5. Describe what changed and how it was verified.

## License

The repository currently declares the MIT license in `composer.json`. Confirm that a matching license file is present before redistributing the project.
