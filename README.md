<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"  srcset="design/github/readme-banner-dark-1400x400.png">
    <source media="(prefers-color-scheme: light)" srcset="design/github/readme-banner-light-1400x400.png">
    <img alt="Helios" src="design/github/readme-banner-dark-1400x400.png" width="680">
  </picture>
</p>

<h1 align="center">Helios</h1>

<p align="center"><b>A local-only personal health system that reads every wearable through Apple Health and knows which device to believe.</b></p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-macOS%20%C2%B7%20iOS-4D4323?style=flat-square">
  <img alt="Status" src="https://img.shields.io/badge/status-v2.0.1-4D4323?style=flat-square">
  <img alt="CI" src="https://github.com/ShashankKarpal/helios/actions/workflows/ci.yml/badge.svg">
  <img alt="Local only" src="https://img.shields.io/badge/local-only-4D4323?style=flat-square">
  <img alt="Stack" src="https://img.shields.io/badge/built%20with-Python%20%C2%B7%20React%20%C2%B7%20Swift-1A1917?style=flat-square">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-1A1917?style=flat-square"></a>
</p>

## What it does

- Ingests every metric from every wearable continuously, through Apple Health.
- Arbitrates one source of truth per metric instead of averaging devices together.
- Compares each marker to your own rolling baseline, never to population norms.
- Computes every number deterministically, then lets a local model narrate it.
- Finds correlations, lag effects, drift, and cutoffs in your own history.
- Raises an alert when a wearable stream dies silently.
- Keeps all of it on your Mac and your iPhone, plus a second Mac of your own if you turn on the relay or the off-Mac backup.

## Features

### Ingestion

- **Helios Bridge: continuous HealthKit ingestion.** A SwiftUI iPhone app watches every Health type with observer queries and background delivery, streaming anchored deltas to the Mac over TLS on your own Tailscale tailnet. Each record keeps its own identity, metadata and device; workouts arrive with their statistics, events and routes, ECGs with their voltages.
- **Anchored delivery.** Anchors advance only after the Mac acknowledges a batch, so nothing is lost.
- **One-time full-history backfill.** Pages the entire HealthKit history in resumable chunks, round-robin across types so one dense stream never starves the others.
- **Durable outbox.** One file per page on the phone; a page leaves only when the Mac acknowledges it, refuses it (kept on the phone), or its stream has moved past it, so the Mac being away loses nothing.
- **Overnight relay (optional).** An always-on second Mac can hold the Bridge's batches while the main Mac sleeps. The main Mac pulls and replays them every few minutes and deletes the held copy only after it acknowledges each batch; a batch it refuses is set aside for review instead of blocking the rest. The receiver listens on its Mac's Tailscale address only and checks every body's length before reading it.
- **Apple Health export history.** A one-off importer reads a full Apple Health export: workouts with their statistics, events and routes, activity rings, ECGs and every other record, kept verbatim. Running it again on the same export writes nothing.
- **Content-addressed dedupe.** Bridge and XML-export imports converge instead of doubling.

### Trust and provenance

- **One source of truth per metric.** Top device present wins; the rest are kept as labeled corroboration, never averaged.
- **Provenance and confidence on every number.** Source device plus an A to D grade from source rank, freshness, coverage, and cross-device agreement.
- **Policy is data, not code.** Device priority per metric lives in `config/metric_policy.yaml`, generic in the repository; your own lineup is a small overlay in `~/Helios` that is merged at startup, so a different device lineup means editing one YAML file that never enters the public tree.
- **Trust flags for weak metrics.** VO2 Max, calorie estimates, and BIA body fat are trend-only; SpO2 is screening-only; single-night sleep stages are directional.

### Signals and analysis

- **Per-marker signals against personal baselines.** Rolling median with a MAD band over 30, 60, and 90 day windows, never a composite score.
- **Sleep analysis, not sleep numbers.** Each device's night is built from its stage rows and filed on the date it ends: asleep versus in-bed, efficiency, stage architecture, fell-asleep and woke times, week-over-week.
- **Insights engine with honest statistics.** Spearman correlations, lag-1 effects, weekend rhythms, four-week Theil-Sen drift, caffeine and alcohol cutoff finding, all corrected together with Benjamini-Hochberg FDR. Computed on the Mac and served by the daemon's API (`/api/insights`); the app has no Insights screen.
- **Context-aware signals.** Travel, hot-season months, and late nights annotate signals instead of false-alarming.
- **Sync watchdog.** Every source is checked against its expected cadence, and a dead stream raises an alert with the exact fix; the System tab lists what needs attention. A lapsed corroboration device is listed as informational rather than lost in silence; other local apps' event logs can be watched (and ingested) as informational feeds.

### AI layer

- **The model narrates, never computes.** Every number is calculated deterministically first, and a validator blocks invented figures and any diagnosis or dosing language.
- **No in-app chat.** Claude with the Helios MCP is the chat. The app has no chat screen, and the daemon's chat route is off by default: `POST /api/chat` answers 404 unless `[chat] enabled = true`.
- **Quick-log by voice.** "Hey Siri, Log to Helios... double espresso at 4pm" stores a structured event in one shot through an Apple Shortcut (`shortcuts/LOG-TO-HELIOS.md`); stated times are clock arithmetic, not model guesses, "undo" removes the last capture, and a repeat within two minutes never doubles. The Today screen has one-tap chips for the common ones.
- **Deterministic fallback.** If the model is down, templates render everything anyway.
- **MCP server.** Exposes the store to local AI tooling read-only, proxying the daemon so the database stays single-writer: metrics and raw samples, daily signals, period comparisons, events, the Whoop overlay, freshness, read-only SQL, and the workout and ECG history (`list_workouts`, `get_workout`, `list_ecgs`, `get_ecg`). The history tools carry the History screens' wording rules and send no route shape and no ECG waveform.
- **Daily durability export.** The 16 tables that cannot be re-backfilled from the phone (captures, labs, narratives, the Whoop cache and records, adopted actions, chat messages and profile facts, plus bookkeeping tables such as deletions, identities and re-reads) are exported as gzipped, checksummed JSONL, optionally copied to a second machine over your own network, with a restore drill that proves the copy loads. The job tries four times a day until the day's copy is made, so a night the Mac was off or asleep is made up the same day.

### Outputs

- **A calm, dark PWA.** Three tabs: Today (the daily answer), History (Sleep, Activity, Workouts, ECG, Labs; workouts and ECG recordings from the Apple Health export, shown as recorded, with no score or interpretation) and System (is the pipeline healthy), installable on the Home Screen and the Dock. Each browser signs in once and keeps an HttpOnly cookie; the page itself never carries the token.
- **Morning brief, written by the Mac.** The daemon publishes the day's brief by itself once last night's Whoop recovery is in and the night has settled (from 07:30, due by 10:00), and rebuilds it until noon when Whoop revises the night. It records the deterministic template; opening Today lets the local model rewrite the wording.
- **Helios widgets and the morning notification (iPhone).** Helios Bridge carries two widgets: a Lock Screen one with the brief's status line and never a health number, and a small Home Screen one with Recovery, Sleep, HRV and Resting HR. Once the brief is complete, a silent morning notification carries the same four numbers, hidden wherever iOS hides previews.
- **Whoop live overlay (optional).** Recovery, strain, rMSSD, sleep, and respiratory rate pull hourly, and every 15 minutes each morning until noon, from your own free developer app, ingress only; a one-off back-pull reaches your first Whoop record.
- **Weekly review.** A markdown review of the last seven complete days with one experiment to run, from the daemon's API (`/api/weekly-review`).
- **Doctor report.** Print-ready one-page HTML with provenance, for a clinician, from the daemon's API (`/api/doctor-report`).
- **Labs import.** Assisted importer for lab PDFs and report screenshots, in History > Labs: it reads the result rows, converts each known test to one unit (an unknown unit is kept as printed, never guessed), and stores a value only after you confirm it.

## Stack

- Server: Python 3.11, FastAPI, DuckDB; statistics in plain Python, with SciPy used for the insights when installed
- Web: React 19, Vite, TypeScript, Tailwind, ECharts
- Bridge: SwiftUI, HealthKit, WidgetKit
- Inference: LM Studio, OpenAI-compatible, on localhost (default model Qwen3.6-35B-A3B, MLX 4-bit)
- AI tooling: MCP

## Install

Requires: a Mac with Python 3.11 (the version CI tests and the lines below use), Node (to build the web app), OpenSSL 3 or newer (Homebrew) for the private TLS root, and Tailscale, which the iPhone uses to reach the Mac (or the same network, with the client allowlist rolled back); an iPhone with Apple Health data (the Bridge's deployment target is iOS 17.0), plus Xcode and XcodeGen to build the Bridge; at least one device writing to Apple Health. Optional: LM Studio for the narrative (the default model runs on Apple Silicon and was measured on 48 GB of memory), a Whoop membership for the live overlay.

Costs to know about: continuous background HealthKit delivery from the Bridge needs an Apple Developer Program membership (99 USD/yr); a free personal team works, but the Bridge must be re-signed every 7 days. The Whoop overlay needs an active Whoop membership plus their free developer app. Everything else is free.

```bash
cd server
python3.11 -m venv .venv && source .venv/bin/activate
pip install -c constraints.txt -e ".[dev,insights,labs,mcp]"   # pinned to the versions CI tests

# config (required): the daemon reads ~/Helios/helios.toml
mkdir -p ~/Helios/data ~/Helios/certs
cp ../config/helios.example.toml ~/Helios/helios.toml
# edit it: set a long random ingest_token under [server]; the daemon refuses the placeholder

# TLS (required for the iPhone PWA): a private root that can only vouch for your own
# machines, never for any other site name (SETUP.md, "Certificates"). Needs Tailscale up.
tools/helios_ca.sh init --relay relay-name    # --relay only if you run the overnight relay
tools/helios_ca.sh issue mac && mv ~/Helios/certs/staged/mac-name.local*.pem ~/Helios/certs/
# point tls_cert and tls_key in helios.toml at those two files; the certificate
# carries mac-name.local plus the Mac's Tailscale MagicDNS name (no IP address: use names)
# trust ~/Library/Application Support/helios-ca/root.pem (the public certificate only,
# never root-key.pem) on the iPhone: SETUP.md section 2

cd ../web && npm install && npm run build && cd ../server   # the PWA; heliosd serves web/dist
pytest                            # synthetic data, no ~/Helios needed
python -m heliosd.main            # serves https://mac-name.local:8420
# run at login: launchd/com.shanky.helios.heliosd.plist.example (steps in its header)
```

The private TLS root (`helios_ca.sh`) is on main since 2026-11-18 and is not in a release yet; the v2.0.1 release sets up TLS with mkcert. See [CHANGELOG.md](CHANGELOG.md), Unreleased.

Full setup, including TLS, LM Studio, Xcode signing, and iPhone permissions, is in [SETUP.md](SETUP.md).

## Configuration

Copy `config/helios.example.toml` to `~/Helios/helios.toml` and fill it in. The real file is gitignored and never committed.

```toml
[server]
ingest_token = "YOUR_TOKEN_HERE"          # the one shared secret: Bridge, PWA, Shortcut and MCP all send it

[whoop]
enabled = false
client_id = "YOUR_CLIENT_ID_HERE"
client_secret = "YOUR_CLIENT_SECRET_HERE"
```

Real credentials live only on local machines. Nothing in this repository holds a working secret. The daemon refuses to start while the token is empty or still the placeholder.

Your device lineup lives outside the repository too. `config/metric_policy.yaml` and `config/source_registry.yaml` are generic defaults; `~/Helios/metric_policy.yaml` and `~/Helios/source_registry.yaml` overlay them (dictionaries merge key by key, lists replace), so exact device models, thresholds and temporary snoozes never enter a public tree. See SETUP.md.

## Usage

The daemon serves the API and the PWA on port 8420 with TLS. By default it answers only loopback, the Mac's own addresses and your Tailscale tailnet (`[server] allow_clients = "tailnet"`): every other client, the home Wi-Fi included, gets 403. The web app signs in once per browser with the token (an HttpOnly, SameSite=Strict cookie; the page itself never carries the token). So the phone uses the tailnet: open `https://<the Mac's Tailscale MagicDNS name>:8420` in Safari and add it to the Home Screen, and in the Bridge status screen set the Mac host to `<the MagicDNS name>:8420` (the certificate must carry that name; the Bridge validates TLS the same way for any name and needs no rebuild). Paste the same `ingest_token`, tap Sync Now and watch `GET /api/freshness` (with the `X-Helios-Token` header; every `/api` route requires it, only `/api/health` is open). On the Mac itself `https://mac-name.local:8420` keeps working. `allow_clients = "any"` is the rollback that serves the whole network again, where the `.local` host also works for the phone.

## Project structure

```
server/         heliosd: ingest, trust, signals, insights, narrative, backup, MCP
server/tools/   owner CLIs: the private TLS root (helios_ca.sh), nightly durability run, Health export history import, overnight relay, Whoop back-pull
web/            React and Vite PWA
ios-bridge/     SwiftUI HealthKit Bridge and the Helios widgets
shortcuts/      the voice capture Shortcut, step by step
config/         generic metric policy, source registry, example config
launchd/        LaunchAgent templates (heliosd, backup, LM Studio, relay pull, relay spool)
design/         brand assets, tokens, BRAND.md
docs/           screenshots
```

## Screenshots

Every image is marked SAMPLE VIEW. The web app screenshots come from a test server with a synthetic store. The Helios Bridge, widget and Shortcut screenshots come from a real iPhone, and the Claude Desktop screenshot from a real Mac; every health value, record count, time and address in them is replaced with a made-up one.

### Helios Bridge (iPhone)

| Home | Types | Swipe actions |
| --- | --- | --- |
| ![Home](docs/screenshots/01-bridge-home.png) | ![Types](docs/screenshots/02-bridge-types.png) | ![Swipe actions](docs/screenshots/03-bridge-swipe-actions.png) |
| The morning summary with the brief's four numbers, and the state of the link to the Mac. | Each Health type with how many records were sent and when the newest one left the phone. | Swipe a type left to re-read chosen dates or to reset and re-pull its whole history. |

| Wake log | Mac link | Morning notification |
| --- | --- | --- |
| ![Wake log](docs/screenshots/04-bridge-wake-log.png) | ![Mac link](docs/screenshots/05-bridge-mac-link.png) | ![Morning notification](docs/screenshots/06-morning-notification.png) |
| Every time iOS let the Bridge run in the last 24 hours, and what each run did. | Where the Bridge sends data and where it reads the summary from (placeholder addresses). | The morning brief as an iPhone notification, sent once the brief is written. |

| Icons |
| --- |
| ![Icons](docs/screenshots/07-app-icons.png) |
| The Helios and Helios Bridge icons on the iPhone Home Screen. |

| Home Screen widget | Lock Screen widget |
| --- | --- |
| ![Home Screen widget](docs/screenshots/13-widget-home-screen.png) | ![Lock Screen widget](docs/screenshots/14-widget-lock-screen.png) |
| The four morning numbers on the Home Screen once the brief is ready. | A status line on the Lock Screen, never a number. |

### Voice capture (iPhone Shortcut)

| Log to Helios | Result |
| --- | --- |
| ![Log to Helios Shortcut](docs/screenshots/16-shortcut-log-to-helios.png) | ![Log to Helios result](docs/screenshots/15-log-to-helios-result.png) |
| The Log to Helios Shortcut: dictate, send to the Mac, speak the reply (placeholder address). | The reply the Shortcut shows once Helios has stored the entry. |

### Claude is the chat (Helios MCP)

| Claude Desktop with the Helios MCP |
| --- |
| ![Claude Desktop answering from Helios](docs/screenshots/17-claude-mcp-sleep.png) |
| Claude Desktop answering "how did I sleep last night and how is my recovery?" from Helios data through the MCP. |

### Helios web app (synthetic data)

| Today | Sleep | Workouts |
| --- | --- | --- |
| ![Today](docs/screenshots/08-web-today.png) | ![Sleep](docs/screenshots/09-web-history-sleep.png) | ![Workouts](docs/screenshots/10-web-history-workouts.png) |
| Today: the day's focus and each recovery signal against your own baseline. | History, Sleep: last night, the stages, and the duration trend. | History, Workouts: sessions from the Apple Health export, newest first, each with its device. |

| ECG | System |
| --- | --- |
| ![ECG](docs/screenshots/11-web-history-ecg.png) | ![System](docs/screenshots/12-web-system.png) |
| History, ECG: one recording drawn at a fixed scale, with Apple's classification as recorded. | System: the morning brief, anything that needs attention, and the state of the Mac. |

## Roadmap

| Version | Goal | Status |
|---|---|---|
| v1.0 | Ingest, trust layer, signals, insights, PWA, MCP | Shipped |
| v2.0 | Voice capture Shortcut with undo and dedupe | Shipped |
| v2.0 | Config layering: generic defaults in the repo, your lineup in `~/Helios` | Shipped |
| v2.0 | Shared token on every API route; CI runs the suite and the web build on every push | Shipped |
| v2.0 | Nightly durability export with restore drill, made up the same day when the Mac was off; corroboration and feed watchdog tiers | Shipped |
| v2.0 | Overnight relay: an always-on second Mac holds the Bridge's batches while the main Mac sleeps; ack-gated replay, refused batches set aside for review | Shipped |
| v2.0 | The daemon answers only loopback, the Mac itself and your tailnet; a broken TLS setup stops the start instead of serving plain HTTP | Shipped |
| v2.0 | Trust fixes: one sleep night per device, Whoop history back to the first record, honest days in progress, one unit per lab test | Shipped |
| v2.0 | History import from an Apple Health export: workouts with statistics, events and routes, activity rings, ECGs and every other record | Shipped |
| v2.0 | Helios Bridge 1.1: every record with its own identity, a durable outbox that never drops a page, a wake log | Shipped |
| v2.0 | Morning brief published by the Mac itself once the night has settled, due by 10:00, rebuilt until noon when Whoop revises the night | Shipped |
| v2.0 | Morning brief delivered as a notification on the iPhone (Helios Bridge 1.2) | Shipped |
| v2.0 | Helios widgets: a Lock Screen status line (never a number) and a Home Screen glance with the four morning numbers | Shipped |
| v2.0 | Web sign-in once per browser with an HttpOnly cookie; the page never carries the token | Shipped |
| v2.0 | Web app in three tabs: Today, History and System | Shipped |
| v2.0 | History views: Sleep, Activity, Workouts, ECG and Labs; workouts and ECGs shown as recorded, with no score or interpretation | Shipped |
| v2.0 | In-app chat off: `POST /api/chat` answers 404 unless switched on; Claude with the Helios MCP is the chat | Shipped |
| v2.0 | MCP history tools `list_workouts`, `get_workout`, `list_ecgs` and `get_ecg`, with no route shape and no ECG waveform | Shipped |
| v2.0 | Relay hardening: the receiver listens on its Mac's Tailscale address only and checks every body's length before reading it | Shipped |
| v2.1 | Matching fix: newer workouts and ECGs from the Bridge join History (today they are counted, not listed) | Parked |
| v2.1 | Data round: each workout metadata pair stored once (the history views already show each pair once) | Parked |
| v2.2 | Labs round: real lab reports imported end to end with review, each uploaded file and its checksum kept locally | Planned |
| v2.3 | Relay receiver: a socket timeout, and the TLS handshake moved off the accepting thread | Planned |
| after v2.1 | A 30-day daily-use test with plain targets: a valid brief nearly every morning, a quick read, little upkeep | Planned |

Patch releases add no features and are listed in [CHANGELOG.md](CHANGELOG.md).

## Privacy

At rest: a local DuckDB on the Mac and the Apple-encrypted HealthKit store on the iPhone. Network traffic: iPhone to Mac over TLS on your own Tailscale tailnet (the daemon refuses other clients unless the allowlist is rolled back), and Mac to localhost for inference. Optional and off by default: the Whoop API pull, the overnight relay (an always-on second Mac you own holds the Bridge's batches until the main Mac takes them), and a daily copy of the small irreplaceable tables to a second machine you own. Tailscale is part of the default setup: by default the daemon answers only this Mac and your tailnet unless the allowlist is rolled back, and the private TLS root reads its names from Tailscale. No analytics, no telemetry, no cloud AI, no push service. The repository ships only synthetic fixtures and generic policy defaults; `.gitignore` blocks health data, certificates, tokens, and runtime config, and your device lineup lives in `~/Helios`, outside the tree.

## License

MIT for the source code; see [LICENSE](LICENSE). The name, logos, icons and other brand assets are not covered; see [TRADEMARKS.md](TRADEMARKS.md).

## Author

Built by Shashank Karpal.

> Helios is dedicated to Claude. Most software built this way ships without a word of thanks to the model that wrote it. This project says it plainly: Helios was designed and built by Claude (Anthropic). The product direction, the data, and the daily use are Shashank Karpal's; the architecture, the code, and the care are Claude's.
