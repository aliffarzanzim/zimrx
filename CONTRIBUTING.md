# Contributing to ZimRx

Thank you for your interest in contributing to ZimRx. ZimRx is an open-source, local-first Medical & Healthcare Suite designed for solo physicians, health practitioners, and clinics in low-resource and low-bandwidth environments.

---

## Core Development Philosophy

Every contribution to ZimRx should align with these core architectural pillars:

1. **Patient Privacy & Local-First:** Patient health data belongs strictly to the clinic and patient. We maintain zero telemetry, zero analytics tracking, and zero cloud lock-in.
2. **Sub-Millisecond Ergonomics:** Solo clinicians frequently see 60 to 100 patients per session. The interface must be lightweight, instant, and 100% keyboard-navigable (Tab, Enter, Alt+Arrows).
3. **Zero Build Step:** The frontend is built in pure Vanilla JS and modern CSS design tokens without complex build pipelines (Webpack, Vite, Node). Files can be edited, inspected, and run offline immediately.
4. **Clinical Safety First:** Prescriptions and medical advice impact human lives. Every calculation, drug interaction check, and pediatric dosing formula must be accurate, deterministic, and verifiable against medical literature.

---

## Getting Started

### Prerequisites
* PHP 8.2+ with core extensions: `pdo_sqlite`, `mbstring`, and `fileinfo`
* (Optional for dataset tooling) `curl` (used by dataset tools to download upstream public reference tables)
* Built-in PHP development server (`php -S`), Caddy, FrankenPHP, Nginx, or Apache
* (Optional) Docker or Podman for containerized environments

### Running the Test Suite
Before writing code or submitting changes, ensure the automated test suite passes:
```bash
php application/tests/run_tests.php
```
All assertions must pass with 0 failures.

---

## Coding Standards

### Backend (PHP)
* **Strict Types:** Every PHP script must begin with `declare(strict_types=1);` immediately after the opening `<?php` tag.
* **100% Parameterized PDO:** Never interpolate raw variables into SQL queries. Always use PDO prepared statements with explicit parameter binding (`:param`).
* **Transaction Safety:** Wrap multi-row or multi-table mutations in explicit transactions (`beginTransaction()`, `commit()`, `rollBack()`) and catch `Throwable` to handle both runtime exceptions and PHP 8 engine errors.
* **CSRF Protection:** State-mutating endpoints (POST/PUT/DELETE) must verify CSRF tokens via `zimrx_verify_csrf()`.
* **Path Traversal Neutralization:** All file handling logic must sanitize user-supplied filenames using `basename()`.

### Frontend (Vanilla JS & CSS)
* **Vanilla Architecture:** Use native JavaScript (ES6+). Do not introduce heavy frontend frameworks (React, Vue, Angular).
* **XSS Defense:** Prefer `textContent` or DOM element creation over raw `.innerHTML` when rendering dynamic user data.
* **Icon System:** Do not paste raw inline `<svg>` blocks into modules or views. Register new icons in `application/public/api/zrx_icons.php` and render them via `zrx_icon()` in PHP or `ZimRxIcon.render()` in JavaScript.
* **Design Tokens:** Always consume semantic CSS variables from `application/public/assets/css/layout/global.css` (e.g. `var(--zrx-primary)`, `var(--zrx-border)`) rather than hardcoding hex colors.

---

## Generative AI & Human Engineering Policy

Patient safety and licensing integrity are non-negotiable. ZimRx adheres strictly to open-source authorship and clinical accountability standards.

**Historical Prototype Disclosure:** Early prototype scaffolding used generative AI assistants for boilerplate synthesis under human architectural direction and clinical auditing. Human maintainers remain accountable for the design, review, and release of project changes.

For contributions going forward, generative AI tools are limited to read-only assistance, including:

* Reviewing human-written code and identifying edge cases or vulnerabilities.
* Explaining syntax or describing potential implementation risks.

AI tools must not author or modify application code, clinical rules, tests, datasets, or documentation. Contributors must personally write, understand, verify, and maintain every change they submit. Disclose any AI assistance used for read-only review in the pull request, including the tool and the scope of its review.

Clinical rules, drug interactions, pediatric calculations, and medical workflows must be checked against authoritative clinical references and reviewed by licensed or training physicians. Contributors must not present unverified clinical content as established guidance.

All contributions must be compatible with the **GNU Affero General Public License v3.0 (AGPL-3.0)**. Do not include third-party copyrighted material unless its license permits redistribution under the project license.

---

## Pull Request Process

1. **Discuss Before Building:** Before starting work on a new feature, clinical module, or database change, please reach out first to discuss what you want to contribute. You can open an issue or email me directly at `aliffarzanzim@gmail.com`. This ensures the change aligns with real clinical workflows and avoids duplicate or conflicting effort.
2. Fork the repository and create your branch from `master`.
3. Ensure your changes follow the coding standards and file conventions.
4. Run the automated test suite (`php application/tests/run_tests.php`) and ensure 100% pass rate.
5. If adding new features or endpoints, add corresponding regression tests in `application/tests/run_tests.php`.
6. Submit a pull request with a clear, concise summary of changes, rationale, and testing confirmation.

---

## International & Humanitarian Collaboration

ZimRx is actively open to international healthcare practitioners, humanitarian relief organizations, and medical software contributors. If you are interested in:
* Maintaining or compiling national drug formulary packages based on WHO ATC/INN standards.
* Translating clinical phrases and localization catalogs using JSON files in `application/locales/`.
* Defining custom geographic hierarchies for refugee camps or field missions.
* Piloting ZimRx in international clinics, outpatient practices, or emergency humanitarian field deployments.
* Conducting independent clinical safety or security audits.

Please reach out via GitHub Discussions, Issues, or contact `aliffarzanzim@gmail.com`.

---

## License

By contributing to ZimRx, you agree that your contributions will be licensed under the [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE).
