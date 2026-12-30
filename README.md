# Dionnie Boilerplate Plugin (WordPress + PSR-4 + Vite + React + TypeScript)

A modern WordPress plugin starter template combining **Composer PSR-4 PHP autoloading** with **Vite 8, React 19, and TypeScript** for fast, maintainable plugin development.

---

## Overview (For Non-Technical Reviewers)

Traditional WordPress plugins often suffer from messy, outdated PHP files and slow, unorganized JavaScript. This boilerplate provides a clean, modern engineering foundation so new custom WordPress plugins can be launched quickly with enterprise-grade code structure, modern UI components, and instant live-reload during development.

---

## Technical Highlights

- **PHP Architecture:** Strict types (`declare(strict_types=1)`), Composer PSR-4 autoloading (`DionnieBoilerplatePlugin\` → `includes/`), clean lifecycle hooks (`activate`, `deactivate`).
- **Modern Frontend Tooling:** **Vite 8** + `laravel-vite-plugin` + **React 19** + **TypeScript 6**.
- **Automatic Dev/Prod Mode Switching:** Detects `public/hot` at runtime (`DIONNIE_BOILERPLATE_PLUGIN_DEV_MODE`) to serve HMR assets from Vite in development and hashed production bundles from `public/` in production.

### Directory Layout
```text
├── dionnie-boilerplate-plugin.php   # Plugin bootstrap & lifecycle hooks
├── includes/                        # PSR-4 autoloaded PHP classes
├── src/                             # TypeScript / React / CSS source files
├── public/                          # Compiled Vite production assets
├── composer.json                    # PHP autoload configuration
├── package.json                     # Vite / React / TypeScript dependencies
├── tsconfig.json                    # TypeScript compiler config
└── vite.config.js                   # Vite + laravel-vite-plugin build config
```

---

## Local Setup

```bash
# Install PHP autoloader & JS dependencies
composer install
npm install

# Start Vite dev server (HMR)
npm run dev

# Build optimized production assets
npm run build
```
