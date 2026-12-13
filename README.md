<p align="center">
  <img src="./public/images/sibayak-adventure-logo.png" alt="Sibayak Adventure" width="520">
</p>

# Sibayak Adventure

Sibayak Adventure is a web app for renting outdoor gear that helps customers browse, add products to a cart, create bookings, and pay for hiking equipment rentals. The app also provides an admin panel for managing the product catalog, stock, booking status, monthly revenue, active rentals, and late fees.

This project suits camping/hiking equipment rental businesses offering tents, carriers, sleeping bags, hiking shoes, headlamps, trekking poles, mats, portable stoves, and other outdoor gear.

## Stack

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/PHP-8.3-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Alpine.js-3-8BC0D0?style=for-the-badge&logo=alpinedotjs&logoColor=white" alt="Alpine.js">
  <img src="https://img.shields.io/badge/Midtrans-Payment-00AAE7?style=for-the-badge" alt="Midtrans">
  <img src="https://img.shields.io/badge/Resend-Mail-000000?style=for-the-badge&logo=resend&logoColor=white" alt="Resend">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Editor-Neovim-57A143?style=for-the-badge&logo=neovim&logoColor=white" alt="Neovim">
  <img src="https://img.shields.io/badge/Config-NvChad-5E81AC?style=for-the-badge&logo=neovim&logoColor=white" alt="NvChad">
  <img src="https://img.shields.io/badge/Terminal-Kitty-111111?style=for-the-badge&logo=gnometerminal&logoColor=white" alt="Kitty Terminal">
</p>

## Key Features

- Outdoor gear product catalog with daily rental price details, category, stock, and images.
- Session-based shopping cart for adding, reducing, and removing products.
- Multi-product booking with start date, end date, renter details, and automatic total price.
- Midtrans Snap integration for payments.
- Midtrans callback to update booking status.
- User dashboard for viewing rental activity.
- Admin panel for product CRUD, image upload, search, category filter, and stock status.
- Admin booking management with search, status filter, date filter, and status updates.
- Late fee calculation when an active rental is completed past the return date.

## Requirements

- PHP 8.3 or newer
- Composer
- Node.js and npm
- MySQL
- A Midtrans Sandbox account for payment testing

## Installation

Clone the repository:

```bash
git clone <url-repository>
cd sibayak-laravel12
```

Install PHP and JavaScript dependencies:

```bash
composer install
npm install
```

Create the environment file:

```bash
cp .env.example .env
php artisan key:generate
```

Prepare a MySQL database, then adjust the database configuration in `.env`:

```sql
CREATE DATABASE sibayak_adventure;
```

Once the database is ready, run the migrations:

```bash
php artisan migrate
```

Optionally, seed sample data:

```bash
php artisan db:seed --class=ProductSeeder
php artisan db:seed --class=UserSeeder
```

Run the storage link if you use Laravel storage:

```bash
php artisan storage:link
```

Run the app:

```bash
composer run dev
```

Or run the server and Vite separately:

```bash
php artisan serve
npm run dev
```

The app runs at this address by default:

```text
http://127.0.0.1:8000
```

## Environment Configuration

Basic configuration example:

```env
APP_NAME="Sibayak Adventure"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sibayak_adventure
DB_USERNAME=root
DB_PASSWORD=
```

Add the Midtrans configuration in `.env`:

```env
MIDTRANS_SERVER_KEY=SB-Mid-server-xxxxxxxx
MIDTRANS_CLIENT_KEY=SB-Mid-client-xxxxxxxx
MIDTRANS_IS_PRODUCTION=false
```

For email, this project already ships Laravel mail configuration and the Resend package. During development, `MAIL_MAILER=log` is safe enough to keep emails in the local log.

## Product Flow

1. A visitor opens the product catalog.
2. The user logs in or registers.
3. The user adds products to the cart or books directly from the product detail page.
4. The user picks the rental dates and fills in the renter details.
5. The system calculates the total based on the number of days, daily price, and quantity.
6. The booking is created with `pending` status.
7. Payment is processed through Midtrans Snap.
8. The Midtrans callback changes the status to `aktif`, `pending`, or `dibatalkan`.
9. The admin can complete the booking, and the system calculates a late fee if it is overdue.

## Important Routes

```text
/                    Home page
/products            Product list
/products/{product}  Product detail
/cart                Cart
/booking             Booking form from cart
/dashboard           User dashboard
/admin/dashboard     Admin dashboard
/admin/products      Admin product management
/admin/bookings      Admin booking management
/midtrans/callback   Midtrans payment callback
```

## Production Build

```bash
npm run build
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

Make sure `.env`, the local database, log files, cache, and local uploads do not end up in a public repository.

## Editor & Terminal

This project is a pleasure to develop with Neovim/NvChad and Kitty Terminal. Example workflow:

```bash
kitty
nvim .
composer run dev
```

Use split terminals to run the Laravel server, queue/log, and Vite if you do not use `composer run dev`.

## License

Copyright (c) 2026 Naufal Nabil.

This project is built on Laravel, which is licensed under MIT. Adjust the repository license as needed before publishing.
