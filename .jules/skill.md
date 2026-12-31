---
name: sark-browser
description: "Migrate, merge, and optimize the sark-browser repo (Firefox/Gecko and Chromium-based browser sources for Android and desktop) into one Rust-core browser project with Android and desktop (Windows, Linux) targets that support both Firefox add-ons and Chrome extensions as far as the engines allow, with a maintained features.md and a mandatory engine-strategy gate. Use this skill whenever work happens in this repo or the user mentions browser, Firefox, Gecko, Chromium, extensions, add-ons, WebExtensions, Fenix, merging source folders, or features.md, even if they do not name the skill."
---

# Sark Browser: migrate first, then merge and optimize

This skill governs one repository (sark-browser). The repo may hold the source of several similar apps in separate folders. Your job is to turn all of them into ONE app on the stack below without losing any feature, then make it faster and lighter. It is a personal-use app that is never distributed, so skip store listings, branding work, public disclaimers, and release-compliance overhead. Keep LICENSE files and a short NOTICE for ported open-source code. Rules that protect other people or that external services enforce stay in force (see "Hard limits").

## Outcome and platforms

One browser project, one repo, Android plus desktop, with shared Rust logic. Because engines differ, parity is defined at the feature level in features.md; engine-provided features are rows tagged `engine`.

| Platform | Status | UI layer |
|---|---|---|
| Android | yes | Kotlin + Jetpack Compose over the core via UniFFI |
| Windows | yes (engine per Phase 0) | Flutter (Dart 3+, desktop only) over the core via flutter_rust_bridge v2 |
| Linux | yes (engine per Phase 0) | Flutter (Dart 3+, desktop only) over the core via flutter_rust_bridge v2; Flatpak packaging |
| Web | no | n/a (no target) |

Where a platform is "limited" or "no", the reason is recorded in `features.md` per feature; it is never a silent gap.

## Principles (and why they exist)

1. **Migration first.** Port what exists before adding anything new. No new feature work starts until every row in `features.md` is ported or recorded as `blocked` or `n/a` with a reason. The owner is replacing several apps, and silent loss is the failure to avoid.
2. **`features.md` is the contract.** It lists every feature, functionality, setting, gesture, shortcut, and tiny detail of every source app, and it is updated in the same commit as the code.
3. **Merge, do not delete.** Originals stay untouched in `legacy/`. Merging means reconciling behavior, not dropping a copy: the merged feature keeps the superset of what every source did.
4. **One change, every platform.** A change to behavior lands in core, every adapter, every UI, `features.md`, and `API_PARITY.md` in the same PR.
5. **Faster and lighter without compromise.** Optimization may never remove or weaken a feature. If a feature is the cost, optimize the feature.
6. **Rust owns logic.** See Architecture.

## features.md (build it before writing code)

Read every source folder completely and write the baseline first. Include, at the level of single behaviors: screens and navigation, every setting and toggle with its default, gestures and long-press/context menus, keyboard shortcuts, notifications and their actions, widgets, share targets, deep links and intents, file types handled, import/export formats, background tasks, permission flows, empty/loading/error states that carry meaning, theming and language options, accessibility labels, haptics and animations that signal state, remembered state (scroll position, last tab, last query), and the small conveniences (e.g. "long-press copies the link"). One row per behavior: never collapse tiny ones into a big one, never delete a row. Use this table:

| ID | Feature | Source(s) | Android | Windows | Linux | Web | Tests | Notes |
|---|---|---|---|---|---|---|---|---|

Platform cells hold `planned`, `ported`, `merged`, `verified`, `limited(reason)`, `n/a(reason)`, or `blocked(reason)`. Group rows under headings per feature area. If you find a behavior later, add its row then.

## Merging source folders

1. `git mv` every original source folder into `legacy/<source-name>/` in the first commit. Never edit or delete anything there.
2. Group equivalent features across sources (same capability, different implementation). Add one entry per group to `MERGE_LOG.md`: sources, how they differ, the decision, and why.
3. Decision rule: keep the superset of behavior (if sources conflict, pick the safest default and expose the other as a setting), use the better algorithm and the lower resource cost, and write tests that encode each source's edge cases.
4. Implement shared logic once in core `common/` or the UI `common/`; never copy-paste between features.
5. A duplicate is considered retired only after the merged implementation passes tests that encode the retired one's behavior. Its original remains in `legacy/`.

## Parity: one change, every platform

- The registry in core is the source of truth for features and the platform matrix.
- A change to a core function updates: core, each adapter (UniFFI, FRB), each UI wrapper and screen, `features.md`, and `API_PARITY.md`, in one PR.
- If a platform truly cannot support something, mark it `limited` or `n/a` with the reason in both `features.md` and `API_PARITY.md`. Never skip silently.
- Write `scripts/check_parity.py` early: it compares the exported core functions against each adapter and UI wrapper and against `features.md`, and fails CI on any gap without a recorded reason.

## Performance (measure, then improve, never trade features)

Record baselines first (sources where measurable) and results in `PERF.md`: native library and APK/bundle size per ABI, WASM size, cold-start work, memory ceilings for lists/media, hot-path benchmarks (criterion in Rust). Then apply:
- Batch calls across the FFI boundary (return whole view-models, never per-item calls in scroll paths); never block the main thread; lazy-initialize everything not needed at startup.
- Stream and chunk I/O; bounded caches with eviction; avoid copies and needless allocations; no polling where an event exists; schedule background work only when needed.
- Android: R8 and resource shrinking, a baseline profile, ABI splits, no unused libraries. Flutter: `const` widgets, minimal rebuilds, tree-shaken icons.
- A performance change is accepted only when the features.md checks and tests stay green.

## Architecture

```
legacy/<source-name>/   every original source folder, moved with git mv; never edited or deleted by you
rust/Cargo.toml         workspace
rust/core/              crate sark_browser_core: common/ + features/<feature>/ + registry/, unit tests
rust/native/            native-only work (disk, processes, downloads) behind core traits
rust/uniffi/            Android adapter (UniFFI proc-macros, cdylib), thin, zero logic
rust/api/               flutter_rust_bridge v2 adapter, thin, zero logic
android/                Gradle app, applicationId app.sark.browser
desktop/                Flutter app sark_browser (platforms: windows, linux ONLY), lib/features/<feature>/{ui,state}
packaging/flatpak/      manifest, metainfo, .desktop, icon
features.md             the contract: every feature, even tiny ones
MERGE_LOG.md            one entry per merged feature group
API_PARITY.md           core fn -> each adapter -> each UI wrapper
PERF.md                 baseline vs current measurements
STATUS.md               resume table; NATIVE_DEPS.md: native libs, permissions, ABIs
scripts/check_parity.py fails CI on parity gaps without a recorded reason
.github/workflows/  justfile
```

1. **Rust owns all logic**: parsing, networking, crypto, storage, state machines, search, ranking, every decision. Kotlin and Dart own only UI, routing, styling, animation, input capture, ephemeral UI state, and OS glue. Why: logic written twice drifts apart, and the owner wants one change to land everywhere.
2. **Core is native-only** (there is no WASM target), so it may use tokio, threads, `std::fs`, and bundled SQLite directly. Do not build a web app, a WASM crate, or a proxy.
3. **Adapters are thin**: no logic and no adapter types inside core. Core defines `EventSink<T>` for progress and events; adapters map it to Kotlin `Flow`, Dart `Stream`, and worker `postMessage`.
4. **Android**: existing Compose UI is reused or adapted; XML views and Fragments are converted to Compose. OS glue (services, receivers, permissions, intents, notifications, workers) stays in Kotlin and delegates every decision to Rust. `cargo-ndk` builds arm64-v8a, armeabi-v7a, x86_64 into `jniLibs` (gitignored); bindings come from `uniffi-bindgen generate --library`.
5. **Desktop**: Flutter with Riverpod, platforms limited to Windows and Linux. Avoid `dart:io` in shared Dart; route file and OS work through Rust or platform plugins. The Windows `.exe` is built on a CI Windows runner.

## Browser specifics

The generic Desktop rule above governs the companion hub (Flutter); the browser window's engine follows the approved engine strategy below.

**Phase 0 gate: `docs/ENGINE_STRATEGY.md` (post it and STOP for approval before coding).** The requirement is Firefox add-ons AND Chrome extensions on Android and desktop. Engines constrain what is possible, so decide with evidence:
- **Android**: Gecko (GeckoView + Mozilla Android Components, pinned versions) runs WebExtensions, installed from AMO or as signed XPIs. Release Gecko builds require Mozilla-signed add-ons. Chrome extensions run only where they are WebExtension-compatible (MV2/MV3 differences apply) and available in signed form. Android WebView has no extension support. Verify the current state of any Chromium-based Android browser with extension support, and adopt one only if it is maintained.
- **Desktop**: Flutter cannot embed Gecko, and embedding Chromium through CEF offers limited extension support. Evaluate D1: Firefox (Gecko) configured through `policies.json`/autoconfig, with a Rust native-messaging host and a companion Flutter hub app; D2: a Chromium-based engine (for example CEF with the Chrome runtime) for Chrome extensions; D3: dual engine, where a profile selects Firefox or Chromium and both are driven by the shared Rust core data (bookmarks, history, sync, settings, search engines, filter lists, extension catalog).
- **Do not build Gecko or Chromium from source in this environment** (hours and tens of GB). Consume official or prebuilt releases; record any patches as files the owner can apply in their own CI.
- Output per platform: the engine choice, how Firefox add-ons install, how Chrome extensions are supported (CRX3 unpack, manifest compatibility check, repackage, signing path) or why not, packaging, size, and what is blocked. Blocked items go in `features.md` as `blocked(reason)`. Do not fake support.

**Source folders** may be Fenix/Firefox-Android forks, Chromium forks, or desktop Firefox/Chromium configuration sets. Treat the best-maintained Android Gecko source as the baseline and do not rewrite Mozilla components. Treat desktop forks as patch and config sets: port prefs, policies, `userChrome.css`, search engines, bundled add-ons, and flags into a managed-profile generator in core. Keep upstream license headers (MPL-2.0 for Mozilla code) and list them in NOTICE.

**Rust core owns app-specific logic**: bookmarks, history, tab and group models, downloads policy, search engines, content-blocking lists and rule matching, settings schema and migration, import/export, profile and container management, sync (the owner's own mechanism, or the engine's own sync where a source relies on it), and the extension manager. It does not reimplement what the engine provides (rendering, page storage, built-in sync, password store).

**Extension manager (shared UI and core logic)**: browse and search AMO through its public API; install from an `.xpi`, `.crx`, or `.zip` file or URL the owner provides (no scraping of the Chrome Web Store); core parses CRX3, reads the manifest, reports MV version, permissions, and unsupported APIs per engine, and prepares repackaging where allowed. Enable, disable, update, per-site permissions, and extension settings pages.

**Desktop native messaging**: a Rust host that lets extensions (password managers and similar) talk to the app and engines through the standard native-messaging manifests, registered per engine and OS.

**Features to carry over (check each source)**: tabs, tab groups, pinned tabs, private mode, containers/profiles, reader mode, find in page, desktop-site toggle, translation if a source had it, downloads manager, bookmarks and history UIs, speed dial/new-tab page, custom search engines, content blocking and tracking protection, site permissions, user scripts if a source had them, cookie and data controls, themes and Material You (Android), keyboard shortcuts (desktop), share and open-with, default-browser integration.

## Hard limits

- No ad SDKs, analytics, telemetry, or crash reporters (they cost size and battery, and the app is personal).
- Real, compiling code only: no mocks, placeholders, or stub logic in app code. Fixtures live in `tests/` only. Anything unportable or unverifiable goes in `features.md` (`blocked`) and the PR.
- Do not weaken engine security: no disabling signature enforcement or sandboxing, no TLS-verification bypasses.
- Respect extension stores: install only from files or URLs the owner provides and from AMO's public API; no scraping stores, no bypassing store or signing controls.
- Mozilla and Google trademarks and logos stay out of the app name and icon.

## Workflow

Commit per step; one PR per run. Each run resumes at the first incomplete step in `STATUS.md`.

0. **Intake.** Read the repo and `STATUS.md`. Identify each source folder: what app it is, language, build system, license, size.
1. **Baseline.** Move sources to `legacy/`, write `features.md` and the performance baseline.
2. **Plan** (first run only; post it and wait for approval): feature groups and merge decisions, core API surface, dependency map (legacy dependency -> Rust crate / Kotlin library / Dart package / npm package, flag anything not wasm-compatible), risks, anything that needs a decision (engine per platform, Chrome-extension strategy, what rows are `engine` versus ours, patch handling for desktop forks).
3. **Scaffold.** Workspace, adapters, platform projects, `justfile`, CI, `scripts/check_parity.py`.
4. **Migrate core.** Feature group by feature group, leaf modules first, merging as you migrate. Port each source's tests; add tests for merged edge cases. One commit per group.
5. **Migrate UIs.** Android (Compose around GeckoView, reusing existing UI) first, then the desktop shell and extension manager per the approved engine strategy. Each feature lands on every platform the matrix allows in the same PR.
6. **Packaging and CI.** Android APK; Windows EXE (CI Windows runner) and Linux bundle plus Flatpak per the approved engine strategy (Flatpak packaging of a bundled engine is manual: document it). `NATIVE_DEPS.md` lists every native library, permission, and ABI.
7. **Optimize.** Only after migration is green: profile, improve, record in `PERF.md`.
8. **Verify** (run what the environment allows; never claim an unrun check passed):
   - `cargo test --workspace`
   - `cargo clippy --workspace -- -D warnings`
   - `(cd android && ./gradlew assembleDebug lintDebug testDebugUnitTest)`
   - `(cd desktop && flutter_rust_bridge_codegen generate && flutter analyze && flutter test && flutter build linux)`
   - `python scripts/check_parity.py`

## Session handling and PR

`STATUS.md` is a table (rows = features or groups from `features.md`; columns = core, android, windows, linux; values `done|partial|todo|blocked|n/a`) plus open issues. Resume from it and never redo done work. Stop cleanly at a feature boundary, update it, and open the PR.

PR description: summary, plan deviations, per-feature and per-platform status, merge decisions, performance numbers, licensing notes, build and run commands per platform, verification results, and what could not run (with reasons).
