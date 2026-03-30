# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

YACOMAS (Yet Another Conference Management System) is a PHP/MySQL web application for managing conferences and events. It handles speaker proposals, attendee registration, workshop enrollment, scheduling, and payment tracking.

**License**: GNU General Public License v2
**Original Author**: Geronimo Orozco Martinez (patux)
**Based on**: COMAS project from Consol (consol.org.mx)

## Technology Stack

- **Backend**: PHP (legacy - uses deprecated `mysql_*` functions, `session_register()`)
- **Database**: MySQL (MyISAM engine, mix of UTF-8/latin1 encoding)
- **Frontend**: Plain HTML/CSS with some JavaScript
- **AJAX**: xajax library
- **File Uploads**: class.upload library

#### Technology Stack Details 

- Ubuntu 14.04
- Apache 2.4.7-1ubuntu4.22
- PHP 5.5.9-1ubuntu4.29 (cli) (built: Apr 22 2019 18:33:52)
- mysql  Ver 14.14 Distrib 5.5.62, for debian-linux-gnu (x86_64) using readline 6.3
- xajax version 0.5
- phpMyAdmin 4:4.0.10-1ubuntu0.1

## Architecture

### Module Structure

```
/                    - Public landing page
/admin/              - Administration module (evaluators, scheduling, speakers)
/ponente/            - Speaker module (submit proposals, manage talks)
/asistente/          - Attendee module (register, enroll in workshops)
/lista/              - Public proposal list
/aceptadas/          - Accepted proposals
/programa/           - Event schedule/agenda
/speakers/           - Speaker listings
/modalidades/        - Participation types
/randomspeaker/      - Random speaker selector
```

### Core Components

- `/includes/conf.inc.php` - Main configuration (conference name, paths, SMTP, limits)
- `/includes/db.inc.php` - Database connection
- `/includes/lib.php` - Core functions (350+ lines): `imprimeEncabezado()`, `imprimeCaja()`, `conectaBD()`, `beginSession()`
- `/includes/xajax_server.php` - AJAX functionality
- `/includes/core/` - MVC core classes
- `/models/` - Data models (MVC pattern)
- `/views/` - View templates

### Authentication

Three user types stored in session (`$_SESSION['YACOMASVARS']`):
- **R** (Admin) - Full access via `/admin/`
- **P** (Ponente/Speaker) - Access via `/ponente/`
- **A** (Asistente/Attendee) - Access via `/asistente/`

Passwords stored as MD5 hashes (legacy, considered insecure).

## Development Setup

### Using Vagrant (Recommended)

The project uses a Vagrant environment in the parent directory:

```bash
cd /home/patux/Work/repos/yacomas-vagrant
vagrant up
```

- Web app: `http://localhost:8080/yacomas/`
- Puppet provisions the environment 

### Manual Setup

1. **Database**: Import `Yacomas_reference/database/create_db.sql`
2. **Configuration**: Edit `includes/conf.inc.php` and `includes/db.inc.php`
3. **Permissions**: Ensure write access to `documentos/` and `fotos/` directories

### Default Login

- URL: `/admin/signin.php`
- Username: `admin`
- Password: `admin` (MD5: `21232f297a57a5a743894a0e4a801fc3`)

### phpMyAdmin Default Login

- URL: `http://localhost:8080/phpmyadmin/`
- Username: `root`
- Password: `root`

## Key Entry Points

| Path | Description |
|------|-------------|
| `index.php` | Main public landing page |
| `admin/index.php` | Routes to admin signin (default: `signin.php`) |
| `ponente/index.php` | Speaker module entry |
| `asistente/index.php` | Attendee module entry |
| `includes/lib.php` | Core library functions |
| `Yacomas_reference/database/create_db.sql` | Full database schema + test data |

## Important Notes

1. **Legacy Code**: This codebase uses deprecated PHP features (`mysql_*` functions removed in PHP 7, `session_register()` deprecated in PHP 5.4), it also requires Ubuntu 14.04, and mysql  5.5.62
2. **Security**: Uses MD5 for passwords (insecure by modern standards)
3. **Encoding**: Mixed ISO-8859-1 and UTF-8 - be careful with string handling
4. **No Package Manager**: Pure PHP - no Composer, npm, or build process needed

## Common Tasks

- **Add a new page**: Create in appropriate module directory, follow existing include patterns
- **Modify database**: `Yacomas_reference/database/create_db.sql` it also can be moddified via phpMyAdmin
- **Add configuration**: Edit `includes/conf.inc.php` (50+ settings available)
- **Debug**: Check `includes/lib.php` for helper functions, verify database connection in `includes/db.inc.php`
