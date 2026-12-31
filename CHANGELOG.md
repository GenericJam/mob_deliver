# Changelog

All notable changes to **mob_deliver** are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/spec/v2.0.0.html).

---

## [0.4.2] - 2026-12-31

### Changed
- **Works with mob 0.10.** The requirement is `~> 0.9 and >= 0.9.15` (was
  `~> 0.9.15`, which excluded 0.10.0), so an app can upgrade to mob 0.10 and
  mob_dev 0.8 with mob_deliver in its deps.

## [0.4.1] - 2026-12-03

### Added
- **Static endpoints** (`config :mob_deliver, endpoint_type: :static`):
  the manifest is fetched with `GET <endpoint>/manifests/<app>/<channel>.json`
  instead of `POST /manifest`, so the directory `mix mob_deliver.publish`
  writes can be served as it is by GitHub Pages, a bucket or any file
  server. Blobs, verification, install, rollback and the update gate are
  unchanged. A stale copy from a CDN (or a replayed older publish) is
  refused by the replay floor like any older manifest. Any other
  `endpoint_type` (`false` included; unset or `nil` means `:server`)
  disables the plugin at boot (`{:invalid_endpoint_type, value}`). See
  `decisions/2026-11-13-static-endpoint.md`.
- `MobDeliver.Store.persisted_bodies/1`: the signed manifest bodies
  (active and previous) in the store's persisted state, read from disk
  without verifying them; the update gate recovers its floor from them.

### Security
- **The replay floor fails closed.** A fetched manifest is no longer
  installed, or used by `resolve/1`'s refresh, unless the update gate's
  record of it (the floor) was persisted: `{:error, {:floor_not_persisted,
  reason}}`, logged as an error, and every later check retries the write
  first. Before, a failed write was only logged, and a newer manifest the
  device had verified but not installed (failed prefetch, below
  `min_app_version`, deferred, rolled back) was forgotten at the next
  launch if `gate.json` was lost, corrupt or never written, letting an
  older publish through as long as it was newer than the active one.
- The record is kept in two copies; at start it is the newest manifest
  that verifies among both copies, the old `gate.json` and the store's
  active and previous slots, and a copy that doesn't hold it is rewritten.
  A missing, corrupt or unverifiable copy is skipped (logged), never
  treated as a floor, so it can't block updates.
- **Floors are kept per app and channel** (`<root>/gate/<key>.json`,
  `key` a hash of app and channel). A build on another channel no longer
  discards the previous channel's floor, so production → beta →
  production can't bring back an older production publish. Upgrading
  devices keep the floor in their `gate.json`.

## [0.4.0] - 2026-10-15

### Security
- **An older signed manifest is no longer installed** (MOB-382). Every
  signed manifest stays valid forever, and `check/0` installed any of them
  that wasn't active, rolled back, outgrown or protected, so whoever
  answers `POST /manifest` — a compromised update server, or a
  man-in-the-middle on a plain-HTTP endpoint — could replay an old publish
  and bring back code a later one fixed. A device now refuses any manifest
  older than the newest it has verified (installed or not; the update
  gate's persisted, re-verified record, with the active manifest as a
  second floor), and so does `resolve/1`'s refresh of the server's
  manifest. Refused: `{:error, {:downgrade, %{id:, issued_at:, newest_id:,
  newest_issued_at:}}}`, logged as an error; nothing is downloaded. The
  same manifest fetched again is never refused, nor is the one the device
  runs. A watchdog rollback still reinstates the previous manifest and
  doesn't lower the floor. See `decisions/2026-10-15-replay-floor.md`.

### Changed
- Of two different manifests with the same `issued_at`, the update gate
  now keeps the first one verified (it took the later one), and the
  second is refused as above.

### Added
- `MobDeliver.Gate.newest/1`: the newest verified manifest and its id.

### Upgrading
- To back out a bad update, **publish again** (a new `issued_at`):
  putting the old manifest file back on the server only reaches devices
  that never fetched the newer one.
- Don't publish twice within the same second (the publish task's
  `issued_at` resolution); a device that saw one refuses the other.
- A manifest published with a future `issued_at` (wrong clock) holds
  devices above later publishes until that time passes. To ship before
  then, publish with an explicit `issued_at` after it
  (`MobDeliverServer.build/2`'s `:issued_at`), and give every publish
  until the bad time has passed an explicit `issued_at` later than the
  previous publish's: a normal publish stamps the current time, and a
  reused `issued_at` is a different manifest at the same time; both are
  refused.

## [0.3.3] - 2026-10-15

### Fixed
- **`resolve/1` says the plugin is disabled instead of blaming the
  manifest** (MOB-364). When boot disabled the plugin (malformed
  `trusted_publish_key`, missing settings), resolving a module that isn't
  on the device logged "isn't in the installed manifest; not asking the
  server before the first screen has rendered" and returned
  `{:error, :not_found}`, even after the first screen. It now logs that
  updates are disabled and why, and returns
  `{:error, {:disabled, reason}}` (`:invalid_trusted_publish_key` or
  `{:not_configured, keys}`).

### Added
- `MobDeliver.state/0` has a `:disabled` field: why boot disabled the
  plugin, or `nil`.

## [0.3.2] - 2026-10-09

### Added
- **On-device self-test** (MOB-411). `MobDeliver.SelfTest` implements
  `Mob.Plugin.SelfTest` and is declared in the manifest as `selftest:`. It
  fails if the `:mob_deliver` application is not running, skips (naming the
  keys) on a host that never configured the plugin, fails if
  `config :mob_deliver, :trusted_publish_key` is not a valid ed25519 key,
  otherwise reads `MobDeliver.state/0` and round-trips one probe blob
  through a private `MobDeliver.Store` on a scratch dir under the store
  root, deleted after. Run it with `mix mob.selftest` from a host app
  (mob_dev 0.7.17).

### Changed
- Requires mob >= 0.9.15 (was `~> 0.9.6`), for `Mob.Plugin.SelfTest`.

## [0.3.1] - 2026-10-02

### Fixed
- Opening a screen from the server's newest manifest (JIT) no longer loads
  a version of a bundled module that a newer app build has outgrown
  (MOB-361). 0.3.0 refused such a manifest at install, but navigation could
  still load it, and with it the delivered callees not loaded yet, over the
  newer bundled code for the session. The refresh path now follows the
  install's rule: a manifest shipping an outgrown version isn't used
  (logged), its uncompared versions are compared first, and the resolver
  never loads a module version recorded as outgrown
  (`{:error, :stale_for_build}`).
- Docs: mob loads modules on first use (interactive mode), not all at
  launch, as the 0.3.0 notes on `restart_required` said. An installed
  update applies at the next launch to modules the session has loaded; a
  screen not opened yet takes it when first navigated to.

## [0.3.0] - 2026-10-02

### Fixed
- A new app build no longer runs older delivered code over its newer
  bundled modules (MOB-361). Each install records the bundled versions
  (`:beam_lib.md5`) of the modules the manifest overrides; when a launch
  finds any of them changed (a store update, `mix mob.deploy --native`, or
  a BEAM push), the manifest is stale for that build: the app runs its
  bundled code, the manifest's outgrown module versions are remembered,
  and `check/0` returns the new `{:ok, :stale_for_build}` for any manifest
  still shipping them instead of reinstalling it. Not a rollback: no
  rejection, no notice. A publish made from the new build's source installs
  normally, and so does a manifest whose delivered code the new build ships
  unchanged (an OTA fix folded into the store build): it stays active and
  its versions are never refused. The previous manifest is checked too, so
  neither slot's outgrown versions can come back, and a delivered version
  whose blob was lost when the build outgrew it is compared with the
  bundled code when an install brings it back (refused unless identical).
  Manifests installed by 0.2.1 or earlier are retired once if they
  override bundled modules with different code.
- Changing `config :mob_deliver` no longer aborts every `mix` run until
  `mix deps.compile mob_deliver --force` (MOB-357). Config is read at
  runtime; on a device it comes from the app config shipped inside the
  native build (mob ≥ 0.9.6). The trust settings (`trusted_publish_key`,
  `app`, `channel`, `app_version`) are read from that build config module
  itself, not the application environment, so code running in the app
  can't swap them with `Application.put_env/3`. On a device without that
  module nothing is trusted (the plugin reports itself not configured);
  off-device (host tests, dev) they come from the environment. This is
  defence in depth, not an in-session boundary: see
  `decisions/2026-10-02-delivered-code-threat-model.md`. A missing or
  malformed key stops the plugin at boot with a message saying what to
  fix, and leaves stored manifests alone.

### Added
- `MobDeliver.state/0` (MOB-358): the active manifest's id and
  `issued_at`, the last check's result and time, the update gate and the
  pending rollback notice, for an "app version" or diagnostics screen.
- `MobDeliver.rollback_notice/0`: the pending rollback notice, without
  consuming it.
- No public function raises when mob_deliver isn't running (host tests,
  early boot): `update_status/0` → `:ok`, `check/0`, `resolve/1`,
  `mark_stable/0` → `{:error, :not_running}`, the notice functions →
  `nil`; `open_store/0` returns `{:error, _}` instead of raising.
- `MobDeliver.check(details: true)` → `{:ok, outcome, %{restart_required:
  boolean}}`, and `restart_required` in `state/0` (MOB-355): true while the
  active manifest has new versions of modules this session already runs,
  which apply at the next launch (on mob that's every bundled module), so
  an app can offer "Restart to update". `check/0` keeps its return shape.

### Changed
- Delivered code can never replace the code that decides what's trusted:
  a manifest delivering `mob_app_config`, `MobDeliver.*`, `Mob.*`,
  `:mob_nif` or a module of the Elixir, `:crypto` or `:public_key`
  applications is refused (`{:error, {:protected_modules, keys}}`), not
  used by JIT refreshes, and never loaded from the store.
- `MobDeliver.Watchdog.install/5` takes options (`:preexisting`, `:base`)
  instead of a positional map (internal API).

---

## [0.2.1] - 2026-10-01

### Changed
- Release tarballs are re-signed with plugin-signature **envelope v2 with
  full coverage** (MOB-301 / MOB-287 / MOB-297): CI now signs with mob_dev
  0.7.5 (dev/test requirement widened to `~> 0.7.3`; mob locked at 0.9.7).
  mob_dev 0.7.0/0.7.1 hosts can't read v2 envelopes; mob_dev ≥ 0.7.2
  verifies them.

---

## [0.2.0] - 2026-09-30

### Removed
- The fallbacks for mob without router hooks: the `:stable_after` timer
  and config key (first idle is always the root screen's first frame) and
  the dynamic hook registration.

### Changed
- **Requires mob ~> 0.9.6** (and its mob_dev), which ships `config/*.exs`
  to the device and starts plugin OTP applications before their
  `on_start`. Without them the plugin failed its boot and
  `root_screen/2` crashed the app's `on_start`. On older mob the plugin now
  logs why and the app runs its bundled code.
- A rolled-back update poisons **the new code it brought that ran**, not
  its signed payload: the device records, for its native app version, the
  module → SHA pairs the update introduced relative to the release it
  replaced, *not already on the device before the install*, *and loaded by
  the failed launch* (recorded durably before each load), and refuses
  (`{:ok, :rejected}`) any later manifest that still ships all of them,
  whatever its `issued_at`, update window or other changes. So
  re-publishing the same source, or a release that changes only other
  screens (new screens the failed launch never opened, or ones the device
  fetched in earlier sessions), no longer crashes devices again; changing
  the broken module gets through. A launch that died before running
  anything the update brought refuses only that manifest. After a store
  update of the app the same content, even the unchanged manifest, gets a
  fresh probation, and a manifest whose rollback didn't finish before the
  store update boots on probation. Rejections recorded by 0.1.0 keep
  refusing their exact manifest on every version; the same modules
  re-published get one more probation launch there.
- A manifest with exactly the active (proven) manifest's modules, e.g. a
  re-publish that only sets or lifts the update window, is adopted at once
  without a probation launch, so it no longer defers the next update.
- A frame of the forced-update screen no longer proves the booted update
  (none of its screens ran), whether the launch booted into it or was reset
  to it before the app's first frame: proof is the first committed frame of
  an app screen, judged by the screen that actually rendered (mob's
  `:after_first_render` passes it and can be re-armed). Such a launch
  doesn't count as a failed one either; if the gate opens in that session,
  the launch counts again before the root mounts, so a crash there still
  rolls back.
- Installs also prefetch the delivered modules that code loaded on the
  device calls (a bundled screen calling a delivered helper, or a
  delivered module from the store calling a newly delivered one), so the
  probation launch doesn't download them while its first screen mounts.
- Timed update checks run only while the app is in the foreground
  (Android blocks a backgrounded app's network). The plugin's new
  `on_background`/`on_resume` lifecycle hooks pause them (cancelling the
  timer) and run an overdue check on return.
- A check deferred by an unproven install is retried with exponential
  backoff (5s, doubling, capped at `:poll_interval`) instead of every ~6s.
- Boot loads a delivered module only if every delivered module it calls
  is on the device too; otherwise both load on first use.
- Past the forced-update deadline, navigation **replaces the whole stack**
  with the update screen (`{:reset, screen}` hook verdict, mob 0.9.6), so
  back no longer returns to a user screen.
- A gate change found mid-session applies at once: a newly required gate
  switches to the update screen without waiting for the next navigation,
  and a lifted gate returns an app showing the update screen to the root
  it asked `root_screen/2` for, also right after a cold boot that started
  on the update screen. One process applies changes in order against the
  current gate, and retries while the router is busy.
- `MobDeliver.UpdateRequiredScreen` uses theme colour tokens (readable in
  dark and light themes) and, without `:store_url`, tells users to update
  from their store instead of showing no action at all.
- Update-check failures are logged at warning level.
- An unparseable `min_app_version` or app version is logged once when the
  manifest is recorded or reloaded, naming the offending side, instead of
  on every navigation.

### Added
- JIT miss refresh: once the first screen has rendered, navigating to (or
  `resolve/1` of) a module that is in neither the active manifest nor the
  binary asks the server for its newest manifest (single-flight, at most
  once per `:refresh_interval`, default 30s, errors included) and loads
  that screen's modules from it without installing it. Screens published
  after the device's last update no longer fail until the next poll.
  Unknown modules still reach the router's normal error; a refreshed
  manifest that puts the app past its deadline resets to the update
  screen. Before the first frame nothing uninstalled runs.
- `{:error, :not_configured}` from `check/0` (logged, naming the missing
  keys) when `:endpoint`, `:app` or `:channel` is unset.
- The Hex package includes `guides/` and `decisions/`, so README links work.

### Fixed
- `Req.request/1` raising (e.g. Mint's "default CA trust store not
  available" on Android without CA certs) is `{:error, {:transport, _}}`,
  not `{:crashed, _}`. README and operator manual show the exact
  `req_options` for Android TLS.
- `root_screen/2` never raises: if the gate can't be read it logs and
  returns the requested screen.
- Log lines: an install no longer claims everything "takes effect at the
  next launch", a rollback says whether it boots the previous manifest or
  bundled code, and a stored blob that can't be read at boot is logged.
- A navigation refused because its screen couldn't be delivered logs a
  `mob_deliver:` warning; a module missing from the last refreshed
  manifest logs how old that manifest is and when the next refresh is
  allowed.
- A rollback of an update whose modules match the release it replaced no
  longer takes that (proven) release down with it.

### Docs
- `resolve/1` blocks its caller for the whole fetch: documented, with a
  pattern for resolving off the screen process and showing a failure.
- Operator manual: config is evaluated on the build machine; Android TLS;
  background network limits and the exact silent-push shape (data-only,
  high-priority FCM via `mob_push`); any death before first idle rejects
  the content; fixing a rolled-back release means changing the broken
  module; `@compile {:no_warn_undefined, Mod}` for bundled code calling a
  delivered module (also in the README).
- ADR: the JIT-miss refresh design, suspect-set rejection, why deaths
  before first idle aren't told apart, gate changes mid-session, and
  `Mob.Device.app_version/0`.

## [0.1.0] - 2026-09-30

### Added
- Scaffold + scope ADR ([`decisions/2026-09-19-scope-and-wire-format.md`](decisions/2026-09-19-scope-and-wire-format.md))
  covering v1's in-scope set, out-of-scope future-work, wire format,
  slot-based rollback, forced-update-window UX, and the Phoenix-native
  server directory layout.
- `MobDeliver` moduledoc — surface preview.
- `priv/mob_plugin.exs` — plugin manifest (no NIFs; pure Elixir plugin).
- `MobDeliver.fetch_manifest/0` — `POST /manifest` against the configured
  endpoint, verified against the compile-time `:trusted_publish_key`
  (`MobDeliver.Client`, `MobDeliver.Manifest`). Hard-fails on a missing,
  malformed, or mismatched signature, and on a signed manifest for a
  different app or channel. The canonical signing payload is specified
  in the ADR.
- `MobDeliver.Store` — on-device content-addressed store: SHA-verified
  blobs, signed manifest bodies re-verified at boot (active → previous →
  bundled fallback), slots switched by one atomic, durable state-file
  write with compare-and-set. `MobDeliver.SingleFlight` collapses
  concurrent work per key.
- `MobDeliver.resolve/1` — JIT delivery of a module and the delivered
  modules it calls, from one pinned manifest, callees loaded before the
  target; single-flight per module and per blob.
- Slot watchdog + rollback (`MobDeliver.on_start/0`, `mark_stable/0`,
  `take_rollback_notice/0`): every install boots on probation; a boot
  that dies before first idle is rolled back on the next launch, the
  manifest is rejected for good, and the user gets a one-time notice.
  Delivered modules on the device load at boot before app code.
- `MobDeliver.check/0` and the poller: checks at boot, every
  `:poll_interval` (default 1h), and on a mob_wake silent push
  (`:mob_deliver_check`, `:on_push`). Prefetches new versions of modules
  the device already runs, then installs through the watchdog; one
  unproven install at a time. `resolve/1` waits for one check when
  nothing is installed yet and no bundled version exists.
- Forced-update window (`MobDeliver.update_status/0`, `root_screen/2`,
  `open_store/0`, `MobDeliver.UpdateRequiredScreen`): below
  `min_app_version` the app gets `{:recommended, _}` until
  `force_update_after`, then boots into the update screen and `resolve/1`
  refuses. Follows the newest verified manifest (replay-safe), configured
  via `:store_url` and the app's version — `:app_version` config, or
  `Mob.Device.app_version()` when mob has it.
- Blob cleanup at boot (`MobDeliver.Store.gc/1`): blobs referenced by
  neither the active nor the previous manifest, and temp files from
  interrupted writes, are deleted before update checks start.
- Router integration (`MobDeliver.Hooks`): on mob with `Mob.Router.Hooks`,
  every push/reset runs `resolve/1` first (JIT fetch; redirect to the
  update screen past the deadline, `:update_screen` configurable), and the
  root screen's first paint ends the update's probation. Older mob keeps
  the stability timer and app-side `resolve/1`.
- Guides: operator manual and store review.

### Related
- [`mob_deliver_server`](https://github.com/GenericJam/mob_deliver_server)
  0.1.0: reference publisher + Plug server.
- `mix mob.new --deliver` (mob_new): generates an app wired for
  mob_deliver with a `mobile/` expansion screen.
