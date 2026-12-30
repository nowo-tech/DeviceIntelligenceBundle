# Upgrade Guide

This guide provides step-by-step instructions for upgrading Device Intelligence Bundle between versions.

## Table of contents

- [Unreleased](#unreleased)
- [To 1.11.2](#to-1112)
- [To 1.11.1](#to-1111)
- [To 1.11.0](#to-1110)
- [To 1.10.3](#to-1103)
- [To 1.10.2](#to-1102)
- [To 1.10.1](#to-1101)
- [To 1.10.0](#to-1100)
- [To 1.9.3](#to-193)
- [To 1.9.2](#to-192)
- [To 1.9.1](#to-191)
- [To 1.9.0](#to-190)
- [To 1.8.0](#to-180)
- [To 1.7.0](#to-170)
- [To 1.6.0](#to-160)
- [To 1.5.2](#to-152)
- [To 1.5.1](#to-151)
- [To 1.5.0](#to-150)
- [To 1.4.1](#to-141)
- [To 1.4.0](#to-140)
- [To 1.3.3](#to-133)
- [To 1.3.2](#to-132)
- [To 1.3.1](#to-131)
- [To 1.3.0](#to-130)
- [To 1.2.2](#to-122)
- [To 1.2.1](#to-121)
- [To 1.2.0](#to-120)
- [To 1.1.5](#to-115)
- [From 1.1.3 to 1.1.4](#from-113-to-114)
- [From 1.1.2 to 1.1.3](#from-112-to-113)
- [From 1.1.1 to 1.1.2](#from-111-to-112)
- [From 1.1.0 to 1.1.1](#from-110-to-111)
- [From 1.0.1 to 1.1.0](#from-101-to-110)
- [General upgrade process](#general-upgrade-process)
- [To 1.0.1](#to-101)
  - [Behaviour you may notice](#behaviour-you-may-notice)
  - [Demo only](#demo-only)
  - [Breaking changes](#breaking-changes)
- [To 1.0.0 (initial release)](#to-100-initial-release)
  - [Requirements](#requirements)
  - [Enable and configure](#enable-and-configure)
  - [Breaking changes](#breaking-changes-1)
- [Future versions](#future-versions)
- [Getting help](#getting-help)

## Unreleased

## To 1.11.2

From **1.11.1**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

## To 1.11.1

From **1.11.0**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

## To 1.11.0

From **1.10.3**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

## To 1.10.3

From **1.10.2**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

## To 1.10.2

From **1.10.1**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

From **1.10.1** (patch 1.10.2): no schema change and no configuration change are needed.

- **Custom adapters without the atomic port: `find()` must read storage.** The `find()` re-read of 1.10.1 protects a
  host's status change only when your `find()` returns the current stored row. A Doctrine ORM `find()` returns the
  object already in the identity map, and a caching repository returns its cached copy: then the re-read is stale and
  the revocation is still reverted. Implement `AtomicDeviceRepositoryInterface` for ORM-based adapters (see
  [CONCURRENCY.md](CONCURRENCY.md#custom-repository-adapters)). A row lock in `find()` can help the analysis only; the
  stability recalculation has no surrounding transaction.
- **Upsert retries.** A row found by the locking read on the third attempt now gets one more `UPDATE` pass instead of
  an error.
- **Cost on MySQL and MariaDB.** Each collect request outside a host transaction makes up to three extra round trips
  (read the session value, lower it, set it back) when the session `innodb_lock_wait_timeout` is above the bound.
  `SET STATEMENT … FOR` (MariaDB) covers one statement only, not the unit's transaction, so it is not used. Set
  `doctrine.lock_timeout_ms: 0` to skip them.

## To 1.10.1

From **1.10.0**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

No schema change and no configuration change are needed.

- **MySQL and MariaDB: the analysis unit bounds its lock wait.** `doctrine.lock_timeout_ms` (default 5000) now also
  applies on MySQL and MariaDB: the analysis unit's own transaction lowers the session `innodb_lock_wait_timeout` to
  the bound, in whole seconds rounded up, and sets the previous value back afterwards. A collect request that waits
  for a row lock held elsewhere now answers 409 `CONFLICT_001` after about 5 s instead of the server's 50 s. Set
  `doctrine.lock_timeout_ms: 0` to keep the server's value. A session value already at or below the bound, and units
  inside a host transaction, are left alone.
- **Custom `DeviceRepositoryInterface` adapters without `AtomicDeviceRepositoryInterface`.** The analysis and the
  stability recalculation now call `find()` again right before `save()`, and keep the stored status, first-seen time
  and metadata (and, in the recalculation, everything but the stability). The analysis adds one to the stored count.
  This keeps a status change made by the host while the analysis was assessing the risk, which 1.10.0 could revert
  for these adapters. It is not complete protection: implement `AtomicDeviceRepositoryInterface` (see
  [CONCURRENCY.md](CONCURRENCY.md#custom-repository-adapters)) to fully fix the status overwrite of advisory
  GHSA-crq5-q557-89xf. Your `find()` is called once more per matched analysis and per recalculated device, and the
  recalculation no longer stores a device deleted while it ran.
- **Upsert after a unique violation.** When the conflicting row is deleted before the bundle reads it again (an erasure
  or cleanup at the same moment), the bundle now tries the `INSERT` again instead of throwing
  `LookAlikeIdentifierException`. A real look-alike still fails closed.

## To 1.10.0

From **1.9.3**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

```bash
composer update nowo-tech/device-intelligence-bundle --with-dependencies
```

The release requires `nowo-tech/transaction-contract` ^1.0 and `nowo-tech/transaction-doctrine` ^1.6 (pulled in by
Composer). It has no schema change. See [CONCURRENCY.md](CONCURRENCY.md).

- **Collect endpoint: 409 on lock conflicts.** A deadlock, lock-wait timeout or serialization failure while the
  observation is stored now answers 409, where it used to answer 500. The answer is
  `{"error": "conflict", "code": "CONFLICT_001"}`, with `X-Conflict-Code` and `Retry-After`, or `CONFLICT_002` without
  `Retry-After`. The bundled browser client treats any non-2xx as a failed collect, as before. To keep a 503, set
  `conflict_response.status: 503`. Cross-origin callers that read the code must list `X-Conflict-Code` in
  `Access-Control-Expose-Headers`.
- **Analysis order.** The device row is now written after the risk assessment, in the same transaction as the
  observation. A custom risk rule or event listener that reads a *new* device back from the repository during the
  assessment no longer finds it. Use the `Device` in the `RiskContext` or the event instead.
- **Revocation of an inactive trust.** Revoking an expired or already revoked trust now sets only `revoked_at`. It
  keeps the stored trusted-at time, expiry and label, which earlier releases reset.
- **Concurrent duplicates are no longer errors.** With the Doctrine repositories, a concurrent first save of the same
  device and user updates the row the other request stored. The `device_intelligence.login_associate_raced` log line
  is therefore no longer emitted for them. Custom adapters that throw `UniqueConstraintViolationException` are still
  handled as before.
- **Custom repository adapters.** Implement the optional `Atomic*RepositoryInterface` ports
  (`Nowo\DeviceIntelligence\Port`) to get the atomic login count, revocation and observation count. Without them,
  the previous read-modify-write is kept.
- **Host transactions.** Inside an open host transaction, every bundle write runs in its own savepoint. A conflict in
  the analysis unit is rethrown as `Nowo\TransactionContract\TransientStorageFailure` with nothing of the unit
  committed. On host routes the bundle does not answer it: register transaction-doctrine's Symfony bundle (or map it
  yourself) to answer 409.

## To 1.9.3

From **1.9.2**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

From **1.9.2**: no change needed.

GDPR erasure and export (the `nowo_device_intelligence.personal_data` ports and the UserKit `device_intelligence`
eraser / `devices` export section) reach again the rows that releases before 1.9.2 stored for identifiers 1.9.2
refuses. 1.9.2 skipped those users, so their rows stayed in the database after an erasure request and were missing
from an export (audit RE1-L1). The default subject resolver and the UserKit eraser's `previous_email` now use
`DeviceIntelligencePersonalDataSubject::forPersonalDataRequest()`:

- an identifier 1.9.2 accepts matches exactly itself, as before;
- an identifier 1.9.2 refuses (an internal NBSP, ZWSP, bidi mark or tab; edge whitespace) matches its raw value and,
  when different, its `trim()`med value, which is what earlier releases stored for it. Each is compared byte for byte
  (`===`), never through the column collation, so look-alikes (`ana lopez` for `ana\u{00A0}lopez`, `Bob` for
  `bob `) are never erased or exported.

Only erasure and export change; trust, device-user and observation reads and writes keep the strict 1.9.2 rules.

If your application has both a user `bob` and a user `bob ` (edge space), releases before 1.9.2 already stored both
under `bob`, so the rows cannot be told apart: an erasure for `bob ` now also deletes `bob`'s rows, and an Art. 15
export for `bob ` also includes `bob`'s device rows (first / last seen, sign-ins, OS and browser family, trust dates). Check
for such pairs before you erase or export: list your users whose identifier differs from its `trim()`med value and
look up whether a user with the trimmed identifier also exists (for example
`SELECT u.id FROM app_user u JOIN app_user t ON t.username = TRIM(u.username) WHERE u.username <> TRIM(u.username)`,
adapted to your user table; compare in binary on MySQL). They are rare; the scan in [To 1.9.2](#to-192) lists the
refused identifiers stored by this bundle. A custom
`personal_data.subject_resolver` that builds subjects with `fromUserIdentifier()` keeps the 1.9.2 behaviour; switch
it to `forPersonalDataRequest()` to reach the legacy rows.

To check after an erasure that no row is left, run the scan of [To 1.9.2](#to-192) step 1 again.

## To 1.9.2

From **1.9.1**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

From **1.9.1** (target 1.9.2). Doctrine storage on MySQL / MariaDB only (REQ-SEC-006); PostgreSQL, SQLite and the
in-memory repositories need nothing.

`DeviceTrustServiceInterface::trust()` / `revoke()` (and the trusted-device / device-user repositories' `save()`) may
now throw `Nowo\DeviceIntelligence\Exception\LookAlikeIdentifierException` on a table that still folds (below); catch it where you call
them if you want a friendlier message than an error page. A duplicate of exactly the same user (a concurrent request)
is still reported as the original `UniqueConstraintViolationException`.

**What changes without any action.** Trust and device-user lookups re-check `device_id` and `user_identifier` with
`===`, so `Jose@`, `josé@` or `jose@ ` never resolve to `jose@`, and a write never updates a look-alike's row. On a
table that still has a folding collation, the `(device_id, user_identifier)` unique keys reject a second look-alike on
the same device: the repository then throws `LookAlikeIdentifierException` (fail closed) and that link / trust is not
stored. `UserIdentifier` no longer trims: identifiers with edge whitespace, control or format characters or non-ASCII
spaces are refused, and the security resolver's callers treat them as "no user". Lower-cased ASCII emails (and any
other identifier without those characters) behave exactly as before.

**Schema.** New schemas get a NO PAD binary collation on `device_id` and `user_identifier` of `device_trust`,
`device_user` and `observation` (`doctrine:migrations:diff` now proposes it). Existing tables keep their collation
(`utf8mb4_unicode_ci`, `utf8mb4_0900_ai_ci`, `utf8mb4_uca1400_ai_ci`, …) until you run the `ALTER` below. The re-check
already protects them; run the `ALTER` so that look-alike users can each link and trust the same device. The table
names below use the default `table_prefix` `device_intelligence_`; adjust them to yours.

1. Detection, before the `ALTER` (read-only):

   ```sql
   -- current collation of the identity columns
   SELECT TABLE_NAME, COLUMN_NAME, COLLATION_NAME
     FROM information_schema.COLUMNS
    WHERE TABLE_SCHEMA = DATABASE()
      AND TABLE_NAME IN ('device_intelligence_device_trust', 'device_intelligence_device_user', 'device_intelligence_observation')
      AND COLUMN_NAME IN ('device_id', 'user_identifier');

   -- user identifiers the current collation merges: grouped by the column's own collation, compared in bytes
   -- (run once per table: device_trust, device_user, observation)
   SELECT MIN(HEX(user_identifier)) AS one_variant_hex,
          COUNT(DISTINCT CAST(user_identifier AS BINARY)) AS variants,
          COUNT(*) AS row_count
     FROM device_intelligence_device_trust
    WHERE user_identifier IS NOT NULL
    GROUP BY user_identifier
   HAVING COUNT(DISTINCT CAST(user_identifier AS BINARY)) > 1;

   -- the byte variants of one group, with the devices they are on
   SELECT HEX(user_identifier) AS user_hex, device_id, revoked_at, expires_at
     FROM device_intelligence_device_trust
    WHERE user_identifier = 'jose@example.com'
    ORDER BY HEX(user_identifier), device_id;

   -- stored identifiers 1.9.2 refuses: edge spaces; C0 / C1 controls; NBSP, soft hyphen, ALM; U+1680, U+180E;
   -- U+2000-200F, U+2028-202F, U+205F-206F; U+3000; BOM; U+FFF9-FFFB; tag characters. Unreachable from now on
   -- (GDPR erasure and export reach them again since 1.9.3, see Unreleased).
   -- The byte-aligned pattern covers the common cases; the PHP scan below is the authoritative check.
   SELECT id, HEX(user_identifier) AS user_hex
     FROM device_intelligence_device_trust
    WHERE HEX(user_identifier) REGEXP '^(..)*(0[0-9A-F]|1[0-9A-F]|7F|C2[89][0-9A-F]|C2A0|C2AD|D89C|E19A80|E1A08E|E2808[0-9A-F]|E280A[89A-F]|E2819F|E281A[0-9A-F]|E38080|EFBBBF|EFBFB[9AB]|F3A08[01][89AB][0-9A-F])'
       OR HEX(user_identifier) REGEXP '^20|20$';

   -- device ids (upper-case ULIDs; anything else is a legacy anomaly)
   SELECT id, HEX(device_id) FROM device_intelligence_device_trust
    WHERE device_id COLLATE utf8mb4_bin NOT REGEXP '^[0-9A-HJKMNP-TV-Z]{26}$';
   ```

   Authoritative scan in PHP (the same rules as `UserIdentifier`, every `Cc` / `Cf` / `Zs` / `Zl` / `Zp` character),
   e.g. from a one-off command in your application:

   ```php
   use Nowo\DeviceIntelligence\Exception\InvalidValueException;
   use Nowo\DeviceIntelligence\User\UserIdentifier;

   foreach (['device_intelligence_device_trust', 'device_intelligence_device_user', 'device_intelligence_observation'] as $table) {
       foreach ($connection->iterateAssociative("SELECT id, user_identifier FROM $table WHERE user_identifier IS NOT NULL") as $row) {
           try {
               new UserIdentifier($row['user_identifier']);
           } catch (InvalidValueException) {
               echo $table, ' ', $row['id'], ' ', bin2hex($row['user_identifier']), \PHP_EOL;
           }
       }
   }
   ```

   Observations with such an identifier stay readable (their user is treated as unknown); device links and trusts
   with one are no longer listed for anyone.

   A group with more than one variant is a set of distinct users the old collation treated as one. Review their
   trusts: a trust row whose owner is not the account that created it should be revoked
   (`DeviceTrustServiceInterface::revoke()`) or deleted by `id`. The folding unique keys guarantee that no device holds
   two look-alikes yet, so the `ALTER` cannot fail on duplicates.

2. The `ALTER` (one statement per table):

   ```sql
   -- MySQL 8.0.17+ (8.4 included)
   ALTER TABLE device_intelligence_device_trust
     MODIFY device_id CHAR(26) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin NOT NULL,
     MODIFY user_identifier VARCHAR(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin NOT NULL;
   ALTER TABLE device_intelligence_device_user
     MODIFY device_id CHAR(26) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin NOT NULL,
     MODIFY user_identifier VARCHAR(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin NOT NULL;
   ALTER TABLE device_intelligence_observation
     MODIFY device_id CHAR(26) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin NOT NULL,
     MODIFY user_identifier VARCHAR(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin DEFAULT NULL;

   -- MariaDB 10.2+ (11.4 included): the same three statements with utf8mb4_nopad_bin
   -- MySQL 5.7 only: the same three statements with utf8mb4_bin (PAD SPACE: trailing spaces still compare equal; the
   -- re-check covers it)
   ```

   Set the full `server_version` in your DBAL URL / configuration (e.g. `8.4.3` or `11.4.5-MariaDB`). With `8` or
   `8.0` DBAL picks the MySQL 5.7 platform, so the generated schema falls back to `utf8mb4_bin` and the bundle logs a
   warning.

3. If you call `DeviceIntelligencePersonalDataSubject::fromUserIdentifier()` or `new UserIdentifier()` with values
   your application did not trim, trim them yourself first: they are no longer trimmed for you.

## To 1.9.1

From **1.9.0**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

## To 1.9.0

From **1.8.0**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

No configuration or schema change. **Standard hosts: nothing to change.**

- New GDPR ports (`DeviceIntelligencePersonalDataEraserInterface`, `DeviceIntelligencePersonalDataExporterInterface`),
  see [USAGE.md#gdpr-erasure-and-export](USAGE.md#gdpr-erasure-and-export).
- With nowo-tech/user-kit-bundle installed, the `device_intelligence` eraser and the `devices` export section register
  automatically, so an account erasure now also deletes the person's device rows (see the CHANGELOG "Behaviour change").
- **Export section key clash:** UserKit's `PersonalDataExporter` throws a `LogicException` ("Duplicate personal data
  export section") when two providers use the same section key, so the whole personal-data export fails after the
  update if your application already ships a `devices` provider (for example the host application's own export provider). In the same
  upgrade, remove your own provider (and your own `device_intelligence` eraser, which would only find nothing), or set
  `nowo_device_intelligence.personal_data.enabled: false` to keep yours.

## To 1.8.0

From **1.7.0**: no configuration or schema change. **Standard hosts: nothing to change.**

```bash
composer update nowo-tech/device-intelligence-bundle
```

- **DDD hosts without Doctrine ORM (opt-in):** set `doctrine.enabled: false` and alias the four repository ports to
  your adapters (see USAGE, "Standard host or DDD host without Doctrine"). If you forget `doctrine.enabled: false`, the
  build now fails with an explicit message instead of "Could not find the manager name parameter".
- `doctrine/orm` and `doctrine/doctrine-bundle` stay in `require` in 1.x (deprecated since 1.7); 2.0 moves them to
  `suggest`.

## To 1.7.0

From **1.6.0**: no configuration or schema change.

```bash
composer update nowo-tech/device-intelligence-bundle
```

- **Persistence:** the Doctrine repositories write their rows with DBAL (no `flush()`); your own pending changes are
  no longer committed by an analysis. If you relied on that side effect (an entity persisted before a login or a
  request listener and never flushed by your code), flush it yourself. Bundle entities are never left in the identity
  map.
- **Optional `doctrine.entity_manager`**: maps the entities on that manager only (declare it under
  `doctrine.orm.entity_managers`); move the bundle tables to its connection (or point it at the same database).
- **`doctrine.enabled: false`** no longer maps the entities on any manager (auto_mapping included): drop the bundle
  tables from your schema diff if you used that combination.
- **New risk rule `ip_reputation`**: scores only when you alias `IpReputationProviderInterface` to a real provider;
  disable it under `risk.rules.ip_reputation.enabled: false` if you wire a provider but do not want the score.
- **Consent:** alias `ConsentGateInterface` to your consent service to drop collectors the visitor refused.
- **Trust API:** type-hint `DeviceTrustServiceInterface` instead of the final `DeviceTrustService`.
- **2.0 (announced):** `doctrine/orm` and `doctrine/doctrine-bundle` move from `require` to `suggest`.

## To 1.6.0

From **1.5.2**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

- No configuration change and no behaviour change by default.
- The `Nowo\DeviceIntelligence\DeviceIntelligence` service is now built with its constructor instead of the
  `DeviceIntelligence::create()` factory, each collaborator resolved through a port alias
  (`GeoIpProviderInterface`, `MetricsRecorderInterface`, `DeviceLabelerInterface`, `NetworkSignalProviderInterface`,
  `ServerSignalProviderInterface`, `PrivacyProcessorInterface`, `DeviceCandidateProviderInterface`). The defaults are
  the same implementations `create()` uses.
- If you redefined the `DeviceIntelligence` service only to plug a GeoIP, metrics, labeler, network-signal or
  privacy adapter, override that port alias instead and drop the redefinition (see USAGE, "Using it from a DDD /
  hexagonal application"). A redefinition keeps working.
- If your application already aliased one of these interfaces for its own code (up to 1.5.2 the bundle never
  injected them), that adapter is now used by the analysis. Check your `services.yaml` for aliases of the seven
  interfaces above.
- If you plug a privacy processor, decorate the default one and call it first: a replacement takes over the
  consent, `strict` mode and `store_user_agent` filtering of the stored signals (USAGE).

## To 1.5.2

From **1.5.1**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

```bash
composer update nowo-tech/device-intelligence-bundle
```

- The Doctrine entities `DeviceEntity`, `DeviceObservationEntity`, `DeviceTrustEntity` and `DeviceUserEntity` are no
  longer `final`, so Doctrine can generate their proxies on PHP 8.3. If your application removed
  `doctrine.orm.proxy_cache_warmer` (or disabled the warmup) to work around `Cannot generate lazy ghost: class ... is
  final`, drop that workaround. The entities are still internal to the bundle mapping: do not extend them.
- `symfony/asset` and `symfony/translation` are optional: without them the bundle no longer prepends
  `framework.assets` / `framework.translator`. Install `symfony/asset` if you reference the
  `nowo_device_intelligence` asset package, and `symfony/translation` for the translated profiler panel.

## To 1.5.1

From **1.5.0**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

`POST /_device/collect` is only registered by the documented import of
`@NowoDeviceIntelligenceBundle/Resources/config/routes.php` (the Flex recipe adds it). On Symfony >= 7.3 a host
without that import got the endpoint through `routing.controllers`; add the import if the collector script posts to it.

## To 1.5.0

From **1.4.1**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

## To 1.4.1

From **1.4.0**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

## To 1.4.0

From **1.3.3**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

## To 1.3.3

From **1.3.2**:

```bash
composer update nowo-tech/device-intelligence-bundle
```

## To 1.3.2

No action. `nowo:device-intelligence:cleanup` and the Messenger cleanup handler now purge observations in batches of 1000 (same result).

## To 1.3.1

From **1.3.0** — Vitest 4 (dev)

```bash
composer update nowo-tech/device-intelligence-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.3.0

From **1.2.2** — device subscriber runs after the firewall; collect endpoint hardened.

```bash
composer update nowo-tech/device-intelligence-bundle
```

- Collect nonces outside `^[A-Za-z0-9_-]{8,128}$` get HTTP 400; rate-limited collect requests now return 429 (was 403).
- An invalid rate-limit `interval` (e.g. "15 minuts") now fails container compilation instead of silently meaning 60 s.
- `DeviceRequestSubscriber` now runs at priority 7 (after the security firewall), so `trusted` reflects the authenticated user.

## To 1.2.2

From **1.2.1** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/device-intelligence-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.2.1

From **1.2.0** — DI type fix and dependency refresh.

```bash
composer update nowo-tech/device-intelligence-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.2.0

From **1.1.5** — refuse `csrf=none` in prod; Doctrine `SortDirection`.

```bash
composer update nowo-tech/device-intelligence-bundle
php bin/console cache:clear
```

- In `prod`, `endpoint.csrf: none` is rejected. Use a real CSRF mode (or keep `none` only outside prod).
- Ensure `doctrine/orm` is `^3.7` (SortDirection).

## To 1.1.5

From **1.1.4** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/device-intelligence-bundle
php bin/console cache:clear
```

No unreleased upgrade notes.
- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

## From 1.1.3 to 1.1.4

No configuration changes. Behaviour notes for long-running runtimes (FrankenPHP worker, RoadRunner):

- With `doctrine.enabled: false`, the in-memory repositories are now cleared at the start of every main request
  (as under PHP-FPM). They were never meant to share devices or trust grants across requests.
- The rate limiter's fallback map (used only while the cache pool throws) is request-scoped as well.
- The Doctrine repositories now receive the `doctrine` registry and detach their entities after use. If you
  construct them manually, passing an `EntityManagerInterface` still works.
- Full audit: [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md).

```bash
composer update nowo-tech/device-intelligence-bundle
```

## From 1.1.2 to 1.1.3

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/device-intelligence-bundle
```

## From 1.1.1 to 1.1.2

If you develop or CI-test this bundle’s frontend assets, use **Node.js 22.19+** (jsdom 30 requires `worker_threads.markAsUncloneable`). Application runtime PHP/Symfony requirements are unchanged.

```bash
composer update nowo-tech/device-intelligence-bundle
```

## From 1.1.0 to 1.1.1

No breaking changes. **No application upgrade steps.** Hosts using the published IIFE should run `assets:install` (or rebuild Vite) to pick up `device-intelligence.min.js`.

```bash
composer update nowo-tech/device-intelligence-bundle
php bin/console assets:install
```

## From 1.0.1 to 1.1.0

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/device-intelligence-bundle
```

## General upgrade process

1. **Backup** your `config/packages/nowo_device_intelligence.yaml` and database.
2. **Review** [CHANGELOG.md](CHANGELOG.md) for breaking changes.
3. **Update**: `composer update nowo-tech/device-intelligence-bundle`
4. **Clear cache**: `php bin/console cache:clear`
5. **Rebuild assets**: `php bin/console assets:install` (IIFE) or `pnpm run build` in a Pentatrion Vite app.
6. **Test** collect (`POST /_device/collect`) and matching in your environments.

## To 1.0.1

Patch release. No required configuration changes for hosts already on **1.0.0**.

```bash
composer update nowo-tech/device-intelligence-bundle:^1.0
php bin/console cache:clear
php bin/console assets:install
```

### Behaviour you may notice

- After `collect()`, the Web Profiler panel on the **next HTML request** can show the device when the `di_obs` cookie is present, even if `observe_on_every_request` is `false`. Set it to `true` (as the demo does) if you want hydration on every request.
- Profiler labels are translated (domain `NowoDeviceIntelligenceBundle`). Install `symfony/translation` if the panel should not fall back to keys. Hosts that **override** the profiler Twig template must merge the `|trans` usage.
- The published IIFE logs a one-line `script loaded` message in the browser console.

### Demo only

The Symfony 8 demo now uses **Pentatrion Vite** + **pnpm** (`make assets`). Integrators using `asset('js/device-intelligence.min.js', 'nowo_device_intelligence')` are unchanged.

### Breaking changes

None for the public PHP API or default YAML.

## To 1.0.0 (initial release)

This is the first stable release. Install or require the package:

```bash
composer require nowo-tech/device-intelligence-bundle:^1.0
```

### Requirements

- PHP `>=8.3` (`<8.6`). Symfony **8.0** and **8.1+** require **PHP 8.4+**.
- Symfony **7.4**, **8.0**, or **8.1+**.
- Doctrine ORM when `doctrine.enabled: true` (the default).

### Enable and configure

1. Register the bundle (or use the Symfony Flex recipe — see [Installation](INSTALLATION.md)).
2. Import attribute routes (Flex does this) or `config/routes/nowo_device_intelligence.yaml`.
3. Run `php bin/console assets:install`.
4. Load the JS via `asset('js/device-intelligence.min.js', 'nowo_device_intelligence')`.
5. Create Doctrine tables when persistence is enabled.

See [Installation](INSTALLATION.md) and [Configuration](CONFIGURATION.md).

### Breaking changes

None — there is no prior stable release.

## Future versions

For upgrade instructions between versions, see the [Changelog](CHANGELOG.md).

## Getting help

- [Usage](USAGE.md) — integration examples
- [Configuration](CONFIGURATION.md) — all options
- [GitHub Issues](https://github.com/nowo-tech/DeviceIntelligenceBundle/issues)
