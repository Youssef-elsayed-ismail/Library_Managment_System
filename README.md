# Library Management System (Online Bookstore)

A full-stack database management system for an online bookstore built with **Laravel**. The system streamlines daily bookstore operations by automating inventory replenishment, processing complex sales transactions, and generating data-driven analytical reports.

---

## Key Features

* **Automated Inventory Replenishment:** Tracks stock levels in real time and automates restocking workflows to prevent book shortages.
* **Sales & Transaction Management:** Handles complex multi-item customer orders, checkout workflows, and transaction records[cite: 1].
* **Admin Control Panel:** Dedicated administrative dashboard for managing books, categories, orders, users, and system settings[cite: 1].
* **Data-Driven Analytical Reports:** Generates actionable insights on sales performance, inventory turnover, and revenue metrics[cite: 1].

---

## Tech Stack

* **Backend:** PHP, Laravel (`artisan`, `composer.json`)[cite: 1]
* **Frontend & Templating:** Blade (`53.5%`), Vite (`vite.config.js`), JavaScript/CSS[cite: 1]
* **Database:** Relational SQL Database (managed via Laravel Migrations & Eloquent ORM)
* **Testing:** PHPUnit (`phpunit.xml`)[cite: 1]

---

## Project Structure

```text
├── app/            # Core application logic, Models, and Controllers
├── bootstrap/      # Framework initialization and cache files
├── config/         # Application configuration files
├── database/       # Migrations, seeders, and database factories
├── public/         # Publicly accessible assets and entry point (index.php)
├── resources/      # Blade views, raw CSS, and JS assets
├── routes/         # Web and API route definitions
├── storage/        # Logs, compiled Blade templates, and uploaded files
├── tests/          # Automated feature and unit tests
├── .env.example    # Environment variable template
├── artisan         # Laravel CLI tool
├── composer.json   # PHP dependencies
├── package.json    # Node.js / frontend dependencies
└── vite.config.js  # Vite asset bundling configuration
