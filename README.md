# Mywebsite — Multi-Store E-Commerce Platform

A multi-store online shopping web application built with the **Laravel 7** PHP
framework. It provides a customer-facing storefront organised by product
category (electricals, clothing, footwear, perfumes, gift shop, accessories)
together with a separate, authenticated **admin panel** for managing the
product catalog.

## Features

- **Multi-store / multi-category storefront** — dedicated landing pages for
  each store type (electricals, clothing, footwear, perfumes, gift shop,
  accessories), a shop grid, and product detail pages.
- **Admin dashboard** — a full catalog management backend protected by a
  dedicated `admin` auth guard, with CRUD for:
  - Categories
  - Brands
  - Attributes and attribute values
  - Products (including product images and product attributes)
  - Site settings
- **Dual authentication** — separate login flows and guards for regular
  **users** (`web`) and **admins** (`admin`), configured in `config/auth.php`.
- **Repository pattern** — data access is abstracted behind repositories and
  contracts (`app/Repositories`, `app/Contracts`) for products, brands, and
  categories.
- **Toastr flash messages** via `yoeunes/toastr`.

## Tech Stack

| Layer            | Technology                                             |
| ---------------- | ------------------------------------------------------ |
| Framework        | Laravel 7 (PHP ^7.2.5)                                  |
| ORM              | Eloquent                                               |
| Authentication   | `laravel/ui` with `web` and `admin` guards             |
| Frontend build   | Laravel Mix / webpack, Bootstrap 4, jQuery, Vue 2, Sass |
| Notifications    | `yoeunes/toastr`                                        |
| Testing          | PHPUnit                                                 |
| Code style / CI  | StyleCI                                                 |

## Project Structure

```
app/
  Contracts/        Repository interfaces (Product, Brand, Category)
  Http/Controllers/ Public controllers + Admin/* controllers
  Models/           Eloquent models (Product, Category, Brand, Attribute, ...)
  Repositories/     Repository implementations
database/
  migrations/       Schema (users, roles, permissions, admins, categories,
                    attributes, brands, products, product images/attributes)
  seeds/            Seeders (Admins, Categories, Brands, Attributes, Settings)
resources/views/
  admin/            Admin panel views
  auth/             Authentication views
  site/             Storefront views (shops, product & shop layouts, grid)
  partials/         Shared header, footer, sidebar, flash messages
  layouts/          Base layouts
routes/
  web.php           Public storefront routes
  admin.php         Admin panel routes (prefixed /admin, auth:admin)
  api.php           API routes
```

### Key routes

**Storefront (`routes/web.php`)**

- `/` — welcome page
- `/home` — authenticated user dashboard
- `/electrical`, `/clothing`, `/footwears`, `/perfumes`, `/giftshop`,
  `/accessories` — per-store category pages
- `/electshopgrid` — shop grid
- `productdetails` — product detail resource

**Admin (`routes/admin.php`, prefix `/admin`, guard `auth:admin`)**

- `/admin` — dashboard
- `/settings` — site settings
- `categories`, `brands`, `attributes`, `products` — catalog CRUD

## Getting Started

### Prerequisites

- PHP 7.2.5+
- Composer
- Node.js & npm
- MySQL (or another database supported by Laravel)

### Installation

```bash
# 1. Install PHP dependencies
composer install

# 2. Install front-end dependencies
npm install

# 3. Create your environment file
cp .env.example .env

# 4. Generate the application key
php artisan key:generate

# 5. Configure your database credentials in .env
#    (DB_DATABASE, DB_USERNAME, DB_PASSWORD)

# 6. Run migrations and seed the database
php artisan migrate --seed

# 7. Build front-end assets
npm run dev        # or: npm run watch / npm run prod

# 8. Serve the application
php artisan serve
```

The app will be available at `http://localhost:8000`. The admin panel is at
`http://localhost:8000/admin`.

## Testing

```bash
php artisan test
# or
vendor/bin/phpunit
```

## License

This project is open-sourced software licensed under the
[MIT license](https://opensource.org/licenses/MIT). It is built on the Laravel
framework, which is also MIT licensed.
