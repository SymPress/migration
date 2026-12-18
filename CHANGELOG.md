# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
where applicable.

## 1.0.13 — 2026-12-18

- Update affected Symfony components in the lock file to 8.1.15.

## 1.0.12 — 2026-11-28

- Update the locked Symfony components to 8.1.12 for the November 25 security advisories.

## 1.0.11 — 2026-11-23

- Accept WordPress table prefixes that start with a digit (for example `7x_`); the tracker no longer throws on every request and takes the site down.
- Fire `db_migration_system_ready` only once when both the kernel and the MU plugin loader bootstrap the migration system.
- Refuse `CREATE TABLE` migrations on a `wpdb` connection other than the global `$wpdb`, because `dbDelta()` would bypass that connection's lock and error checks.
- Remove the empty `kernel.add-providers` callback from the loader and correct the README's kernel integration notes.
- Let Dependabot update the pinned GitHub Actions.

## 1.0.10 — 2026-11-16

- Detect a failed `dbDelta()` query that a later successful query would have masked, so the migration is no longer recorded as applied with missing columns or indexes.
- Restrict `wp migration version --delete` to local/development environments like `rollback` and `execute --down`, because it makes the next `migrate` run `up()` again.
- Pin the shared `sympress/workflows` CI workflows to v1.3.2.

## 1.0.9 — 2026-11-06

- Use the Symfony 8.1.11 security patches released on November 4.

## 1.0.8 — 2026-10-03

- Require explicit retirement for additional legacy adoptions without changing the canonical version; expose exact adoption diagnostics in status and reject canonical/alias version conflicts.
- Validate migration identities and plugin slugs against the 191-byte metadata storage limit before writes.
- Share advisory locks across all migration scopes in a database, configure the timeout, and verify connection/lock ownership before SQL and metadata writes.
- Continue other plugins only after typed operational failures; propagate PHP/programming errors immediately.

## 1.0.7 — 2026-10-02

- Continue other plugins after a failed migration, then return a failing aggregate CLI result.
- Add administrator-only `wp migration adopt` for an explicitly confirmed exact legacy identity/version; retain the recorded version and append-only history without migration SQL.
- Run real database contracts against pinned MySQL 8.4 and MariaDB 11.8 services.

## 1.0.6 — 2026-10-02

- Document the two narrowly scoped WordPress Plugin Check exceptions for the private temporary CSV-formatting stream; WordPress file-operation checks remain enabled elsewhere.

## 1.0.5 — 2026-10-02

- Grant the archive caller the permissions required by the pinned reusable workflow, with artifact attestations still explicitly disabled.
- Exclude development tests, tooling and documentation from the WordPress archive.

## 1.0.4 — 2026-10-02

- Resolve deferred schema SQL under the advisory lock, recheck applied state before planning, and release the lock on planning failures.
- Add the backward-compatible deferred-operation executor contract used by ORM schema migrations.

## 1.0.3 — 2026-10-02

### Fixed

- Block WP-CLI database rollbacks and backward migration targets outside loaded
  WordPress local/development environments, including missing environment APIs.
- Enforce forward-only target execution inside the manager while preserving the
  default library rollback API for explicitly reviewed inverse migrations.
- Correct WP-CLI execution flag synopsis so `--up` and `--down` are recognized;
  the executor continues to require exactly one direction.

## 1.0.2 — 2026-10-02

### Fixed

- Lock migration operations and keep deployment-stable migration state.
- Reconcile migration identities and the order of pending schema migrations.
- Replace migration definitions explicitly and run the database suite against a real database in CI.

## 1.0.1 — 2026-06-19

### Changed

- Split WP-CLI migration command execution and reporting into focused collaborators.
- Adopt shared SymPress QA tooling for package scripts and development dependencies.

### Fixed

- Correct the migration tracker query template.
- Cover rollback behavior when a migration fails during reverse execution.
