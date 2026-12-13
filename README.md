# Tuna Doors & Windows

The website foundation for **Tuna Doors & Windows**, built with **Laravel 7**: a localized front page with maintenance mode, admin authentication, role/permission management, and site settings.

## What's included

- **Localized front page** — locale-prefixed routes and views via `mcamara/laravel-localization`.
- **Maintenance mode** — when the site status setting is closed, visitors see a maintenance page instead of the front page.
- **Authentication** — Laravel UI auth with registration disabled (admin-created accounts).
- **Roles & permissions** — Spatie Laravel Permission tables and middleware.
- **Site settings** — a `settings` table/model for site-wide configuration (including open/closed status).
- **Media & notifications** — Intervention Image for uploads, toast notifications via `yoeunes/toastr`.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 7.2.5+ / 8.0+, Laravel 7 |
| Frontend | Blade, Bootstrap 4, jQuery, Laravel Mix |
| Auth | Laravel UI |
| Permissions | Spatie Laravel Permission |
| Localization | `mcamara/laravel-localization` |
| Database | MySQL (via Eloquent migrations) |

## Getting started

### Requirements

- PHP 7.2.5 or higher
- Composer
- MySQL
- Node.js and npm

### Installation

```bash
git clone https://github.com/mohamedelfert/tunadoors.git
cd tunadoors

composer install
cp .env.example .env
php artisan key:generate
```

Set your database credentials in `.env`, then run:

```bash
php artisan migrate --seed
npm install
npm run dev
php artisan serve
```

Open `http://127.0.0.1:8000` for the front page.

## Testing

```bash
php artisan test
```
