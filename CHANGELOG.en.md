# Changelog

[中文文档](CHANGELOG.md)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.1-alpha.2] - 2027-01-01

### Changed

- Compatibility checked against DeepSeek Harness 0.4.1-alpha.2. The upgrade guide published in the installed 0.4.1-alpha.2 package (`v0.4.1-alpha.2/cordis-fiber-inject`) makes `fiber.inject` a read-only accessor and requires plugins that replace dependencies at runtime to use `fiber.setInject()`; this plugin declares its Host and Client dependencies statically and never writes `fiber.inject`, so no migration applies. Inspecting the installed 0.4.1-alpha.2 packages confirms the Host and Client contracts it relies on are unchanged: Workspace registry archive, pin, detach, membership, workspace listing, and the `archivedSessionIds`/`pinnedSessionIds` getters; Session list, summary, persistence, query, and JSONL header reads; Config Editor configuration layers; `dshHomePath`; Typert `src-json` registration, Remote `$mount`, the `remote:sessionArchive` namespace service, and the `typertRemote` binding; the `settings.section` and `settings.section.icon` slots; the workspace, settings, slots, locale, renderer, and theme services and all `--dsw-*` tokens the plugin uses; and the `sessions.handleSessionRemoved` and `sessions.refresh` Client actions. No runtime or data migration is required.
- The existing `engines.dsh` range (`^0.2.2-rc.1 || ^0.3.0-rc.1 || ^0.4.0-alpha.1 || ^0.4.1-alpha.1`) already admits 0.4.1-alpha.2, so the supported host range is unchanged. The package version now matches the verified host version, `0.4.1-alpha.2`; documentation, source, test, and AGENTS notes identify alpha.2 as the checked host.

## [0.4.1-alpha.1] - 2026-12-30

### Changed

- Compatibility checked against DeepSeek Harness 0.4.1-alpha.1. All 17 upgrade guides for this release were reviewed: Cordis bail dispatch, FiberError and fiber liveness/signal changes, binary Remote results in the browser, Agent preset selection, workspace folders inside the installation directory, the unified Session inbox projection, sidebar text previews, session modes, Computer Use preset rows, DeepSeek account credential sources, file creation modes, local shell providers, pi-ai 1.12.0 model catalog changes, Schedule cleanup errors, and Auto mode review behavior. None reaches a surface this plugin uses: it registers effects only during apply, has no bail listeners or fiber signal handling, uses JSON Remote codecs, does not call agentPresets.recompose or implement IWorkspaces, does not use pendingSubmissions or chat flow slots, and writes plugin state with Node.js builtins. Inspecting the installed 0.4.1-alpha.1 packages confirms the Host and Client contracts this plugin relies on remain unchanged: Workspace registry archive, pin, detach, membership, and workspace listing; Session list, summary, persistence, query, and JSONL header reads; Config Editor configuration layers; `dshHomePath`; Typert `src-json` registration and Remote `$mount`; the workspace, settings, slots, locale, renderer, and theme services and the `--dsw-*` tokens; the `settings.section` and `settings.section.icon` slots; and the `sessions.handleSessionRemoved` and `sessions.refresh` Client actions. No runtime or data migration is required.
- `^0.4.0-alpha.1` does not admit a 0.4.1 prerelease, so `^0.4.1-alpha.1` was added to `engines.dsh` (`^0.2.2-rc.1 || ^0.3.0-rc.1 || ^0.4.0-alpha.1 || ^0.4.1-alpha.1`) while retaining the older host lines. The package version now matches the verified host version, `0.4.1-alpha.1`; documentation, source, test, and AGENTS notes identify alpha.1 as the checked host.

## [0.4.0-rc.2] - 2026-12-29

### Changed

- Compatibility checked against DeepSeek Harness 0.4.0-rc.2. The official upgrade guide for rc.2 only changes the POSIX permissions requested by the `write` and `apply_patch` tools for new text files, which this plugin does not use. Comparing the published rc.1 and rc.2 packages confirms that the Host and Client contracts this plugin relies on are unchanged: Workspace registry archive, pin, detach and membership operations; Session list, summary, persistence, query and JSONL header reads; Config Editor configuration layers; `dshHomePath`; Typert registration and Remote `$mount`; the workspace, settings, slots, locale, renderer and theme services and the `--dsw-*` tokens; and the `settings.section` and `settings.section.icon` slots. The rc.2 client changes are limited to Windows titlebar layout and sidebar behavior and the version string embedded in Settings General. No runtime or data migration is required.
- The existing `engines.dsh` range (`^0.2.2-rc.1 || ^0.3.0-rc.1 || ^0.4.0-alpha.1`) already admits 0.4.0-rc.2, so the supported host range is unchanged. The package version now matches the verified host version, `0.4.0-rc.2`; documentation, source, test, and AGENTS notes identify rc.2 as the checked host.

## [0.4.0-rc.1] - 2026-12-27

### Changed

- Compatibility checked against DeepSeek Harness 0.4.0-rc.1. After 0.4.0-alpha.2, the only upgrade guide is the 0.4.0-alpha.3 item that moves LLM map declarations to `@deepseek-ai/dsh-llm/types`; this plugin imports no DSH packages and declares no LLM maps, so no migration applies. The rc.1 sources confirm the contracts it uses remain available: Host Session list and summary fields, Session persistence and query reads, Config Editor configuration layers, `dshHomePath`, the JSONL session-directory layout and read-handle header, Workspace registry archive and pin operations, the Client Workspace/UI Workspace/Session services, the `settings.section` and `settings.section.icon` slots, Remote `$mount`, and Typert `src-json` registration. No Remote, slot, persistence, or UI migration is required.
- The existing `engines.dsh` range (`^0.2.2-rc.1 || ^0.3.0-rc.1 || ^0.4.0-alpha.1`) already admits 0.4.0-rc.1, so the supported host range is unchanged. The package version now matches the verified host version, `0.4.0-rc.1`; documentation, source, test, and AGENTS notes identify rc.1 as the checked host.

## [0.4.0-alpha.2] - 2026-12-26

### Changed

- Compatibility checked against DeepSeek Harness 0.4.0-alpha.2. The official alpha.2 upgrade notes cover agent creation, Web composition ordering, Conversation scroll marks, the timer service key, Computer Use helper builds, Workspace Files locations, Forge service grouping, input triggers, Node PTC configuration, session search endpoints and service, local fork history, team defaults, and the `workspace/session-stop` payload. None of those surfaces are used by this plugin: it reads existing Agent and Session handles, uses native Node timers, keeps the existing Settings slots and Remote/Typert registration, and retains its own guarded deletion flow, which neither listens to `workspace/session-stop` nor calls `workspaceRegistry.deleteSession()`. The Workspace registry and client services, Session list/persistence/query, JSONL layout, and design tokens the plugin relies on are unchanged, so no runtime or data migration is required.
- The existing `engines.dsh` range (`^0.2.2-rc.1 || ^0.3.0-rc.1 || ^0.4.0-alpha.1`) already admits 0.4.0-alpha.2, so the supported host range is unchanged. The package version now matches the verified host version, `0.4.0-alpha.2`; documentation, source, test, and AGENTS notes identify alpha.2 as the checked host.

## [0.4.0-alpha.1] - 2026-12-23

### Changed

- Compatibility checked against DeepSeek Harness 0.4.0-alpha.1. The Workspace model now uses saved environments: a Workspace is identified by its id, membership comes from `workspace.sessionIds`, and the Client-side `Workspace.path` is only the default environment's main directory. On hosts whose workspaces advertise `defaultEnvironmentId`, archived and unarchived project grouping now uses that membership only; the legacy directory fallback is retained solely for older host snapshots. Host archive, unarchive, state, and detach calls remain compatible, so plugin-state files and audit logs need no migration.
- The Client reads its Remote namespace through `ctx.get('remote:sessionArchive')`, with the legacy dotted key as a fallback for older hosts. The namespace is mounted by the plugin itself, so a top-level `remote:sessionArchive` injection would never start; a root `ctx.remote.sessionArchive` property read throws without that injection. The Remote descriptor, payloads, result shapes, and error handling are unchanged. Active-session refusals remain refusals, and automatic archiving never stops running work.
- Added `^0.4.0-alpha.1` to `engines.dsh` (`^0.2.2-rc.1 || ^0.3.0-rc.1 || ^0.4.0-alpha.1`) while retaining the existing supported host lines. The package version now matches the verified host version, `0.4.0-alpha.1`.

## [0.3.0-rc.5] - 2026-12-23

### Changed

- Compatibility checked against DeepSeek Harness 0.3.0-rc.5. The official rc.4-to-rc.5 notes only make the `pwsh` tool's `description` argument optional and adjust foreground-timeout status display; neither is used by this plugin. The Settings slots, Remote/Typert registration, Workspace registry and client services, Session list/persistence/query, JSONL layout, and design tokens the plugin relies on are unchanged, so no runtime or data migration is required.
- The existing `engines.dsh` range (`^0.2.2-rc.1 || ^0.3.0-rc.1`) already admits 0.3.0-rc.5, so the supported host range is unchanged. The package version now matches the verified host version, `0.3.0-rc.5`; documentation and source/test notes identify rc.5 as the checked host.

## [0.2.4] - 2026-12-18

### Changed

- Compatibility checked against DeepSeek Harness 0.3.0-rc.4. The official rc.3-to-rc.4 delta only makes the Bash tool's `description` argument optional and adjusts terminal tool-card presentation, neither of which this plugin uses. The Settings slots, Remote/Typert registration, Workspace registry and client services, Session list/persistence/query, JSONL layout, and design tokens the plugin relies on are unchanged, so no runtime or data migration is required.
- The existing `engines.dsh` range (`^0.2.2-rc.1 || ^0.3.0-rc.1`) already admits 0.3.0-rc.4, so the supported host range is unchanged. The package version, documentation, and source/test notes now identify rc.4 as the checked host.

## [0.2.3] - 2026-12-16

### Changed

- Compatibility checked against DeepSeek Harness 0.3.0-rc.3. The rc.2-to-rc.3 upgrade guide only changes Chat mode tools and working-directory context and Computer Use defaults and cleanup, which this plugin does not use. The Settings slots, Remote/Typert registration, Workspace registry, Session list/persistence/query, Config Editor/Loader values, JSONL layout, client Session/Workspace services, and design tokens the plugin relies on remain compatible, so no runtime or data migration is required.
- The existing `engines.dsh` range (`^0.2.2-rc.1 || ^0.3.0-rc.1`) already admits 0.3.0-rc.3, so the supported host range is unchanged. The package version, documentation, and source/test notes now identify rc.3 as the checked host.

## [0.2.2] - 2026-12-14

### Changed

- Verified DeepSeek Harness 0.3.0-rc.2. The rc.1-to-rc.2 upgrade guide only moves Computer use from an optional bundle to a built-in profile setting, which this plugin does not use. The Settings slots, Remote/Typert registration, Workspace registry, Session list/persistence/query, Config Editor/Loader values, JSONL layout, and design tokens the plugin relies on are unchanged, so no runtime or data migration is required.
- The existing `engines.dsh` range (`^0.2.2-rc.1 || ^0.3.0-rc.1`) already admits 0.3.0-rc.2, so the supported host range is unchanged. The package version, documentation, and source/test notes now identify rc.2 as the verified host.

## [0.2.1] - 2026-12-14

### Changed

- Settings merges the auto-archive toggle and retention selector into one control: choosing **Never** turns automatic archiving off, while 3, 7, 14, or 30 days (or a stored custom value) enables it with that retention period. The Host settings document, validation, and Remote contract are unchanged, so existing profiles keep their configuration without migration.

## [0.2.0] - 2026-12-13

### Changed

- Verified DeepSeek Harness 0.3.0-rc.1. Every contract this plugin uses still holds on that release, so no Remote, slot, persistence, or UI contract migration was required: the `settings.section` and `settings.section.icon` slots with their owner and standard props, the Client `locale` and `inject` registration options, the hand-written Typert invocation and its `typertRemote` binding, the Workspace registry archive and pin sets, `sessionController.list`, `sessionPersistence.open`/`list`, `sessionQuery.listSessions`, `configEditor` Loader-expression values (`{ __jsExpr }`), the `dshHomePath` service, the JSONL `<root>/<project>/<sessionId>` log layout, the client Remote descriptor and strict codec, the Workspace and Session snapshots, and every `--dsw-*` design token the styles use.
- The package now declares its supported host line in `engines.dsh` (`^0.2.2-rc.1 || ^0.3.0-rc.1`), so a profile on an older or unverified host refuses the plugin instead of loading it silently. `testManifestDeclarations()` pins the declared range together with the rest of the manifest.
- CI also runs both test scripts on Node.js 26, matching the runtime lines DeepSeek Harness 0.3.0-rc.1 supports.

### Security

- Automatic archiving remains disabled by default, and the permanent-delete gates for unsafe ids, live sessions, pinned sessions, ambiguous logs, and log identity mismatches are unchanged.

## [0.1.6] - 2026-11-19

### Fixed

- Automatic archiving now considers closed persisted Sessions on every supported DeepSeek Harness 0.2.2 release (verified on 0.2.2-rc.5). `SessionSummary.agentAvailable` only reports whether a Session currently owns a live Agent, so every persisted Session without an open Agent was being excluded and a scan could never produce a candidate. Users who already enabled automatic archiving will see the first scan archive up to 50 Sessions older than the retention cutoff.

### Changed

- Verified DeepSeek Harness 0.2.2-rc.5. Every contract this plugin uses (Settings section slots and owner props, Remote/Typert registration, Workspace registry, Session list fields, Session persistence and query, client module loading, and all `--dsw-*` design tokens) is unchanged between 0.2.2-rc.3 and 0.2.2-rc.5; no Remote or UI contract migration was required.

## [0.1.5] - 2026-11-18

### Fixed

- A refused or unreadable permanent delete can no longer hide sessions that were never deleted. Only ids the Host reports as `deleted` or `skipped` enter the page-local removal layer; a failed delete from the unarchived view no longer marks its target as gone.
- A delete that fails in a later request chunk still removes the sessions already confirmed by earlier chunks from the client list, instead of discarding the confirmed prefix with the error.
- The mount-time archive reconciliation no longer cancels itself when the DSH Workspace snapshot changes while the Host state read is in flight, and a failed read stays retryable instead of consuming the page visit.
- The unarchived list now honors confirmed removals too, so hosts without incremental session removal do not keep a deleted row visible there.
- Archive-set reconciliation is read-only: it no longer calls `workspaces.unarchiveSession` and cannot undo a concurrent archive. A successful later archive clears the page-local removal tombstone for that id.

## [0.1.4] - 2026-11-14

### Fixed

- After a confirmed permanent deletion, archived rows now disappear from the list immediately and are reconciled against the Host's authoritative archive set, so reopening Settings does not restore them and the archived list and the DSH sidebar agree again.
- Business refusals (`{ error: { code, message } }`) and Host answers without a readable deletion batch are now reported with the Host's reason or an explicit error notice. Previously they collapsed into the neutral "no changes" result and silently removed nothing.
- **Delete all** and group deletes now split their ids into consecutive smaller requests (well inside the Host's 500-id per-request cap) and aggregate the results. A view with more than 500 archived sessions used to be refused with `bad-request: at most 500 sessions per request`, which read as nothing happening.

## [0.1.3] - 2026-11-13

### Changed

- Verified compatibility with DeepSeek Harness 0.2.2-rc.3. Every contract this plugin uses (Settings section slots and owner props, Remote/Typert registration, Workspace registry, Session list fields, Session persistence and query, client module loading, and all `--dsw-*` design tokens) is unchanged between 0.2.2-rc.2 and 0.2.2-rc.3; no runtime code changed.
- Documented that sessions created by DeepSeek Harness 0.2.2-rc.3's experimental DeepSeek chat import plugin are ordinary sessions: they follow normal retention, archive, restore, and permanent-delete rules.

## [0.1.2] - 2026-11-12

### Fixed

- Danger menu rows, danger buttons, and error notices now use the `--dsw-alias-state-error-primary` design token. The previous `--dsw-alias-label-error` name is not defined by DeepSeek Harness, so that text silently fell back to the body text color instead of red.

### Changed

- Verified compatibility with DeepSeek Harness 0.2.2-rc.2. Every contract this plugin uses (Settings slots and owner props, Remote/Typert registration, Workspace registry, Session list fields, Session persistence, client module loading) is unchanged between 0.2.2-rc.1 and 0.2.2-rc.2; the Settings navigation icon keeps working through the official `settings.section.icon` slot.

## [0.1.1] - 2026-11-05

### Added

- Settings navigation icon registered through the DeepSeek Harness 0.2.2 `settings.section.icon` slot.

### Changed

- Verified compatibility with DeepSeek Harness 0.2.2-rc.1. Older hosts keep the default navigation glyph.
- Documented that the plugin UI remains English and Chinese; additional host languages introduced in 0.2.2 fall back to English.

## [0.1.0] - 2026-11-03

### Added

- Initial public release of the DeepSeek Harness session archive management plugin.
- Manual archive and restore workflows in Settings, with English and Chinese UI.
- Optional automatic archiving with configurable retention and scan interval.
- Search, filtering, sorting, and project grouping for archived and unarchived sessions.
- Guarded permanent deletion with session ID and log identity validation, plus local audit records.
- Public package identity `dsh-session-archive`, bilingual documentation, and cross-platform CI.

### Security

- Automatic archiving is disabled by default.
- Permanent deletion refuses unsafe IDs and live or pinned sessions.

[0.4.1-alpha.2]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.4.1-alpha.2
[0.4.1-alpha.1]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.4.1-alpha.1
[0.4.0-rc.2]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.4.0-rc.2
[0.4.0-rc.1]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.4.0-rc.1
[0.4.0-alpha.2]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.4.0-alpha.2
[0.4.0-alpha.1]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.4.0-alpha.1
[0.3.0-rc.5]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.3.0-rc.5
[0.2.4]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.2.4
[0.2.3]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.2.3
[0.2.2]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.2.2
[0.2.1]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.2.1
[0.2.0]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.2.0
[0.1.6]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.1.6
[0.1.5]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.1.5
[0.1.4]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.1.4
[0.1.3]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.1.3
[0.1.2]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.1.2
[0.1.1]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.1.1
[0.1.0]: https://github.com/ailawu0409/dsh-session-archive/releases/tag/v0.1.0
