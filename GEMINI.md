# GEMINI.md - YACOMAS Project Context

## Project Overview
**YACOMAS** (Yet Another COnference MAnagement System) is a web-based platform designed to facilitate the organization and management of congresses, conferences, and similar events. It provides tools for speaker registration, proposal submission and evaluation, session scheduling, and attendee management.

The project is a classic LAMP stack application (Linux, Apache, MySQL, PHP).

## Core Modules
- **Administration Module (`/admin`):** Evaluation of proposals, management of speakers, dates, locations, and conference agenda.
- **Speakers Module (`/ponente`):** Registration of speakers and submission/management of conference proposals.
- **Audience/Asistente Module (`/asistente`):** Registration of attendees and workshop inscriptions.

## Technology Stack
- **PHP:** Core application logic. It uses a hybrid approach:
    - **Procedural:** Most page entry points and rendering logic.
    - **OOP (Custom DAO/Model):** Data abstraction layer using a custom `DAO` base class and specific models in `models/`.
- **MySQL:** Relational database for persistent storage.
- **Apache:** Primary web server.
- **PEAR::Mail:** Dependency for sending system notifications (requires `PEAR::Mail`).
- **CSS:** Styling is managed via `style1.css` and traditional HTML table-based layouts.

## Configuration and Setup
- **General Configuration:** Managed in `includes/conf.inc.php`. Key variables include `$rootpath`, `$conference_name`, `$general_mail`, and `$archivos`.
- **Database Configuration:** Managed in `includes/db.inc.php`.
- **Database Schema:** SQL scripts for database creation are located in `Yacomas_reference/database/`.
- **Entry Point:** The root `index.php` serves as the main portal for speakers, attendees, and public lists.

## Building and Running
As a legacy PHP application, it does not require a build step.
1. **Database Setup:** 
   ```bash
   mysql -u [user] -p < Yacomas_reference/database/create_db.sql
   ```
2. **Configuration:** 
   - Edit `includes/db.inc.php` with database credentials.
   - Edit `includes/conf.inc.php` with the correct `$rootpath` and other settings.
3. **Web Server:** Ensure Apache has `DirectoryIndex index.php` configured and can write to the `documentos/` and `fotos/ponentes/` directories.
4. **Default Admin:** Access `/admin` with `admin`/`admin`.

## Development Conventions
- **Language:** The codebase uses a mix of Spanish and English. Comments and function names like `imprimeEncabezado()` are common.
- **Autoloading:** A custom autoloader (`includes/Autoloader.php`) handles class loading:
    - `*Model` classes map to `models/`.
    - Other core classes map to `includes/core/`.
- **Data Access:** New data operations should leverage the `DAO` class in `includes/core/DAO.php`.
- **Session Management:** Sessions are initiated via `beginSession($tipo)` or `beginSessionP()` found in `includes/lib.php`.
- **File Naming:** File uploads follow a specific nomenclature: `<idusuario>-<nombrefichero>`.
