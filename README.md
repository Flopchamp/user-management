# User Management System

A Laravel 12 application with two user roles and an admin-only area for managing
accounts. Built on Laravel Breeze for authentication, with role checks added on
top.

## What it does

**Roles.** Users carry a `role` column (`admin` or `user`), added by the
`add_role_to_users_table` migration. `User::isAdmin()` is the single check.

**Admin area.** Routes under `/admin` are wrapped in `AdminMiddleware`, which
aborts with 403 for anyone who is not an admin. Inside it, `UserController` is a
full resource controller — index, create, store, show, edit, update, destroy —
so admins can manage every account.

**Accounts.** Registration, login, password reset and email verification come
from Laravel Breeze. Users can edit or delete their own profile via
`ProfileController`.

That is the whole scope — one model, one middleware, one admin resource.

## Running it

Requires PHP 8.2+, Composer and Node.js.

```bash
composer install
npm install

cp .env.example .env
php artisan key:generate
# set your database connection in .env

php artisan migrate
npm run dev
php artisan serve
```

## Creating the first admin

New accounts register as `user`. Promote one from the console:

```bash
php artisan tinker
>>> App\Models\User::where('email', 'you@example.com')->update(['role' => 'admin']);
```

## Stack

Laravel 12 · PHP 8.2 · Blade · Tailwind CSS · Alpine.js · Laravel Breeze
