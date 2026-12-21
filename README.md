<div align="center">

# 📱 WebToAPK — Website to Android App Builder

**A Laravel-powered SaaS platform that converts any website URL into a native Android APK & AAB using GitHub Actions.**

[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![Filament](https://img.shields.io/badge/Filament-5.4-FDAE4B?style=for-the-badge&logo=php&logoColor=white)](https://filamentphp.com)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

</div>

---

## ✨ Overview

**WebToAPK** lets users turn any website into a customizable native Android WebView app—complete with app icon, splash screen, custom theme color, bottom navigation, push notifications, and Play Store–ready **APK** and **AAB** builds compiled automatically via **GitHub Actions**.

It comes with separate **Admin** and **User** panels built on Filament 5.4, subscription plans with build credits, automated & dynamic payment gateways, cloud storage support, and webhook-based real-time build tracking.

---

## 🚀 Features

### Android App Builder
- 🌐 **Website to Native Android** — Built on a native Kotlin/Gradle Android WebView template (`android-template/`)
- 🎨 **Custom Branding** — App icon, splash screen, custom header logo, and theme color
- 🧭 **Bottom Navigation** — Configurable bottom navigation bar items
- 🔄 **Pull to Refresh** — Native swipe-to-reload support
- 📡 **Offline Page** — Built-in offline fallback screen
- 🔔 **Push Notifications** — OneSignal integration (`onesignal_app_id`)
- ⚙️ **Native UX Controls** — Loading progress bar, exit confirmation dialog, external links in browser
- 🔐 **Keystore Management** — Per-app signing keystore data & versioning (`version_name`, `version_code`)
- 📦 **APK + AAB Output** — Debug/release APK for testing and AAB for Google Play Store

### SaaS Platform
- 👥 **Separate Admin & User Panels** — Dedicated `admins` table/guard (`/admin`) and user panel (`/dashboard`)
- 💳 **Plans, Credits & Subscriptions** — Configurable plans, remaining/used build credits, and default registration plan
- 💰 **Dynamic Payment Gateways** — Support for automated gateways (e.g., UddoktaPay checkout/success/cancel/webhook) and customizable manual payment fields
- ☁️ **Flexible Build Storage** — Switch dynamically between **Local**, **Cloudflare R2**, and **Amazon S3**
- 📊 **Build Tracking & Notifications** — Live build status, logs, history, and build status notifications
- 🔍 **SEO & Site Branding** — Manage site logo, favicon, Open Graph, Twitter Cards, robots, canonical URL, and search engine verification codes from Admin Settings
- 🧹 **Automated Cleanup** — Scheduled `app:cleanup-old-builds` command to purge expired build files

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 12, PHP 8.2+ |
| Admin & User Panels | Filament 5.4, Livewire |
| Frontend & Styling | Blade, Tailwind CSS 4, Vite 7 |
| Auth & API | Laravel Auth, Sanctum 4, Separate `admin` guard |
| Android Template | Kotlin / Gradle (`android-template/`) |
| Build Pipeline | GitHub Actions (`workflow.yml`) |
| Storage | Local / Cloudflare R2 / Amazon S3 (`league/flysystem-aws-s3-v3`) |
| Queue & Scheduler | Laravel Queue (database driver) & Task Scheduler |
| Database | SQLite (development) / MySQL (production) |

---

## 🏗️ How It Works

```mermaid
flowchart LR
    U[User Panel /dashboard] -->|1. Create & Build App| Q[Laravel Queue\nTriggerAppBuildJob]
    Q -->|2. Dispatch Workflow| GH[GitHub Actions\nAndroid Build]
    GH -->|3. Compile APK & AAB| S[(Local / R2 / S3)]
    GH -->|4. Webhook Callback| API[POST /api/build-callback]
    API -->|5. Update Status & Logs| DB[(Database)]
    DB -->|6. Notify & Download| U
```

---

## 📦 Quick Start

### Prerequisites
- PHP >= 8.2 (with `intl`, `mbstring`, `pdo_sqlite` or `pdo_mysql`, `curl`, `zip`, `gd`, `bcmath`, `xml`, `fileinfo`, `openssl`)
- Composer
- Node.js & npm
- SQLite (default for local dev) or MySQL

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/piashjodder1/webtoapk.git
cd webtoapk

# 2. Install PHP & JS dependencies
composer install
npm install

# 3. Configure environment
cp .env.example .env
php artisan key:generate

# 4. Create SQLite DB (if using SQLite), migrate & seed
touch database/database.sqlite
php artisan migrate:fresh --seed

# 5. Create public storage symlink
php artisan storage:link

# 6. Build frontend assets
npm run build
```

### Run Development Servers

Start the Laravel server, queue listener, log viewer (`pail`), and Vite dev server together:

```bash
composer dev
```

Or run them individually:

```bash
php artisan serve
php artisan queue:listen --tries=1 --timeout=0
```

---

## 🔑 Routes & Default Accounts

| Area | URL | Auth / Notes |
|---|---|---|
| Landing Page | `/` | Public |
| User Login | `/login` | Default: `user@example.com` / `password` |
| User Register | `/register` | Self-registration |
| User Dashboard | `/dashboard` | Authenticated users |
| Admin Panel | `/admin` | Default: `admin@example.com` / `password` |
| Build Webhook | `POST /api/build-callback` | Rate-limited (`30/min`), token-verified |
| Payment Webhook | `POST /payment/webhook/{gateway}` | External gateway webhook (CSRF-exempt) |

> ⚠️ Change default credentials immediately before deploying to production.

---

## ⚙️ Configuration

### 1. GitHub Actions Build Pipeline
1. Host your Android WebView template in a GitHub repository with the build workflow (`workflow.yml`).
2. Generate a GitHub Personal Access Token (PAT) with `repo` and `workflow` scopes.
3. Open **Admin Panel → Settings → GitHub Configuration**:
   - **GitHub Repository** (e.g., `owner/repo`)
   - **GitHub Workflow File** (e.g., `build_app.yml`)
   - **GitHub Personal Access Token (PAT)**
   - **Build Callback Secret Token**
4. In your Android template GitHub repository → **Settings → Secrets and variables → Actions**, add:
   - `API_CALLBACK_TOKEN` = the Build Callback Secret Token from Admin Settings.

### 2. Cloud Storage (Optional)
Configure in **Admin Panel → Settings → Storage**:
- **Local** (default): Files stored via Laravel `public` disk
- **Cloudflare R2**: Access Key ID, Secret Access Key, Bucket Name, Endpoint URL, Public URL / Custom Domain
- **Amazon S3**: Access Key ID, Secret Access Key, Bucket Name, Region (e.g., `us-east-1`)

### 3. SEO, Branding & Default Plan
Manage site logo, favicon, Open Graph / Twitter metadata, search engine verification tags, and the **Default Registration Plan** directly from **Admin Panel → Settings**.

---

## 📡 API Reference

### Build Callback Webhook

```http
POST /api/build-callback
```

Rate-limited to **30 requests/minute**. Used by the GitHub Actions runner to report build progress and output artifacts.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `build_id` | integer | ✅ | Build record ID |
| `status` | string | ✅ | `building`, `completed`, or `failed` |
| `token` | string | ✅ | Must match `build_callback_token` |
| `github_run_id` | string | — | GitHub Actions workflow run ID |
| `apk_url` | string | — | Download URL for compiled APK |
| `aab_url` | string | — | Download URL for compiled AAB |
| `build_log` | string | — | Error/build log (on failure) |

---

## 🗂️ Project Structure

```text
webtoapk/
├── android-template/                 # Native Kotlin/Gradle Android WebView template
├── app/
│   ├── Console/Commands/
│   │   └── CleanupOldBuilds.php      # Scheduled old build cleanup
│   ├── Filament/
│   │   ├── Pages/Settings.php        # Admin settings (Branding, SEO, GitHub, Storage)
│   │   ├── Resources/                # Admin CRUD (Admins, Users, Apps, Builds, Plans, Payments, Gateways, Subscriptions)
│   │   ├── User/                     # User panel (/dashboard): Apps, Plans, Widgets
│   │   └── Widgets/                  # Admin overview stats
│   ├── Http/Controllers/
│   │   ├── Api/BuildCallbackController.php
│   │   ├── AuthController.php
│   │   └── PaymentController.php
│   ├── Jobs/                         # TriggerAppBuildJob, DeleteBuildFilesJob
│   ├── Models/                       # Admin, User, App, Build, Plan, Subscription, Payment, PaymentGateway, Setting
│   ├── Observers/                    # AppObserver, BuildObserver, PaymentObserver
│   ├── Repositories/                 # App & Build repository pattern
│   └── Services/                     # GitHubService, StorageService
├── database/
│   ├── migrations/
│   └── seeders/DatabaseSeeder.php
├── routes/
│   ├── api.php
│   ├── console.php                   # Schedules app:cleanup-old-builds
│   └── web.php
├── workflow.yml                      # Reference GitHub Actions Android build workflow
└── composer.json
```

---

## 🖥️ Production Deployment

### Queue Worker (Supervisor)
```ini
[program:webtoapk-worker]
command=php /var/www/webtoapk/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
user=www-data
numprocs=2
```

### Cron Scheduler
```cron
* * * * * cd /var/www/webtoapk && php artisan schedule:run >> /dev/null 2>&1
```

### Optimization
```bash
php artisan storage:link
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to your branch (`git push origin feat/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open-sourced under the **MIT License**.
