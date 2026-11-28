## Unreleased
### Fixed
- **Every App Store Connect request now carries a timeout** (10 s connect,
  120 s read; `ASCClient(timeout=…)` overrides it). `requests` has no default
  timeout, so a stalled connection hung a release job until the CI runner's
  own limit.
- **The Bearer JWT is never sent to another origin.** An absolute URL — in
  practice a `links.next` cursor read from a response body — must share the
  client's scheme and host, otherwise the client raises instead of following
  it with credentials.

## 1.18.0 - 2026-10-10
### Added
- **In-app events** (`store.app_events`, family `app_event`). andp now drives
  the App Store cards that announce a season, a competition or a premiere.
  - It declares the badge, purpose, priority, purchase requirement, deep link
    (https or an app scheme), primary locale, territories (`all` = the app's
    territories) and schedule, plus the localized name, short and long
    description.
  - `repeat: {every_days, count, first}` unfolds recurring events (`{n}` is the
    occurrence number). Occurrences that have ended are left out.
  - Visuals: `app_events/<key>/<locale>/event_card/` and
    `event_details_page/`, placed through the App Asset Library on the event
    localization. A different file replaces the placed one.
  - `time_zone` makes the repeats keep their local hour across a DST change.
  - Apple's rules are checked offline before any request:
    - an event lasts 15 min to 31 days;
    - it is published at most 14 days before it starts;
    - per-territory starts fall within 48 h of each other;
    - at most 10 events overlap (more than 15 upcoming only warns);
    - texts are limited to 30 / 50 / 120 characters.
  - Events past their review are frozen: they are left as is with a note and
    never fail `store apply`. An occurrence that has started but was never
    created is left out.
- **`andp store submit-events <bundle> [--event KEY,…]`** and the MCP tool
  `store_submit_events` send the declared events to App Review without a
  version. They are gated by `policy.allow_submit` and never send an open
  draft that holds a version, an item they cannot read, or events not asked
  for. Submission items are read with an explicit `include` (fail-closed).

### Changed
- `AssetLibraryManager.placements` / `place` take the localization they act on
  (`parent`: version or in-app event). The default keeps the version.
- `AppStoreManager.submission_items` lists every item of a submission (versions,
  events…). `add_event_submission_item` adds an event.

### Observed API contracts
- OpenAPI 4.5.1 (2026-10-06):
  - `GET /v1/appEventLocalizations/{id}/placements` exists, and a placement
    takes the `appEventLocalization` relationship.
  - Placement ordering requests do not accept event localizations, which is
    harmless because an event holds one asset per type.

## 1.17.0 - 2026-10-09
### Added
- **Listing visuals go through the App Asset Library** (API 4.5.1, opened
  2026-10-05; isopen-io/andp#98). The library is the new home of the store
  visuals. The metadata folder now carries:
  - `screenshots/<GROUP>/`, `previews/<GROUP>/` and
    `imessage_screenshots/<GROUP>/`;
  - the creative assets `product_page_header/` and `search_results/`.

  A group is named by its placement group, its display class (`IPHONE_DUO`)
  or its legacy type (`APP_IPHONE_67` → `IPHONE_DYNAMIC_ISLAND_LARGE_PROFILE`).
  A file is uploaded once into the library (reserve, PUT, `uploaded: true`),
  placed in each version locale, and its group is ordered by file name.
  `publish`, `store plan` (family `media`: upload / place / reorder / remove)
  and `store apply` all use it. `store.media.prune` removes placements that
  are absent from the folder.
- **iPhone Duo**: exterior 1398×2034 and interior 2007×2853, portrait and
  landscape, and previews at 886×1920. These are Asset Library only: no legacy
  display type exists for them.
- **Every visual is checked before anything is sent.** The check covers the
  extension, the exact dimensions read from the file (PNG, JPEG, MP4/MOV
  `tkhd`/`mvhd`), the size, the video duration and the count per group. It
  uses the live `appAssetLibraryRefData` when credentials exist, and otherwise
  the 2026-10-09 snapshot (`andp/asc/asset_refdata.py`).
- **The legacy `appScreenshotSets` / `appPreviewSets` remain the fallback**
  when the Asset Library does not answer, for the groups they can express.
- **`readiness appstore` covers the new visuals.**
  - A locale counts as having screenshots if either the legacy sets or the
    Asset Library have them.
  - Missing iPhone Duo screenshots warn today and **block from 2027-04-01**.
  - A non-international App Review phone now blocks (Apple requires it since
    2026-08-19).
- **Korea age rating**: `koreaAgeRatingOverride` is refused without
  `gracRatingClassificationNumber`.

### Changed
- `publish` reads and validates the whole folder (texts and media) before its
  first write. The legacy media path is chosen explicitly, never assumed.

### Observed API contracts
- The library's files are listed at `/v1/appAssetLibraries/{id}/images` and
  `…/videos`. These paths come from the response links; the OpenAPI file
  omits them.
- A placement on a live version reports the state `ACTIVE`, which is not in
  the documented enum.

## 1.16.0 - 2026-10-09
### Added
- **The whole App Store listing is declared, planned and applied** — every
  field the App Store Connect API 4.5.1 exposes for defining an app and its
  submission (isopen-io/andp#97). `andp.yml` (`store:`) and the metadata folder
  now carry:
  - app attributes: content rights, primary locale, accessibility URL,
    subscription status URLs, streamlined purchasing;
  - categories and subcategories;
  - per language: name, subtitle, privacy policy URL, privacy choices URL,
    tvOS privacy text;
  - version attributes: copyright, release type, earliest release date,
    downloadable, review type, phased release;
  - App Review details: contact, demo account, notes, attachments;
  - Accessibility Nutrition Labels per device family, created then published;
  - the export-compliance declaration and its document;
  - the custom EULA.

  One registry (`andp/listing_spec.py`) declares each field once: its API
  attribute, the accepted keys (snake_case, deliver names, API camelCase), its
  kind, Apple's limit and whether App Review requires it.
- **`andp store plan <bundle> [--version V] [--metadata DIR]`** (MCP
  `store_plan`, read-only). It prints the exact diff, one line per field
  (current → desired, create / update / delete / upload, 🔒 when the record is
  locked), and Apple's computed age rating per territory. It masks the review
  contact and the demo account, and ends with "nothing was written". Without
  credentials it still validates everything offline.
- **`andp store apply` writes the listing** after price, territories and age
  rating. It applies the same diff family by family: a failing family does not
  stop the others, and a listing with validation errors is refused whole. It
  takes `--version` and `--metadata` (MCP `store_apply` too). A configuration
  without the new sections behaves exactly as before.
- **Secrets stay out of the repository.** Any key takes an `_env` suffix (an
  environment variable, or a line of `store.env_file`) and text keys a `_file`
  suffix.
- **`readiness appstore` / `precheck` block on what App Review requires.** The
  required fields are:
  - content rights and primary category;
  - the app name and privacy policy URL in every language of the version;
  - the copyright, and the date of a scheduled release;
  - the App Review contact and the demo account;
  - every unanswered age-rating question, each one named;
  - Apple's length limits.
- **Age rating follows the 2025-2026 questionnaire.** New: `socialMedia`,
  `socialMediaAgeRestricted` (asked only with social media),
  `ageRatingOverrideV2` (9+/13+/16+/18+), `developerAgeRatingInfoUrl` (URL
  validated), `gracRatingClassificationNumber`, and the Korean `ALL` /
  `TWELVE_PLUS`.
  Warned and still accepted: `ageRatingOverride` (deprecated), and
  `INFREQUENT_OR_MILD` / `FREQUENT_OR_INTENSE` (deprecated since API 4.1 —
  use `INFREQUENT` / `FREQUENT`).
  `seventeenPlus`, removed in API 4.0, is ignored instead of being sent.
- `Documentation/AppStoreFields.md` is the sourced reference of every field:
  meaning, values, scope, required or not. It also lists what the API does
  **not** expose (App Privacy, EU trader status, regulated medical device…).
- `andp --version`.

### Fixed
- **The current price was never read.** `/v1/apps/{id}/appPriceSchedule/
  manualPrices` answers 404 ("is not a valid URL", observed 2026-10-09). Prices
  are read on `/v1/appPriceSchedules/{id}/manualPrices`, through each price's
  own `territory`, and an ended price is no longer current.
- **A deliver-style folder lost its release notes and URLs.** `publish` read
  only the camelCase names, so `release_notes.txt`, `promotional_text.txt`,
  `support_url.txt` and `marketing_url.txt` were dropped silently. It now reads
  both layouts, and refuses a text over Apple's limit before sending it.
- **Spanish and Portuguese texts were flagged as placeholders.** "todo"
  ("todo el mundo", "todo dia") matched; only the upper-case markers
  TODO / FIXME / TBD / XXX count now.
- Encryption declarations are read through `filter[app]`:
  `/v1/apps/{id}/appEncryptionDeclarations` answers 404 (observed).
- Keywords are limited to 100 **characters**. The Help page says bytes, but
  the API accepts 101-byte German and 129-byte Arabic keywords (observed live);
  the observed contract wins.

## 1.15.0 - 2026-07-31
### Added
- **`version set` propagates the marketing version into the repository.** It
  used to reconcile App Store Connect only, leaving the repo behind — and the
  drift stayed silent until the upload was rejected (lived 2026-07-31 on
  me.meeshy.app: ASC moved to 1.0.1 while `apps/ios/project.yml` stayed at
  1.0.0, so every local build produced a mismatched
  `CFBundleShortVersionString`). New module `andp/versionfiles.py` rewrites
  `project.yml`/`project.yaml` (XcodeGen), `project.pbxproj` and `Info.plist`.
  `--no-sync-files` opts out (CI, where the worktree must stay untouched).
  Three invariants: only the marketing version is touched
  (`CURRENT_PROJECT_VERSION`/`CFBundleVersion` keep their own cycle); a build
  setting reference such as `<string>$(MARKETING_VERSION)</string>` is never
  replaced by a literal; YAML values are always requoted, since unquoted `1.10`
  parses as the float `1.1`. The repo is synced even when ASC needs no change —
  a no-op on ASC does not mean the repo agrees — but never when ASC refuses.
  Two defects surfaced only by running it against a real repository: the scan
  descended into `.claude/worktrees/<branch>/` (another session's working copy,
  which it would have overwritten), and `rglob` walked into an 8.7 GB build
  directory before filtering, taking over 2 minutes — now `os.walk` with
  in-place pruning, 0.8 s on the same repo.

### Fixed
- **Territory reads asked for the wrong shape.** Without `?include=territory`
  the API returns each `territoryAvailability` with `type`/`id`/`attributes`/
  `links` only — no `relationships` block — so `AvailabilityManager` never
  recovered a territory id and every read yielded an empty set. An app live in
  174 territories reported zero, and `precheck` warned "App is available in
  zero territories". The defect escaped the tests because the `_ta()` helper
  always fabricated a `relationships` block the real API does not send.
  No delisting risk: `configure_availability` computes its target from the
  arguments, never from the snapshot.

## Unreleased
### Added
- **`andp version list` / `andp version set … [--platform P]`** (+ MCP tools
  `version_list`/`version_set`). ASC keeps one version record per platform and
  nothing synchronises their strings — an iOS `1.0.0` coexisted silently with
  a hand-created macOS `1.0` (lived 2026-07-31, fixed at the raw API). `list`
  makes the drift visible (platform, string, state, editability); `set`
  reconciles one platform: renames the editable record, creates one when
  absent, refuses a locked one (`version_not_editable`) and never mutates
  blindly; unknown platforms are refused before any network call
  (`unknown_platform`). Until now the whole tool was implicitly iOS-only —
  the `platform` parameter existed in the ASC layer but no caller passed it.
- **The MCP surface now defines the whole pipeline** — agent-first, end to
  end: `targets`, `build`, `test`, `run`, `build_number`, `config` (read-only
  report), `publish`, `readiness_testflight`, `readiness_appstore` and
  `release_reset` join the existing tools (25 total). ASC-facing tools drive
  the service layer directly; local Xcode tools reuse the CLI in `--json`
  mode; `run` never streams logs (it would block the stdio server). The one
  deliberate absence stands: `release_approve` — an approval gate an agent can
  open by itself is not a gate. Bypasses stay CLI-only (`--no-precheck`,
  `--replace-in-review`, `unlock -y`, `config migrate`).
- **`policy.allow_stale_unlock`** — standing, auditable consent (andp.yml)
  for cancelling a >1 h review submission over MCP, the unlock counterpart of
  `allow_submit`. Default false: without it, MCP `unlock` returns the typed
  refusal `stale_submission_unconfirmed` for a human to decide.
- **`andp unlock <bundle_id> <version>`** — withdraw the pending review
  submission so a `WAITING_FOR_REVIEW`/`IN_REVIEW` version becomes editable
  (screenshots, metadata, build), then resubmit with `submit`. Motivated by a
  live delivery (2026-07-31): enriching a fiche mid-review answers
  `409 STATE_ERROR` on every asset write until the submission is cancelled.
  The command prints when the submission was sent — a precise UTC stamp plus
  age — and switches to an alert line (`⚠️`) past one hour, when cancelling
  starts costing a queue position worth keeping. Cancellation being
  asynchronous (`CANCELING`), it polls until the version reads as editable;
  a still-locked version after the timeout returns the retryable
  `unlock_timeout`. Already-editable versions are a no-op.
  A submission older than an hour needs **explicit consent before anything is
  cancelled** — the review may already be underway and the queue position was
  probably worth keeping: `-y`/`--yes` consents up front, a real terminal gets
  a `[y/N]` prompt (default No), and non-interactive surfaces (`--json`,
  piped stdin) get the typed refusal `stale_submission_unconfirmed` with
  `submitted_at`/`age_seconds` in context — never a hang. Fresh submissions
  never ask.
  Agent-first parity: `unlock` is also an **MCP tool** (library-first,
  destructive+idempotent annotations, `structuredContent`) — but WITHOUT the
  consent bypass, same doctrine as `--replace-in-review`: over MCP a stale
  submission always returns the typed refusal; `-y` stays in a shell where
  the host prompts on the command.

### Fixed
- The test suite is now hermetic on a workstation with real credentials in
  `~/.andp/secrets.yml`: the resolution cascade made every "DRY-RUN" test on
  such a machine perform real App Store Connect calls (and fail). An autouse
  fixture isolates `HOME`; CI, which has no global config, is unchanged.
- `--scheme` is now honoured when auto-detecting a target: a multi-scheme
  project with no `targets:` block raised `ambiguous_scheme` even when the
  caller had named the scheme explicitly. That broke exactly the callers
  `./build.sh SCHEME CONFIG SDK` exists for. The refusal still stands when no
  scheme is named. (Thanks @google-labs-jules.)

### Documentation — every feature, the why and the how
- Four new pages fill what had no home: **`Documentation/Release.md`** (the
  release machine: every state, its guarantees, the state-file anatomy, the
  recovery table, `--replace-in-review`), **`Documentation/Validation.md`** (the
  four gates — credentials, package, metadata, CI — each with what it explicitly
  *cannot* catch), **`Documentation/CLI.md`** (every command, flag and exit code
  in one place, including what is deliberately absent from the MCP surface), and
  **`Documentation/README.md`** (an index with reading paths).
- The README gains a real Quickstart — install → credentials → prove it →
  build → ship — and a **"why not just let the agent do it by hand?"** section
  costed from the 2026-07-28 delivery that motivated the two features above:
  ~70 agent turns and 4 h by hand versus ~8 turns and ~12 min, with the honest
  conclusion that the token saving is ~5 % of the benefit and the four hours are
  the rest.
- Corrected drift the docs had accumulated: `Agents.md` was missing `precheck`
  and the four `store_*` tools from the MCP surface, showed a stale ship
  diagram, and still claimed App Store metadata was "not prechecked";
  `ASC-API.md` listed pricing and availability as *à venir* when both ship, and
  counted 80 tests when there are 616; `AgentGuide.md` lacked `bundle_invalid`,
  `review_canceling` and half the error taxonomy.
- Rewrote the pages that still described the pre-Python era: `Troubleshooting.md`
  (now symptom → cause → fix across config, build, upload, the machine and CI),
  `Developer.md` (the layering rule, the release-machine invariants, how to add
  a command or an error code), `Operations.md` (credential injection, the
  runtime namespace, what is safe to delete, monitoring), `Security.md` (secret
  handling plus an honest threat model of the approval gate), `Migration.md`
  (mapped to the actual CLI, and explicit about what you *lose* leaving
  Fastlane), `Governance.md` and `Architecture/Diagrams.md`.
- Root `AGENT_GUIDE.md` no longer contradicts the repository it describes.

### Bundle validation before the upload
- `release start` now reads the embedded app extensions out of the .ipa and
  refuses (`bundle_invalid`) a package App Store Connect would accept and then
  drop during processing. That rejection is asynchronous and near-silent — the
  upload reports success, no build ever appears, and only an email says why.
  Caught: an `NSExtensionActivationRule` declared directly under `NSExtension`
  instead of inside `NSExtensionAttributes`, and a missing `NSExtensionAttributes`
  on an extension point that requires one. Verified against the two real IPAs of
  a delivery that hit this: the rejected build is refused, the accepted one
  passes. Pure Python (`zipfile` + `plistlib`) — no altool, no Transporter.

### Replacing the build of a version already in review
- `release start --ship --replace-in-review` withdraws the version's pending
  review submission, waits for the version to fall back to an editable state,
  re-attaches the build and resubmits. Until now a version in
  `WAITING_FOR_REVIEW` was a dead end: the machine reported `done` and there was
  no way to say "that submission is stale, this build supersedes it" — the exact
  situation after a packaging rejection. Off by default, because it forfeits the
  slot in Apple's review queue.
- `find_in_review_submission` and `cancel_review_submission` join
  `AppStoreManager`. The former fills a real gap: `find_open_review_submission`
  only matches the `READY_FOR_REVIEW` draft, so a submission actually sent to
  Apple was invisible to every lookup.
- New `review_canceling` state: cancellation is not instant (ASC answers
  `CANCELING` first), so the machine polls instead of acting on a still-locked
  version. `submission_not_found` refuses to guess when the version claims to be
  in review but no submission is pending.

### `.andp/` configuration namespace
- **BREAKING** — credentials are now read from `.andp/secrets.yml` (project),
  `~/.andp/secrets.yml` (global) or `$ANDP_CONFIG_DIR/secrets.yml`, first match
  wins, with `secrets.example.yml` still the last-resort DRY-RUN template.
  `./secrets.yml` is no longer loaded: run `andp config migrate` to move it.
- **BREAKING** — build artefacts, metrics and governance reports moved under
  `.andp/` (`.andp/build/`, `.andp/metrics/`, `.andp/artifacts/`), joining the
  release state already stored in `.andp/state/`. `andp.yml` stays at the
  project root: it is declarative, versioned configuration.
- New `andp config` — `path secrets|policy`, `dir`, `migrate`, plus a diagnostic
  reporting which file was resolved and from where. It needs no credentials, so
  it can diagnose a configuration that is missing or misplaced.

### Typed configuration errors
- `config_misplaced`, `config_not_found` and `account_not_found` join the
  `AndpError` taxonomy, each carrying `retryable` and `remediation`. The first
  two also carry a `context` block listing every inspected path.
- `ConfigError` is now a subclass of `AndpError`, so a single `except AndpError`
  covers configuration failures. `andp/core/errors.py` moved to `andp/errors.py`
  — cross-cutting vocabulary, not core logic.
- Fixed: in `--json` mode a configuration error printed a bare `Error: ...` line
  on stdout, so `json.loads()` raised and an agent lost the code, `retryable`
  and remediation. The envelope is now always valid JSON; human-readable
  messages go to stderr.
- Fixed: `sign.sh` read the secrets through a Python condition that was a string
  concatenation, hence always true — its fallback was unreachable. It now
  resolves the path through `andp config path secrets`.

## 1.14.1 - 2026-07-22
### build-number strategy renamed to `max-build`
- The ASC-aware build-number strategy is now `--strategy max-build` (was named
  after another tool). No ANDP command, strategy, or error message references an
  external tool by name. `andp build-number me.app --strategy max-build --floor N`.

## 1.14.0 - 2026-07-22
### ANDP-native build number: `andp build-number`
- New command computes the next iOS build number (CFBundleVersion) so a pipeline
  no longer needs an external tool just for it. Three strategies:
  - **max-build** `max(--floor, latest ASC build) + 1` — monotonic, needs creds;
    new `BuildsManager.latest_build_number` does a full-pagination NUMERIC global
    max (defeats the API's lexicographic sort where "9" > "1000")
  - **timestamp** `utcnow().strftime` (default `%Y%m%d%H%M`) — monotonic, no creds
  - **commit** `int(git short sha, 16)` (`--sha`/`$GITHUB_SHA`, `--digits`) —
    unique/traceable but NOT monotonic (`monotonic:false` + a stderr warning)
- Prints ONLY the number on stdout (banner/warnings → stderr) so it drops into
  `agvtool new-version -all "$(andp build-number me.app --strategy max-build --floor 1254)"`;
  `--json` gives the full envelope. `timestamp`/`commit` need zero credentials —
  `main()` no longer fails at account-load for `build-number` in a bare repo
- Library-first (`service.build_number`, pure `andp/buildnum.py`); MCP-safe
  (coerces floor/digits — never raises); dotted-version apps get a warning so a
  wrong low number is never claimed monotonic silently
- Design-reviewed AND code-reviewed before commit (2 design blockers: stdout
  purity, true-global-max; 2 code should-fixes: never-raise envelope, dotted-skip
  honesty; + a pre-existing `andp --json` crash fixed). 373 tests

## 1.13.1 - 2026-07-21
### GitHub Marketplace readiness
- Shorten the root Action's `description` to 115 chars (GitHub Marketplace
  requires < 125); no behavior change
- README pins every Action/reusable-workflow snippet to `@v1` (the stable major
  tag) instead of `@main`, and points to the unified `ios-publish-readiness@v1`

## 1.13.0 - 2026-07-21
### Publish-readiness GitHub Actions (the CI entry point)
- Two Actions gate every PR/push: **testflight-readiness** (can the app go to
  TestFlight cleanly? — credentials authenticate + app record exists, over
  `verify`) and **appstore-readiness** (can this version be submitted cleanly? —
  version editable + build attached + description + >=1 screenshot, over
  `precheck`). Read-only; no build, no upload, no ASC mutation
- **Tri-state verdict** so a gate never lies: ✅ ready / ❌ not_ready / ⚪
  unverified (no/placeholder creds, config error, or a transient 429/5xx/network
  error). A fork PR with no secrets reports ⚪ and skips green (`ready=unknown`),
  never a false ✅; `require-credentials: true` fails instead
- Each gate publishes a readable **job-summary report**, sets step outputs
  (`ready`/`status`/`reason`/`credentials-ready`/`blockers`/`warnings`, written
  heredoc-safe to `$GITHUB_OUTPUT`), and emits `::error::/::warning::` annotations
- Reusable workflow `publish-readiness.yml` runs both as separate jobs (a red
  TestFlight gate still lets the App Store gate report); App Store job auto-skips
  without a `version`
- Library-first: verify logic extracted into `service.verify_checks`/`verify`
  (the CLI `verify` now delegates to it — same output, pinned by the existing
  tests); new pure `andp/readiness.py` normalizer/renderer; `service.readiness_*`;
  CLI `andp readiness <testflight|appstore> …` (exit 0/1/3/2, `--soft`,
  `--allow-unverified`)
- Fixed a latent crash: any `--json` command with empty/placeholder credentials
  (e.g. a fork PR with unset secrets) no longer builds managers and raises —
  `main()` now runs DRY-RUN with `managers=None` in JSON mode too
- Design-reviewed AND code-reviewed before commit (1 blocker fixed:
  network-error on the TestFlight gate now yields a retryable `unverified`
  instead of an uncaught crash; 1 consistency fix + nits). 274 tests

## 1.12.0 - 2026-07-21
### deliver parity: pricing / territories / age rating (agent-native)
- **Pricing** via the modern `appPriceSchedules`/`appPricePoints` model (the
  deprecated tier system is gone): set an exact base-territory price or make the
  app free. Idempotent (skips when already set; recognises a live price whether
  its startDate is null or past), full-replace semantics documented
- **Territory availability** via `appAvailabilities` v2 — which deliver does NOT
  support, so this *exceeds* parity: set a territory list or `all`, preserves
  `availableInNewTerritories`, refuses an empty set (delist guard), reads paginate
- **Age rating** via the 2025-overhauled `ageRatingDeclaration`: full field
  taxonomy (content descriptors + booleans + overrides incl. the 2025 additions),
  reads/writes the EDITABLE appInfo, PATCHes only the differing fields; unknown
  keys error, unknown enum values pass through with a warning (forward-compat)
- Declarative single source in `andp.yml` `store:`; one `configure_store` verb
  applies every block (best-effort, each block idempotent so a re-run heals)
- Surfaces: CLI `andp store <pricing|availability|age-rating|apply>`, 4 MCP tools
  (`store_configure_pricing/availability`, `store_set_age_rating`, `store_apply`;
  availability annotated destructive), all library-first via the service layer
- Precheck gains advisory store checks (no price / zero territories / unset age
  rating), best-effort so they never brick the hard checks
- Design-reviewed AND code-reviewed before commit (3 blockers/should-fixes found
  and fixed: past-start-date idempotency, non-dict config leak, malformed-yaml
  leak). 298 tests

## 1.11.1 - 2026-07-21
### v1.3 hardening (pre-release code review)
- BUG 1 (major): a non-retryable API error DURING the precheck reads no longer
  makes the release terminal (which would force a re-upload); prechecked is now
  never terminal — retryable errors re-raise, non-retryable become a fixable
  report and the release stays recoverable
- BUG 2: get_version/get_version_build tolerate an empty (204) body
- BUG 6: passing precheck now surfaces its warnings in the --ship view too
- Added coverage: non-retryable/retryable precheck errors, recovery after fix,
  report overwrite, screenshot count summed across sets, empty-body GET. 234 tests

## 1.11.0 - 2026-07-21
### v1.3: precheck (validate before submitting)
- Read-only pre-submission validator (deliver-precheck parity): version editable,
  build attached, description present, >=1 screenshot (counts appScreenshots, not
  sets), plus warnings (whatsNew/keywords/supportUrl empty, cross-platform
  mentions, placeholder text). ok:true is not a guarantee of acceptance
- Wired into --ship as a non-terminal `prechecked` waiting state BEFORE the gate:
  errors keep the release recoverable (fix metadata, poll again) instead of
  bricking it; `--no-precheck` skips it
- find_version is GET-only (standalone precheck never creates a version)
- `andp precheck <bundle> <version>` + MCP `precheck` tool (readOnly);
  needs_precheck_fix surfaced in the agent view. Design-reviewed. 228 tests

## 1.10.2 - 2026-07-21
### v1.2 loose ends closed (review coverage gaps)
- Permanent 4xx on a CDN asset PUT is now non-retryable (upload_rejected) instead
  of being labelled retryable; 5xx stays retryable
- An empty locale dir is skipped (no phantom localization / no-op PATCH)
- Added coverage: preview skip idempotency, multi-locale, hidden/tooling dirs,
  multi-chunk transfer MD5, existing_filenames pagination, resume of
  metadata_pending. 210 tests

## 1.10.1 - 2026-07-21
### v1.2 hardening (pre-release code review)
- BUG 1 (critical): per-FILE idempotency for screenshots/previews (a partial set
  no longer drops the missing media on retry, which previously shipped silently)
- BUG 2: service.publish always returns a dict (wraps ASCAPIError/network errors)
- i18n: text read as UTF-8; an empty .txt no longer overwrites the field with ""
- machine passes the pinned version_id (no re-resolve); standalone publish checks
  version editability; metadata_pushed state renamed metadata_pending
- hidden/tooling dirs skipped; shared byte-transfer helper. 201 tests

## 1.10.0 - 2026-07-21
### v1.2: release notes, screenshots & preview videos
- New: preview VIDEO upload (appPreviewSets/appPreviews) alongside screenshots
- Folder-convention publisher (deliver-style): release notes per locale +
  screenshots + previews per device, idempotent (skips populated media sets)
- `andp publish <bundle> <version> <dir>` standalone command
- `release start --ship --metadata <dir>`: pushes notes + media as a resumable
  machine step BEFORE the approval gate (also via MCP release_start metadata_dir)
- Documentation/Metadata.md: the folder convention. 197 tests.

## 1.9.1 - 2026-07-21
### v1.1 hardening (pre-release code review)
- BUG 1: write-ahead submission_id + strong-consistent resume by id — the App
  Store path can no longer create a second review submission on retry
- BUG 2: the submit gate reads allow_submit LIVE from andp.yml, so revoking it
  stops in-flight releases (was frozen at start)
- BUG 3: approval is bound to the plan (approved_ts + plan_hash; plan_changed if
  the pinned build/version moved after approval)
- BUG 4: blocking `release <ipa> --ship` is rejected (points to `release start
  --ship`) instead of silently ignoring the flag
- BUG 5/6/7: needs_approval + next_action surface in the agent view; absent/
  unknown version state rejected defensively; approve() normalizes old state
- 187 tests

## 1.9.0 - 2026-07-21
### v1.1: App Store distribution path (--ship)
- The release machine now ships to App Store review, not just TestFlight:
  version -> attach build -> compliance -> awaiting_approval -> submitted -> done
- Approval gate: `release poll` stops at awaiting_approval (needs_approval) and
  never crosses it; opened by `policy.allow_submit` (andp.yml) or the out-of-band
  `release approve <id>` — keeps the destructive submit explicit and auditable
- Correctness (design-reviewed): version editability via appVersionState with
  appStoreState fallback (READY_FOR_REVIEW accepted); idempotent 3-branch
  submission recovery with review_submission_conflict escalation; export
  compliance from andp.yml or the IPA Info.plist (compliance_undeclared else)
- CLI `release start --ship` / `release approve`; MCP release_start `ship` arg
  (no approve tool — approval is a human action); andp/policy.py
- Forward-compatible state loading (older state files gain new fields as
  defaults). 179 tests.

## 1.8.0 - 2026-07-21
### Agentic core: resumable, library-first, hardened
- New `andp/core`: typed error taxonomy (code/retryable/remediation), crash-safe
  state store (atomic writes + locking), and a resumable release **state machine**
- Releases are now stateful resources: `andp release start|poll|status|list|reset`
  advance a single persisted, non-blocking step at a time — crash-safe (write-ahead
  reserve, pinned build id), with retry_after on processing and typed failures
- `andp/service.py`: library layer both CLI and MCP call — MCP is now truly
  library-first (release tools drive the machine directly, not captured stdout)
- MCP v2: protocol 2025-03-26, honest tool annotations
  (readOnly/destructive/idempotent), structuredContent, submit policy-gated
- Fixed a real bug: `submit` now attaches a VALID build before review submission
- Pre-release code review found and fixed 7 blockers (no upload brick, typed
  transport/fs errors, MCP DoS-resilience, resume without the IPA, terminal
  reset, dropped an unverified API filter, reload-under-lock) — TDD
- Design + review logs: Documentation/Design/agentic-core.md; agent guide:
  Documentation/Agents.md. 164 tests.

## 1.7.0 - 2026-07-20
### H3: agent-native publishing
- `--json` on every command: structured envelopes (checks, stages, app/build ids) an agent can reason about — no prose parsing
- `andp release <ipa> [--group G]`: one-shot IPA -> upload -> wait for Apple processing -> TestFlight group link, with per-stage results
- MCP server (`python3 -m andp.mcp`): verify/upload/release/status/testflight_add/submit as native agent tools (JSON-RPC over stdio)
- Policy guardrails (`andp.yml`): App Review submission refused for agents unless `policy.allow_submit: true`
- Audit trail: `ANDP_AUDIT_LOG` appends every API mutation (POST/PATCH/DELETE) as JSONL
- `Documentation/Agents.md`: the agent-native publishing guide
- 98 tests (18 new), verify --json validated against the live API

## 1.6.0 - 2026-07-20
### H2: public readiness
- License: Apache-2.0; CONTRIBUTING.md (TDD + observed-contract rules); SECURITY.md (credentials handling policy, private reporting)
- GitHub Action `isopen-io/andp` (action.yml): App Store Connect publish preflight as a PR gate — script validated end-to-end against the live API
- Articles: the observed Build Upload API contract (three undocumented requirements with verbatim errors) and the Capacitor-without-Appflow migration guide
- Full-history secret scan: no real key, issuer or secrets.yml ever committed; test fixtures use placeholder ids and an annotated inert PEM fragment
- README: CI badge, license badge, Action snippet, articles section

## 1.5.0 - 2026-07-20
### ANDP is the product (H1: package extraction)
- Repository restructured: the tool is the product, Meeshy is a sample app moved to `examples/meeshy/` (all pipeline scripts now target `$ANDP_APP_DIR`, default `examples/meeshy`)
- `andp` Python package extracted from `infrastructure/asc` (`andp.asc.*`, relative imports); `pip install -e .` provides the `andp` CLI, `python3 -m andp` works without install
- Tests moved to `tests/` with package imports (80 passing); wrappers `asc-manager.sh`/`metadata-manager.sh` call the package
- Reusable GitHub workflow `.github/workflows/andp-release.yml` (`workflow_call`: scheme, app-dir, andp-ref, upload) — consumable by any app repo; `pipeline.yml` dogfoods it
- README rewritten around the product positioning; docs updated to the new layout
- Proven live on an external Capacitor app (Rekonect): verify preflight, API-created distribution profile, real Build Upload, build VALID on App Store Connect

## 1.4.0 - 2026-07-20
### Iteration 11 Consolidation
- Merged Iteration 11 enterprise hardening (#58): governance report, SBOM generator, telemetry collector, asset validator, AI quality layer (dead code, nesting heuristics, design compliance score)
- Merged Iteration 9 platform expansion (#47): MeeshyTV (tvOS) and MeeshyWatch (watchOS) app targets, multi-window detection in ai-analyzer
- Merged YAML LibYAML CSafeLoader optimization with SafeLoader fallback (#72)
- Merged dashboard generation optimization: single Python process, quoted heredoc, per-section error handling (#68)
- Merged ContentView UX refactor: semantic Labels, extracted performLogout() with success haptics, combined accessibility elements (#56), logoutButton accessibility identifier (#42)
- Cherry-picked tooling fixes (#20): RTL detection in localization-validator, VERSION/BUILD_NUMBER restore in infrastructure tests, iPad orientation check, Localization Governance report section
- Aligned all four CI definitions (GitHub Actions, Jenkins, Azure, GitLab): governance audit + dashboard + artifacts everywhere, validation + infrastructure tests everywhere
- Closed 36 superseded bot-generated PRs after content-level dedup; pruned all merged branches

## 1.3.3 - 2026-06-30
### Initial Release
- 0f55f3d chore: ensure accessibility-validator.py is removed after UX merges
- 301264a 🎨 Palette: Enhance Login UX with feedback and accessibility
- e5f69c6 🎨 Palette: Enhance Accessibility and UX of Main Landing Screen
- 7fc2242 chore: remove redundant accessibility-validator.py again after cherry-pick
- ffe8d37 ⚡ Bolt: I have optimized the security audit and resolved the CI infrastructure blockers.
- b634316 chore: cleanup before merge
- 79baccb ⚡ Bolt: Unified single-pass static analysis
- 7507c2c ⚡ Bolt: Unified single-pass static analysis
- 4d9f632 Merge pull request #12 from isopen-io/sama-iteration-6-modular-governance-9800560955657982166

## 1.3.0 - 2026-06-24
- Implemented Governance & Security Platform (Iteration 3)
- Added Localization, Accessibility, and Security validators
- Added Version, Artifact, and Release management scripts
- Added Infrastructure integration tests
