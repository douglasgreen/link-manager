# AGENTS.md

## Project overview

Single flat-file PHP 8.3 bookmark manager. No framework — uses Symfony components
(`http-foundation`, `yaml`) and Twig directly. One controller, one DI container,
raw PDO to MySQL. Two source files: `src/AppContainer.php` and
`src/Controller/LinkController.php`.

## Setup

```bash
cp config/parameters.dist.yml config/parameters.yml # gitignored — required to start
```

`parameters.yml` holds DB credentials, timezone, Twig cache path. The app throws
`RuntimeException` if this file is missing.

## Database

MySQL only. Schema is `database/schema.sql` — two tables (`groups`, `bookmarks`) with
foreign key. No migration framework; apply raw SQL manually.

## Commands

```bash
composer lint          # php-linter + php-cs-fixer (dry-run) + phpstan (level 8) + rector (dry-run)
composer lint:fix      # auto-apply php-cs-fixer + rector
npm run lint           # eslint + stylelint + markdownlint
npm run format         # prettier --write + markdownlint --fix
composer test          # phpunit (no tests exist yet; no phpunit.xml)
```

## Architecture quirks

- **Twig templates are inline PHP heredocs** in `LinkController::registerTemplates()` —
  no `.twig` files on disk. Uses `ArrayLoader`. Don't search for template files.
- **AppContainer is a singleton** — `getInstance()` stores one instance. Constructor
  loads config, sets timezone, but DB/request/session/Twig are lazy-loaded.
- **Entrypoint** is `public/index.php`. Creates AppContainer, instantiates
  LinkController, calls `execute()`, sends response.
- **PHPStan level 8** (maximum strictness). Scans `public/` and `src/`.
- **Rector** targets PHP 8.3 with deadCode, codeQuality, codingStyle, typeDeclarations,
  earlyReturn, phpunitCodeQuality sets, plus Symfony-aware rules and
  `DeclareStrictTypesRector`.
- **php-cs-fixer** uses PSR-12 base with extensive additional rules. Parallel
  processing.

## Code conventions

- PHP: `declare(strict_types=1)` on all files (enforced by Rector).
- CSS: BEM-like selector naming (enforced by stylelint).
- Prettier formats JS, CSS, YAML, MD, SQL, HTML (plugins: `prettier-plugin-sh`,
  `prettier-plugin-sql`).
- Markdown: ATX headings, max line length 100.
- Yamllint: 2-space indent, 120-char line length.

## Testing

No tests or `phpunit.xml` exist. `composer test` is wired to run PHPUnit (with
Unit/Integration suites in `composer test:unit`/`composer test:integration`). Tests
will need bootstrap for DB config loading, the same way `AppContainer` reads
`parameters.yml`.
