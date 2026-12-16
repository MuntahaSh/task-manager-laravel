# Task Manager

[**Live Demo**](https://task-manager-laravel-hl1r.onrender.com) *(The first load may take about a minute after inactivity while the free Render service wakes up.)*

A task management web application built with Laravel and Blade. It helps users organize their daily work by creating, viewing, updating, deleting, and tracking the status of tasks through a straightforward web interface.

## Features

- Create tasks for daily work.
- View and manage your task list.
- Update task details and status as work progresses.
- Delete tasks that are no longer needed.
- Register and sign in to a personal account.
- Manage account settings and profile information.

## Technology

### Backend

- PHP 8.2+
- Laravel 12
- Blade templates
- Livewire 3 and Livewire Volt for interactive components
- Laravel Jetstream and Fortify for authentication and account features
- Laravel Sanctum for API token support
- MySQL is the database configured by the example environment

### Frontend

- JavaScript (ES modules)
- Tailwind CSS 3, including Forms and Typography plugins
- Vite 7 with the Laravel and Tailwind Vite plugins
- Alpine.js and Preline
- FullCalendar 6
- SweetAlert2
- Axios, PostCSS, and Autoprefixer

### Development and testing packages

- Composer for PHP dependencies
- npm for JavaScript dependencies
- Pest and the Pest Laravel plugin
- Mockery
- Laravel Pint, Sail, Pail, Boost, Tinker, and Collision
- Concurrently for running local development processes

## Requirements

- PHP 8.2 or newer with the Laravel-required PHP extensions
- Composer
- Node.js and npm
- MySQL or another database supported by Laravel

## Installation

1. Clone the repository and open its directory.
2. Install PHP dependencies and create the local environment file:

   ```bash
   composer install
   cp .env.example .env
   php artisan key:generate
   ```

   In Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp`.

3. Configure the database connection and credentials in `.env`, and create the database you plan to use.
4. Run migrations and install the frontend packages:

   ```bash
   php artisan migrate
   npm install
   ```

5. Build the frontend assets:

   ```bash
   npm run build
   ```

## Run locally

Start the Laravel server, queue listener, and Vite development server with:

```bash
composer run dev
```

Open the local URL shown in the terminal, usually `http://localhost:8000`.

## Run tests

```bash
php artisan test
```

## License

The Composer project metadata declares the MIT license.
