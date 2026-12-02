# Vendex

**Vendex** is MDD's vendor management app: one index of every vendor and the
brands, engines, products and services they supply, with their contacts,
addresses, notes, warranties, vendor/Prelude numbers, assets and tasks.
Every change is audit-logged, and email notifications go out when data changes.

## Stack

- Laravel 9 on PHP 8.2
- MySQL 8 (database `vlist`)
- Laravel Mix for front-end assets

## Local development (WSL2)

| What        | Where                                   |
|-------------|-----------------------------------------|
| Code        | `~/code/vendex`                         |
| URL         | http://vendex.test (nginx + php8.2-fpm) |
| Database    | MySQL 8 in Docker (`devmysql`), db `vlist` |

```bash
composer install
npm install && npm run dev
cp .env.example .env && php artisan key:generate   # first run only
php artisan migrate
```

## Staging

Raspberry Pi 5 `pilab` (10.0.0.22), Docker nginx/php8.2/mysql in `~/sites`,
served on port 8082. Deploy with `deploy-to-pilab.sh` (project key `vendex`).
