# Changelog

## 3.0.5

- `LogInstance` and `BrowserLogInstance` declare the six default levels, `debug`, `info`, `success`, `warn`, `fail` and `error`, as `(group, message, metadata?) => void`. Every logger has them, but the types carried them only through `Record<string, any>`. A consumer typed against a logger shape such as `{ info?: ... }` rejected a real instance as having no properties in common, and an application had to wrap or cast its logger to hand it to a package.

## 3.0.4

- Raised the dependency ranges to the current releases: `@trebired/result` to `^1.4.1`, `@trebired/utils` to `^0.9.7`.
- Moved the repository's own Code Discipline config to `@trebired/code-discipline` 8 and the named preset `@trebired/configs/code-discipline/preset_01` from `@trebired/configs` 0.6.0.

## 3.0.3

- `loadCachedConfigSync` takes the boundary directory `findConfigSync` already accepted, so a caller can say where the search for `.trebired/logger/config.ts` stops. Without one the search still walks to the filesystem root, which lets a package that carries no config of its own inherit the prefix of whatever sits above it on disk.

## 3.0.2

- A log group can be guarded. `registerLogGroupGuard({ prefixes, check })` installs one guard, and every record on both runtimes passes it once its group is final, in `prepareEntry`, so a group assembled at runtime is read exactly like a literal one. The guard sees `{ group, level, source }` and either returns or throws; the package holds the registry and no policy of its own. With no guard registered the behaviour is unchanged, at the cost of one string test per record.

- `applyGroupPrefix`, `normalizeGroupPrefix` and `packageGroupPrefixFromSource` moved to `src/core/group-prefix.ts`. Nothing changed in what they do; `packageGroupPrefixFromSource` is exported from the same place as before.

  This lands as a patch on purpose. The addition is additive and the config contract is unchanged, and `forVersion` compatibility is major and minor, so a minor would invalidate the `.trebired/logger/config.ts` shipped by every other package and strip the prefix they log under until each one republished.

All notable changes to `@trebired/logger` will be documented here.

This project follows semantic versioning once published.

## 3.0.1

- One checkpoint worker thread now serves every store in a process instead of one thread per log directory. A process that logs into many directories, such as the platform writing one store per deployment, opened a thread and a database connection for each of them.

## 3.0.0

Saved logs now live in one SQLite database per log directory, `<dir>/logs.db`, instead of a JSONL directory tree. The tree design could not be patched into shape. One agent installation held 1,684,962 files: 6.5 GB on disk for 974 MB of data. Every log line ran a mkdir, a marker write, a stat loop and a separate append, and every query walked the whole tree. 2.7.2-2.7.4 reduced the symptoms; this release replaces the storage layer.

### Breaking changes

- **Saving logs requires Bun.** The store uses `bun:sqlite`, which is loaded only when a logger opens a directory. A logger without `dir` still runs on Node.js. A logger with `dir` on Node.js prints one notice and keeps logging to the console. The Node.js runtime notice is gone. `@trebired/logger/browser` and `@trebired/logger/browser/react` are unchanged.
- **Existing logs are not read or migrated.** The logger creates `logs.db` next to the old group and partition folders and never touches them. Delete the old folders by hand when you no longer need them.
- **The native addon is removed.** The package no longer ships `.node` binaries. The `TB_LOGGER_*` environment switches and the `fflate` and `tar-stream` dependencies are gone.
- **Queries.** `getLogsForDir()`, `getAllLogs()` and `getAllLogsAcrossPartitions()` are replaced by `queryLogs(dir, options)` and `log.queryLogs(options)`.
  - The result is `{ entries, nextCursor, hasMore, total, levels }`.
  - `groupKey` is now `group` and matches the group and its children: `server` includes `server.sync`.
  - `totals` is replaced by `count: true`. Without it `total` is `null` and no rows are counted.
  - New options: `minLevel`, `since`, `until`, `search`, `cursor`, `offset` and `order`.
  - `limit` defaults to 100 and is capped at 1000.
  - `partition: "*"` reads every partition. `partition: null` reads unpartitioned entries.
  - `log.queryLogs()` defaults to the logger's active partition.
  - `listGroups()` returns each group with its entry count and last write.
- **Partitions.**
  - A partition is now a label on stored entries, not a folder. Finalizing, renaming and merging update rows in chunks instead of rewriting files.
  - `promotePartition()` is removed. Use `finalizePartition(name, { ifExists })`, where `ifExists` is `"merge"` (default), `"error"` or `"replace"`. The `"switch"` policy is removed.
  - Finalize actions are `renamed`, `merged`, `replaced`, `activated`, `marked-permanent` and `already-final`. `activated-target` became `activated`, `already-finalized` became `already-final`, and `switched` is gone.
  - The finalize result reports `movedEntries` instead of `sourceExisted`, `targetExisted`, `temporaryBefore` and `temporaryAfter`.
  - Removed: `createPartition()`, `copyPartition()`, `movePartition()`, `mergePartition()`, `deletePartition()`, `deleteLogs()`, `buildTemporaryPartitionName()`, `isTemporaryPartitionName()` and partition marker files. Whether a partition is temporary is stored with the partition.
  - `renamePartition(dir, { from, to, ifExists })` returns the renamed partition's info.
  - `deletePartitions(dir, { names, temporary, olderThan, keep })` deletes matching partitions and their entries.
  - `getPartitionInfo()` and `listPartitions()` return `name`, `temporary`, `createdAt`, `firstAt`, `lastAt`, `entries` and `bytes`. These are read from stored counters, never by scanning entries.
  - Error code `partition-merge-target-same-as-source` is removed and `partition-not-found` is added.
- **Temporary partitions** are no longer deleted when a logger switches away from them or closes. Retention deletes a temporary partition once it has had no writes for 24 hours and no live logger holds it.
- **Export.** `exportPartition()` and `exportPartitions()` are replaced by `exportLogs(dir, { outputPath, format, ...filters })`, which streams matching entries as `jsonl` or `jsonl.gz`. `snapshotStore(dir, { outputPath })` writes a consistent copy of the database.
- **Retention is on by default.**
  - Defaults: entries older than 14 days are deleted, and the store is capped at 256 MB by deleting the oldest entries. Retention runs one second after a logger opens its store, then every 10 minutes.
  - Options: `maxAgeDays`, `maxSize`, `intervalMs` and `temporaryMaxIdleHours`. Pass `false` to `maxAgeDays` or `maxSize` to turn that limit off.
  - Removed options: `maxPartitions`, `maxFileSize`, `compressOldFiles` and `cleanupIntervalMs`.
  - `runRetention()` runs a pass on demand.

### Changed

- Writes are batched. Entries are queued and written in one transaction per batch, every `flushIntervalMs` (default 50) or as soon as `batchSize` entries (default 2000) are queued. A full batch is written inline, so a synchronous burst of log calls no longer overflows the queue. `getStats()` reports `batches`.
- SQLite's automatic WAL checkpoint is off on the connection that logs. A worker thread per store copies the WAL into the database and runs `snapshotStore()`, so a commit never waits for a disk sync on the thread that logs.
- Measured on a btrfs SSD:
  - 1,000,000 entries are written at about 200,000 entries per second.
  - The newest 100 entries of a 1,000,000-entry partition are read in 0.25 ms.
  - Logging 10,000 entries per second while querying pauses the event loop for at most 6 ms.
  - Writing the backlog of a sustained 1,000,000-entry burst to disk has been observed to pause the process once for up to 190 ms.
- The configured `timeZone` now only affects console output and `buildPartitionName()`. Stored timestamps are UTC milliseconds.

## 2.7.4

- Fixed saved-log queries and retention cleanup blocking the event loop. The native `queryLogs` and `cleanupLogs` ran synchronously on the main thread, so a query over a large store froze the whole process. On an agent holding 1,684,935 files, every sync froze the agent for 12-52 seconds; its socket stopped accepting connections and the platform's 2.5 second readiness probe never got an answer. Both now run on the libuv thread pool. The same query holds the event loop for at most 1 ms.
- Added the `totals` query option. Queries count the rows of every file in scope to report exact totals, which opens every saved file. `totals: false` picks the newest files by name and opens only as many as the limit needs. On the same store a 100-entry query dropped from 14 seconds to 3.2 seconds. `metadata.total.logs` and the per-partition `count` are `0` when totals are skipped; file and directory counts stay exact. The default is unchanged.

## 2.7.3

- Moved reading saved logs into the native backend. `getAllLogs()` walked the store in JavaScript and built an object for every file before filtering, so a store with many files needed gigabytes of memory for a query that returns a handful of entries. The walk, row counting and file selection now happen in Rust and only the entries a query actually returns cross into JavaScript. An agent holding 1,683,946 log files went from 1.6-3.5 GB of memory to 105 MB.
- Moved retention cleanup into the native backend. It listed every file in the store before deleting or compressing anything, which held the whole listing in memory on a timer.
- Fixed which entries a query with a limit returns. Files are picked newest first and always by whole timestamp groups, so entries recorded in the same hour by different groups or levels can no longer be skipped, and the native and JavaScript paths return identical results.
- The JavaScript fallback, used when the native addon is missing, no longer reads every file twice: it counts rows by streaming lines and only parses the newest files a limit needs.

## 2.7.2

- Fixed saved logs creating one file per second. The file name stamp used the entry's second, so every second of logging started a new file instead of appending to the current one; a service logging a few lines a second produced hundreds of thousands of files a day. One agent installation held 1,683,946 files taking 6.5 GB, nearly all of it filesystem overhead for tiny files. The stamp is now the hour, so entries append to one file per hour, group and level, and rotation still happens on `maxFileSize`. The file name format is unchanged, so existing files stay readable.
- Fixed a query reading and parsing every log file twice. `getAllLogs()` parsed every file to summarize it, parsed every matching file again, concatenated all entries and only then applied the limit, so a small `limit` still loaded the whole directory into memory. Reading the logs of that same installation took gigabytes of memory per call. Summaries now count rows by streaming lines instead of parsing them, and a query with a limit reads matching files newest first and stops parsing once it has enough, counting the rest. Results, totals and per-partition counts are unchanged.
- Fixed summarizing the same files twice when a query covered every partition.

## 2.7.1

- Updated the shipped `.trebired/logger/config.ts` `forVersion` to `2.7.0` and the `@trebired/code-discipline` / `@trebired/configs` ranges to `^7.2.0` / `^0.4.0`. The logger config named an older release, so under `@trebired/logger` 2.7 the version check threw and this package's log prefix was dropped.

## 2.7.0

- Changed the `forVersion` check to pass the config object to `resolveForVersion()`, which `@trebired/utils` 0.9.0 requires. A config that does not declare `forVersion` as its first key now fails instead of loading.
- Updated the `@trebired/utils` dependency range to `^0.9.0`.

## 2.6.3

### Fixed

- Preserved nested `Error` metadata before console rendering and JSONL writes so logged failures retain
  their `name`, `message`, `cause`, and enumerable fields such as `code`, `errno`, and `syscall`.

## 2.6.2

### Changed

- Moved the `@trebired/utils` dependency range from `^0.6.0` to `^0.8.0`, matching the rest of
  the `@trebired` packages. For 0.x versions those two ranges are disjoint (`>=0.6.0 <0.7.0` vs
  `>=0.8.0 <0.9.0`), so any project combining this package with one already on `^0.8.0`
  (`@trebired/frontend`, `@trebired/uploads`, `@trebired/env`, `@trebired/security`) resolved two
  copies of `@trebired/utils` — a hoisted 0.6.x alongside a nested 0.8.x — duplicating code and
  letting app-level imports of `@trebired/utils` silently resolve to a different copy than this
  package used internally. Nothing this package uses changed across those releases; the only
  breaking change in 0.8.0 was the env module moving to `@trebired/env`, which this package does
  not import.

## 2.6.1

### Fixed

- Partition scanning is roughly 65x faster. `parse_log_name()` compiled its filename regex on every call, and that call runs once per file, so a store with tens of thousands of small log files spent nearly all of its scan time rebuilding the same pattern. The regex is now compiled once. Scanning a real 18-partition store of 41,128 files went from 23.8s to 0.37s, with identical totals and last-activity timestamps. Anything that reads partition metadata pays this cost — `getPartitionInfo()` triggers a full scan, so application boots that inspect partitions were stalling for tens of seconds.
- Row counting no longer allocates a `String` per line, walking the bytes in a fixed buffer instead, and the per-file metadata and row-count work inside a partition now runs across the thread pool. Both are minor next to the regex fix but keep large partitions cheap.

## 2.6.0

### Added

- `isTemporaryPartitionName(name)` tests whether a partition name was produced by `buildTemporaryPartitionName()`, matching the `-tmp-<8 hex>` suffix it appends. Callers that only need to know whether a partition is temporary can now check the name instead of reading the partition through `getPartitionInfo()`, which walks every log file it contains. On a store with 17 partitions and roughly 40,000 files, that distinction is the difference between a few milliseconds and 22 seconds.

## 2.5.32

- Updated the result dependency range to the current package release so consumers do not retain older nested logger-adapter installs.

## 2.5.31

- Removed dead `config.creator` from `package.json`.
- Updated shared utilities to `@trebired/utils@^0.6.0` and replaced the removed `readPackageIdentity()` with `readPackageJsonUrl()` + `readOrganizationIdentity()` + `packageSlug()`/`joinLogGroup()`. No change to exported metadata values.

## 2.5.28

- Updated shared utilities to `@trebired/utils@^0.4.4` so config `forVersion` failures use the compact source-level diagnostic.

## 2.5.27

- Updated shared utilities to `@trebired/utils@^0.4.3`.
- Replaced local value, config normalization, and package metadata helpers with shared utilities.

## 2.5.25

- Updated the shared Trebired config dependency to `@trebired/configs@^0.1.2`.

## 2.5.24

- Added browser runtime package-prefix inference for scoped package sources while keeping unscoped browser/app sources unprefixed.

## 2.5.22

- Fixed `.trebired/logger/config.ts` loading from installed packages under `node_modules` so Node runtimes no longer hit native TypeScript type-stripping limits.
- Added a Node package-config smoke test for installed package logger configs.

## 2.5.20

- Added `.trebired/logger/config.ts` loading and normalization helpers through `@trebired/logger/config`.
- Applied project logger defaults automatically when creating server logs while preserving caller-specific runtime options.

## 2.5.19

- Removed top-level `tb.logger.json` console visibility discovery from server and native runtimes.
- Kept console visibility controlled by explicit logger options only.

## 2.5.18

- Adopted the external `@trebired/configs` preset and updated Code Discipline tooling to `@trebired/code-discipline@^6.0.9`.

## 2.5.17

- Updated the Code Discipline devDependency and lockfile to public `@trebired/code-discipline@^5.5.2`.
## 2.5.16

- Adopted the shared Trebired Code Discipline preset so package configs only keep repo-specific policy.
- Updated the Code Discipline devDependency and lockfile to public `@trebired/code-discipline@^5.5.1`.

## 2.5.15

- Updated the package Code Discipline config to the platform-aligned rule set, including formatting, redundant path segment cleanup, removable comment checks, structural blank lines, and dry checks.
- Updated the Code Discipline devDependency and lockfile to the current public `@trebired/code-discipline@^5.3.0`.

## 2.5.14

- Refreshed package dependency ranges and lockfile state with `bun update` after adopting the `.trebired/code-discipline` structure.

## 2.5.13

- Moved Code Discipline config, alias-map state, generated tsconfig paths, and reports to `.trebired/code-discipline/`.
- Updated the `@trebired/code-discipline` devDependency to `^4.10.0`.

## 2.5.12

- Updated Code Discipline configuration to the `imports` rule with dead import removal enabled.
- Updated logger package metadata fallback so package-owned notices stay under the organization root when package metadata is unavailable.
- Updated internal package dependency ranges to the current published sibling releases.

## 2.5.11

- Fixed a broken published-package build: a fresh checkout has no committed `.code-discipline/generated/` output, and nothing regenerated it before `typecheck`/`build`, so every internal `#hash` import failed to resolve. `typecheck` and `build` now run `prepare:generated` first.
- Standardized package metadata (author field, config-driven organization name, dropped the Node engine constraint) and migrated `.code-discipline/config.ts` to `defineCodeDisciplineConfig`.
- Normalized README structure and removed the license footer.
- Updated the `@trebired/code-discipline` devDependency to 4.8.0.

## 2.5.9

- Added package-owned organization metadata and derived logger package notices from `package.json`.
- Kept browser-facing logger constants free of package metadata filesystem reads.
- Updated internal package dependency ranges to the current sibling package releases.

## 2.5.8

- Removed dead test scripts and stale test commands from publish workflows and maintainer docs.

## 2.5.7

- Removed package test suites and banned committed `*.spec.ts`/`*.spec.tsx` files through Code Discipline.
- Added Code Discipline enforcement for hardcoded `trebired` strings outside package metadata.
- Migrated Code Discipline to `.code-discipline/config.ts` with alias-map sync output.
- Updated package-generated artifact ignores and internal package dependency ranges.

## 2.5.6

- Moved package-owned logger startup notices under the `trebired.logger.initialize` group root while leaving caller-supplied log groups unchanged.

## 2.5.5

- Added `@trebired/result` as the internal outcome surface for touched logger backend operations so rotation, finalization, and related flows no longer maintain duplicate package-local result types.
- Enforced the current `@trebired/code-discipline` policy across the touched source, native, example, and test paths while preserving the public logger API and log format behavior.

## 2.5.4

- bumped the repository package version forward after the `2.5.3` npm publish so the repo can continue from the next unreleased patch state without republishing the same contents

## 2.5.3

- fixed the packed package metadata so runtime alias imports and declaration alias imports resolve to built files that actually exist in the published tarball
- added a publish-preparation step that rewrites compiled `dist` alias imports to relative built paths and rewrites packed `package.json` imports from source aliases to `./dist/...`
- strengthened package verification to inspect the real tarball, check expected native binaries, verify TypeScript resolution, and smoke-test Bun imports for `@trebired/logger` and `@trebired/logger/browser`

## 2.5.2

- Enforced the package `tb.code-discipline.ts` policy across `src`, tests, and examples, including synced import aliases and normalized `tsconfig` path metadata.
- Reduced small duplicated helper/value logic while keeping the public logger API and runtime behavior unchanged.

## 2.5.0

- Added top-level `tb.logger.json` auto-discovery for server runtimes so developers can hide selected log groups from console output without affecting saved logs or stream events.
- Added exact-and-descendant console visibility matching for hidden groups, plus warning-and-ignore behavior for invalid `tb.logger.json` files.
- Expanded the Rust native addon with config discovery and parsing for console visibility policy loading, while keeping a behavior-matching JS fallback when native loading is unavailable.

## 2.4.3

- Changed generated partition name prefixes to include the same plain numeric sequence slot as saved log filenames, so helper-built partitions now default to shapes like `YYYY-MM-DD-HH-mm-ss-1-...`.
- Added optional `sequence` support to partition naming helpers so callers can explicitly build prefixes like `YYYY-MM-DD-HH-mm-ss-2-...`.

## 2.4.2

- Changed partition time prefixes from the old hour-only `YYYY-MM-DD-HH-0000` shape to the explicit `YYYY-MM-DD-HH-mm-ss` format.
- Changed saved log file timestamp prefixes to use the explicit `YYYY-MM-DD-HH-mm-ss` format before the trailing sequence number.
- Changed rolled log file sequence suffixes from zero-padded values like `0000` and `0001` to plain numeric values like `1`, `2`, and `10`.

## 2.4.0

- Added `finalizePartition()` on live logger instances so applications can finalize temporary partitions with package-owned merge or switch behavior instead of open-coding promotion fallbacks.
- Added structured partition finalization results, including explicit actions such as `renamed`, `merged`, `switched`, `marked-permanent`, and `already-finalized`.
- Added `ifExists` conflict policies to live partition promotion flows while keeping `promotePartition()` strict by default.
- Added `getPartitionErrorCode()` and `isPartitionError()` so advanced callers can inspect partition lifecycle failures without parsing raw error strings.

## 2.3.1

- Changed package greeting logs to use the `logger.initialize` group instead of `logger.loader`.

## 2.3.0

- Changed native storage loading to try the bundled native backend by default in all runtimes, fall back to the JS backend automatically on load failure, and use `TB_LOGGER_DISABLE_NATIVE=1` as the explicit opt-out switch.
- Added Linux ARM64 GNU to the bundled native release matrix for npm publish and package verification.

## 2.2.0

- Changed the project license from MIT to GNU AGPL-3.0.
- Added automatic cleanup for temporary partitions that are no longer current so stale temp partitions are deleted during partition switches, promotions, logger dir changes, and shutdown.
- Added partition size reporting in megabytes alongside raw bytes, plus combined `listPartitions()` totals across all returned partitions.
- Expanded the native Rust backend to rewrite partition files during copy, move, rename, and merge flows instead of leaving that work in TypeScript.
- Refactored the native crate into focused modules for scan, rewrite, archive, log-file helpers, and shared utilities, and split storage query helpers into dedicated TypeScript modules for easier maintenance.

## 2.1.1

- Changed `prepublishOnly` to build the host native addon before publish and verify the packed tarball contents.
- Added publish-time guards so full releases fail unless the expected Linux and macOS native `.node` files are present in the package tarball.
- Added npm packaging overrides for `native/*.node` so bundled binaries are not dropped from published archives.
- Changed the bundled native release matrix to publish Linux GNU and macOS binaries only, leaving musl targets on the JS fallback path for now.

## 2.1.0

- Added partition export helpers for single-partition and multi-partition exports with `tar.gz` as the default format and `.zip` as an alternate format.
- Added export convenience methods on live logger instances that flush pending writes before archiving.
- Added export archives with a shared `manifest.json` while preserving raw exported log files byte-for-byte under `logs/<partition>/...`.
- Added a Rust native storage backend for partition scanning and archive creation, plus a JS fallback backend and Bun-safe native fallback behavior.
- Added platform-specific native binary loading so one `@trebired/logger` package can bundle prebuilt Linux and macOS `.node` files under `native/` and select the right binary at runtime.
- Reused the new storage scan backend for partition info totals so large partition summaries can share the same native/JS seam as export.
- Changed error console output to keep pretty log headers while emitting a plain `path:line:column` location line and raw stack frames for better terminal and IDE navigation.

## 2.0.0

- Added `@trebired/logger/browser` for framework-neutral browser logging with the same levels, metadata conventions, grouping rules, and scoped logger behavior as the server logger.
- Added `@trebired/logger/browser/react` with `LogProvider`, `useLog()`, and `LogErrorBoundary` as a thin React adapter on top of the browser runtime.
- Added a runtime-neutral log stream context so stream listeners can distinguish `{ runtime: "server", dir }` from `{ runtime: "browser", transports }`.
- Rebuilt partition handling as a clean-break subsystem with no legacy partition marker or legacy log filename compatibility.
- Added partition naming helpers for time-prefixed names, arbitrary caller suffixes, full-name sanitization, and temporary partition names.
- Added live partition lifecycle APIs on logger instances, including `getPartition()`, `setPartition()`, `promotePartition()`, `listPartitions()`, and `getPartitionInfo()`.
- Added standalone partition management helpers for creating, listing, inspecting, renaming, moving, copying, merging, and deleting partitions.
- Added `deleteLogs()` for file-bucket deletion by partition, age, day, hour, group, level, and temporary-partition filters.
- Changed query metadata and partition summaries to use real partition names or `null` for unpartitioned logs.

## 1.1.3

- Added optional `partition` storage folders so one logger dir can keep separate deployments, sessions, environments, or other caller-defined log trees.
- Added `maxPartitions` retention cleanup and changed retention defaults so logs are kept forever unless a deletion number is configured.
- Added `metadata.total` and `metadata.partitions` summaries to saved-log query results.
- Replaced the old query API names with `getAllLogs()`, `getAllLogsAcrossPartitions()`, and `getLogsForDir()`.
- Removed support for `getAll()` and `getEntriesForDir()`.

## 1.1.2

- Changed saved-log query helpers to return `{ logs, levels, metadata }` instead of a bare log array.
- Added top-level level configuration metadata to query results, including custom logger levels.
- Added a continuous dummy logger demo that writes to the OS temp directory and exits cleanly on interrupt.
- Documented that the demo supports Linux and macOS; microslop Windows is not supported.
- Removed configurable `defaultGroup`; the implicit group is now always hardcoded to `"default"`.

## 0.1.0

- Added top-level `timeZone` support for saved filenames and console timestamps.
- Kept `recorded_at` as UTC ISO 8601 for machine-readable log entries.
- Added `console.locale` support for console timestamp display formatting.
- Added runtime-default locale handling for console output.
- Added configurable default log group.
- Added console display options for timestamp, group, and metadata while always showing level and message.
- Added publish-ready package metadata, README, MIT license, and contribution guide.
- Added built `dist` package exports.
- Added async queued file writing with `flush()`, `close()`, and `getStats()`.
- Added group-based JSONL storage with ISO-style filenames.
- Added retention cleanup, max-size rolling, optional gzip compression, redaction, serializers, sampling, request middleware, stream events, and query helpers.
- Initial public release.

- Standardized package metadata ordering and contributing guidance around the Trebired writing style.
