# Vanilla

Bakery product catalog and admin management web application built with Laravel 12, Blade, Vite, and Tailwind CSS.

## Tech Stack

- PHP `^8.2` and Laravel 12 (`laravel/framework: ^12.0`)
- Authentication: Laravel Breeze (`^2.3`)
- Frontend: Blade templates, Vite 7, Laravel Vite Plugin 2, Tailwind CSS, Alpine.js, Axios
- Testing and tooling: PHPUnit 11, Laravel Pint, Laravel Pail, Laravel Sail

## Project Structure

```text
.
├── app/
│   ├── Http/Controllers/
│   │   ├── Admin/          # CategoryController, DashboardController, ProductController
│   │   ├── Auth/           # Laravel Breeze authentication controllers
│   │   ├── CategoryController.php
│   │   ├── HomeController.php
│   │   ├── ProductsController.php
│   │   ├── ProfileController.php
│   │   └── TestimonyController.php
│   └── Models/             # Category, Product, Testimony, User
├── database/
│   ├── migrations/         # Users, cache, jobs, products, testimonies, categories, category_product
│   └── seeders/            # Admin, Category, Database, Product, Staff, Testimony seeders
├── public/
│   ├── css/                # Page-specific stylesheets (aboutUs, admin, home, navigation, products)
│   └── images/             # Logo_Vanilla.png, product photos, and jumbotron images
├── resources/views/
│   ├── admin/              # Categories, products, and testimonies management views
│   ├── auth/               # Breeze auth views
│   ├── components/         # Shared UI components (footer, modal, navigation, buttons, inputs)
│   └── aboutUs.blade.php
├── composer.json
├── package.json
└── vite.config.js
```

## Setup and Run

1. Clone the repository (default branch: `main`):
   ```bash
   git clone https://github.com/E-Fredrik/Vanilla.git
   cd Vanilla
   ```
2. Run the Composer setup script, which installs PHP and Node dependencies, copies `.env.example` to `.env`, generates the app key, runs migrations, and builds assets:
   ```bash
   composer run setup
   ```
3. Configure your database settings in `.env` (refer to `.env.example` in the repo; its exact contents were not included in the cached metadata).
4. Optionally seed sample data:
   ```bash
   php artisan db:seed
   ```
5. Start the development server, queue listener, and Vite watcher together:
   ```bash
   composer run dev
   ```

## Available Scripts

| Command | Description |
| --- | --- |
| `composer run setup` | Install dependencies, create `.env`, generate key, migrate, and build assets |
| `composer run dev` | Run `php artisan serve`, `php artisan queue:listen`, and `npm run dev` concurrently |
| `composer run test` | Clear config cache and run `php artisan test` |
| `npm run dev` | Start Vite dev server |
| `npm run build` | Build frontend assets with Vite |

## License

The underlying Laravel skeleton specifies the MIT license in `composer.json`.
