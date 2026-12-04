<div align="center">

# CU Cafe — Digital Menu

**A bilingual (English / Arabic) QR digital menu for CU Cafe, with instant search and a full admin dashboard.**

[![Live site](https://img.shields.io/badge/live-cumenu.com-2E7D32?style=flat-square)](https://cumenu.com)
![PHP](https://img.shields.io/badge/PHP-8.0+-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![RTL](https://img.shields.io/badge/RTL-Arabic%20ready-555?style=flat-square)

</div>

---

## Overview

Guests scan a QR code, choose their language and browse the menu on their phone. Staff update categories, items, prices and branding from a secure admin panel — changes appear instantly, no reprinting needed.

## Features

**Guest menu**
- Welcome screen with English / Arabic choice (remembered per device)
- Full RTL layout for Arabic
- Category pills with instant AJAX search and filtering
- Clean, typography-led menu cards with subtle animations
- Mobile-first, fast on any phone

**Admin dashboard** (`/admin`)
- Secure login with CSRF protection
- Category and menu item management
- Cafe settings: name, logo, colours, WhatsApp, social links, welcome text

**Built safely**
- Prepared statements, CSRF tokens and output escaping throughout
- Object-oriented models and a small core layer

## Tech stack

| Layer | Technology |
|-------|------------|
| Backend | PHP 8 (OOP, PDO) |
| Database | MySQL / MariaDB |
| Frontend | HTML, CSS, vanilla JavaScript (AJAX) |
| Hosting | Hostinger |

## Getting started

```bash
git clone https://github.com/BreenAhmed/cu-cafe-menu.git
cd cu-cafe-menu
```

1. Create a database and import the structure:
   ```bash
   mysql -u USER -p DATABASE < database/schema.sql
   ```
2. **Local (XAMPP):** the local database settings are in `config/config.php`.
   **Production:** create the git-ignored credentials file:
   ```bash
   cp config/secrets.example.php config/secrets.php
   ```
3. Make `uploads/` writable and open the site.

Deploying to Hostinger: see [docs/HOSTINGER_DEPLOY.md](docs/HOSTINGER_DEPLOY.md).

## Project structure

```
├── admin/       Admin panel (categories, items, settings)
├── api/         AJAX endpoints (items, language)
├── assets/      CSS, JS, images
├── config/      App + database configuration
├── core/        Bootstrap, database, helpers
├── database/    schema.sql
├── lang/        en.php · ar.php
├── models/      Data models
├── index.php    Language welcome screen
└── menu.php     Public menu
```

---

<div align="center">
Built by <a href="https://github.com/BreenAhmed">Breen</a> · <a href="https://www.brezzo.co">Brezzo</a>
</div>
