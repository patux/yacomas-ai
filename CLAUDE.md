# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

YACOMAS (Yet Another Conference Management System) is a PHP/MySQL web application for managing conferences and events. It handles speaker proposals, attendee registration, workshop enrollment, scheduling, and payment tracking. Codebase uses a mix of **Spanish and English** throughout (e.g., `imprimeEncabezado()`, `ponencia`, `asistente`).

**License**: GNU General Public License v2
**Original Author**: Geronimo Orozco Martinez (patux) - patux@glo.org.mx
**Based on**: COMAS project from Consol (consol.org.mx)
**Current Location**: `/home/patux/Work/repos/yacomas-vagrant/yacomas`
**Parent Environment**: `/home/patux/Work/repos/yacomas-vagrant` (Vagrant setup)

## Technology Stack

- **Backend**: PHP 5.5.9 (legacy - uses deprecated `mysql_*` functions, `session_register()`)
- **Database**: MySQL 5.5.62 (MyISAM engine, mixed UTF-8/latin1 encoding)
- **Frontend**: HTML/CSS with JavaScript (jQuery-like patterns via xajax)
- **AJAX Library**: xajax 0.5 (in `/vendors/xajax/`)
- **File Uploads**: Custom `class.upload` library in `/includes/class.upload/`
- **Web Server**: Apache 2.4.7
- **Admin Interface**: phpMyAdmin 4.0.10
- **OS**: Ubuntu 14.04 (via Vagrant)

## Architecture

### Full Directory Structure

```
/yacomas/                          # Main application root
├── admin/                         # Administration module (evaluators, scheduling, speakers)
├── ponente/                       # Speaker module (register, submit proposals, manage talks)
├── asistente/                     # Attendee module (register, enroll in workshops)
├── lista/                         # Public proposal list
├── aceptadas/                     # Accepted proposals display
├── programa/                      # Event schedule/agenda
├── speakers/                      # Speaker listings
├── modalidades/                   # Participation types
├── randomspeaker/                 # Random speaker selector tool
├── includes/                      # Core application libraries
│   ├── conf.inc.php              # Main configuration (138 lines)
│   ├── db.inc.php                # Database connection
│   ├── lib.php                   # Core functions (314 lines)
│   ├── Autoloader.php            # Custom PSR-0 autoloader (51 lines)
│   ├── Planner.inc.php           # Planner utilities (329 lines)
│   ├── xajax_server.php          # AJAX server (580 lines)
│   ├── header.inc.php            # Page header template
│   ├── footer.inc.php            # Page footer template
│   ├── functions.js              # JavaScript utilities
│   ├── class.upload/             # File upload handling library
│   └── core/                     # Core classes (DAO pattern)
├── models/                       # Data models (follows DAO pattern)
│   └── templates/                # Model templates
├── views/                        # View templates
├── layouts/                      # Layout templates
├── vendors/                      # Third-party libraries
│   └── xajax/                    # AJAX library
├── documentos/                   # Uploaded speaker documents (writable)
├── fotos/                        # Uploaded photos (writable)
│   └── ponentes/                 # Speaker photos
├── images/                       # Static images (logos, buttons)
│   └── buttons/
├── Yacomas_reference/            # Reference materials
│   ├── database/                 # Database schema and SQL scripts
│   ├── diagrams/                 # Architecture diagrams
│   ├── fsl_payment_process/      # Payment process documentation
│   └── payment_mockups/          # Payment UI mockups
├── index.php                     # Main public landing page
├── CLAUDE.md                     # This file (Claude Code guidance)
├── GEMINI.md                     # Gemini session notes
├── INSTALL                       # Installation instructions
├── README                        # Original project README
├── LICENSE                       # GPL v2 license
├── BUGS                          # Known bugs list
├── CREDITS                       # Project credits
└── copyright                     # Copyright notice
```

### Parent Directory (`yacomas-vagrant/`)

```
├── Vagrantfile                   # Vagrant VM configuration (virtualbox/libvirt)
├── README.md                     # Vagrant setup instructions
├── yacomas/                      # Main application (git repo)
├── manifests/                    # Puppet provisioning scripts
├── modules/                      # Puppet modules (stdlib, vcsrepo)
├── prompts/                      # AI prompt templates
├── sample_data/                  # Sample conference data
├── yacomas_db_20260502.sql      # Database backup
└── yacomasdb.patch              # Database schema fixes
```

### Core Components

**Framework Pattern**: Custom MVC with procedural entry points
- **Models**: Located in `/models/`, inherit from custom `DAO` class in `/includes/core/DAO.php`
- **Views**: Stored in `/views/` and `/layouts/`
- **Controllers**: Procedural PHP files (entry points in modules)

**Core Files**:
- `/includes/Autoloader.php` - Custom class loader (maps `*Model` → `models/`, other classes → `includes/core/`)
- `/includes/conf.inc.php` - Configuration (50+ settings, custom salt, paths, SMTP, limits)
- `/includes/db.inc.php` - Database connection setup
- `/includes/lib.php` - Core utilities: `imprimeEncabezado()`, `imprimeCaja()`, `conectaBD()`, `beginSession()`, `beginSessionP()`
- `/includes/xajax_server.php` - AJAX request handler
- `/includes/Planner.inc.php` - Event scheduling utilities
- `/models/` - Data models using DAO pattern

### Authentication & Session Management

**Three user types** stored in `$_SESSION['YACOMASVARS']`:
- **R** (Registrador/Admin) - Full access via `/admin/`
- **P** (Ponente/Speaker) - Access via `/ponente/`
- **A** (Asistente/Attendee) - Access via `/asistente/`

**Session Functions** (in `includes/lib.php`):
- `beginSession($tipo)` - Initialize session
- `beginSessionP()` - Variant for specific role

**Password Storage**: MD5 hashes (legacy, insecure by modern standards)
- Default admin: `admin` / `admin` (MD5: `21232f297a57a5a743894a0e4a801fc3`)
- Salt defined in `conf.inc.php` (`define(salt, "...")`)

## Development Setup

### Using Vagrant (Recommended)

```bash
# From parent directory
cd /home/patux/Work/repos/yacomas-vagrant
vagrant up
# Then access: http://localhost:8080/yacomas/
```

**Vagrant Configuration**:
- VM: Ubuntu 14.04 (Trusty64)
- Memory: 4096 MB, CPUs: 2
- Providers: virtualbox (default) or libvirt
- Provisioner: Puppet (from `manifests/default.pp`)
- Port forwarding: 8080 → 80 (Apache)

### Manual Setup

1. **Database**: 
   ```bash
   mysql -u root -p < Yacomas_reference/database/create_db.sql
   ```
2. **Configuration**:
   - Edit `includes/conf.inc.php` (set `$rootpath`, `$archivos`, `$conference_name`, etc.)
   - Edit `includes/db.inc.php` (database credentials)
3. **Permissions**:
   - `documentos/` and `fotos/` must be writable by Apache
   - `fotos/ponentes/` subdirectory needed

### Default Credentials

| Service | URL | Username | Password |
|---------|-----|----------|----------|
| Admin | `http://localhost:8080/yacomas/admin/signin.php` | `admin` | `admin` |
| phpMyAdmin | `http://localhost:8080/phpmyadmin/` | `root` | `root` |

## Key Entry Points

| Path | Purpose |
|------|---------|
| `index.php` | Public landing page (lists, speakers, program) |
| `admin/index.php` | Routes to `signin.php` (admin login) |
| `admin/signin.php` | Admin authentication entry point |
| `ponente/index.php` | Speaker module entry |
| `asistente/index.php` | Attendee module entry |
| `includes/lib.php` | Core library functions & session management |
| `includes/conf.inc.php` | Configuration (edit for local setup) |
| `Yacomas_reference/database/create_db.sql` | Database schema + fixture data |

## Custom Patterns & Conventions

### Autoloading

Custom autoloader in `includes/Autoloader.php`:
- Classes ending with `Model` → loaded from `/models/`
- Other classes → loaded from `/includes/core/`

### Data Access Layer (DAO)

All data models inherit from `DAO` base class (in `/includes/core/DAO.php`):
```php
class MyModel extends DAO {
    // Define table, primary key, etc.
}
```

### File Uploads

Uploaded files follow naming convention: `<idusuario>-<originalfilename>`
- Speaker documents: `/documentos/`
- Speaker photos: `/fotos/ponentes/`
- Uses `class.upload` library for validation

### Configuration Variables

Key settings in `conf.inc.php`:
- `$rootpath` - Application root (relative to DocumentRoot)
- `$archivos` - Document storage path
- `$conference_name` - Event name
- `$general_mail` - System sender email
- `$limite` - Workshop max enrollment
- `$def_hora_ini`, `$def_hora_fin` - Daily schedule bounds (24hr)
- `salt` - Password hashing salt

## Recent Work (from git history)

- **5d5dddb** (2026-05-18): Added special admin category for P&P
- **a76bb69**: Fixed ancient errors and cosmetic issues in main menu
- **1c083f6**: Added button to return to main menu
- **a8a20f9**: Bugfix for typo
- **93240ac**: Reset counter for data in database
- **e46ef2b**: Fix tinyint bug in database

## Important Notes

### Legacy & Compatibility

1. **Deprecated PHP**: Uses `mysql_*` functions (removed in PHP 7), `session_register()` (deprecated PHP 5.4)
2. **Requires**: Ubuntu 14.04, PHP 5.5.9, MySQL 5.5.62 (strict version requirements for Vagrant compatibility)
3. **Database**: MyISAM engine, mixed UTF-8/latin1 encoding (be careful with string operations)
4. **No Build Process**: Pure PHP application, no Composer/npm/build needed

### Security Considerations

- MD5 passwords (insecure by modern standards)
- Mixed language codebase (Spanish function names, English comments)
- No parameterized queries in legacy code (SQL injection risk in older modules)

## Common Tasks

- **Add a new page**: Create in appropriate module directory (`/admin/`, `/ponente/`, `/asistente/`), follow existing include patterns with `imprimeEncabezado()` and footer includes
- **Modify database**: Edit `Yacomas_reference/database/create_db.sql` or use phpMyAdmin at `localhost:8080/phpmyadmin`
- **Add configuration**: Edit `includes/conf.inc.php` (document your new variables)
- **Add a data model**: Create `models/MyEntityModel.php` extending `DAO`, use Autoloader for automatic loading
- **Add AJAX handler**: Register function in `includes/xajax_server.php`
- **Debug**: Check `includes/lib.php` for helper functions; verify DB connection in `includes/db.inc.php`; check Apache logs in Vagrant VM via `vagrant ssh`
