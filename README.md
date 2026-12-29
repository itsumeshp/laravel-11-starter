# Laravel 11 Starter

An admin panel starter for Laravel 11 with user management, roles, permissions, activity logs and Excel export.

## Features

- **Login:** sign in, registration and password reset with Laravel UI
- **Users:** create, edit, delete, and filter by status or date
- **Roles and permissions:** Super Admin, Admin and User roles
- **Activity log:** records changes to users, visible to Super Admin
- **Tables:** server-side DataTables, with Excel export for users
- **Languages:** a language switcher, with English text included
- **Locations:** state and city data you can seed by country

## Tech stack

Laravel 11, Blade, Bootstrap 5, jQuery, Vite, Spatie Permission, Spatie Activitylog, Yajra DataTables and Laravel Excel.

## Run locally

Requires PHP 8.2+, Composer, Node.js and MySQL.

```bash
git clone https://github.com/itsumeshp/laravel-11-starter.git
cd laravel-11-starter
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Create a MySQL database and set `DB_DATABASE`, `DB_USERNAME` and `DB_PASSWORD` in `.env`. Then run:

```bash
php artisan migrate --seed
composer run dev
```

Open http://localhost:8000. The seeder asks about dummy users and which countries to load, then prints the Super Admin login.

> **Important:** the seeded Super Admin uses a default password. Change it before you deploy.

## Project structure

```text
app/
  DataTables/     Table queries, columns and export
  Http/           Controllers, middleware and form requests
  Repositories/   Database access
  Services/       Business logic
database/seeders/ Roles, permissions, languages, locations and admin user
```
