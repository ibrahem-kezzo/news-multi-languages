# Multilingual News & Content Platform

A Laravel application for publishing multilingual news and managing posts, categories, users, and site settings. It combines public news pages with an authenticated dashboard and JSON API.

## Core Features

- Translation-backed posts, categories, and settings. Content language fields are configured for Arabic (`ar`), English (`en`), and French (`fr`); locale switching is enabled for English (`en`) and Arabic (`ar`).
- Admin dashboard for users, categories, posts, and settings, with Yajra DataTables listings.
- Policy-based authorization for dashboard actions, including admin checks and post-owner permissions.
- Sanctum-protected API access for the current user, settings, and category administration.
- Public pages for the news index, category listings, and individual posts.

## API Overview

Routes use the `/api` prefix. Authentication reflects the middleware declared in `routes/api.php`.

| Endpoint group | HTTP methods | Sanctum required |
|---|---|---|
| `/api/user` | `GET` | Yes |
| `/api/settings` | `GET` | Yes |
| `/api/categories`, `/api/categories/{id}`, `/api/categories-with-posts` | `GET` | No |
| `/api/post`, `/api/post/{post}` | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` | No |
| `/api/categoryadmin`, `/api/categoryadmin/{categoryadmin}` | `POST`, `PUT`, `PATCH`, `DELETE` | Yes |

The post listing accepts a `category_id` query parameter.

## Tech Stack

| Package | Version declared in manifest |
|---|---|
| PHP | `^8.1` |
| `laravel/framework` | `^10.0` |
| `laravel/sanctum`, `laravel/ui`, `laravel/tinker` | `^3.3`, `^4.5`, `^2.8` |
| `astrotomic/laravel-translatable` | `^11.15` |
| `mcamara/laravel-localization` | `^2.0` |
| `yajra/laravel-datatables`, `yajra/laravel-datatables-oracle` | `10.0`, `10.3.1` |
| `staudenmeir/eloquent-eager-limit`, `guzzlehttp/guzzle` | `^1.0`, `^7.2` |
| Composer dev: Faker, Pint, Sail, Mockery, Collision, PHPUnit, Ignition | `^1.9.1`, `^1.0`, `^1.18`, `^1.4.4`, `^7.0`, `^10.0`, `^2.0` |
| npm dev: `@popperjs/core`, `axios`, `bootstrap`, `laravel-vite-plugin`, `sass`, `vite` | `^2.11.6`, `^1.1.2`, `^5.2.3`, `^0.7.2`, `^1.56.1`, `^4.0.0` |

## Default Seeded Accounts

| Account | Email | Role | Password |
|---|---|---|---|
| Admin | `admin@example.com` | `admin` | Value of `SEED_USER_PASSWORD` in `.env` |

Set `SEED_USER_PASSWORD` to a unique password before running the seeder; user creation fails when it is unset or blank.

## Local Setup & Installation

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/ibrahem-kezzo/news-multi-languages.git
   cd news-multi-languages
   composer install
   npm install
   ```

2. Create and configure the environment:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

   Set database connection values in `.env` and set `SEED_USER_PASSWORD` to a unique password.

3. Create an empty database matching the `.env` settings, then run migrations and seed the admin account:

   ```bash
   php artisan migrate --seed
   ```

4. Run the test suite:

   ```bash
   php artisan test
   ```

5. Start the application and frontend asset server:

   ```bash
   php artisan serve
   npm run dev
   ```

   Build frontend assets with `npm run build`.

## Screenshots

<!-- Add screenshots when available:
![Public site](docs/screenshots/public-site.png)
![Admin dashboard](docs/screenshots/admin-dashboard.png)
-->
