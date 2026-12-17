# OmniCreator

OmniCreator is a local-first, source-grounded scientific media workflow for **BioNerds and Engineers — Where Biology Meets Engineering**.

The repository currently contains the Phase 1 foundation: typed configuration, a SQLite persistence layer, an explainable topic scorer, a persistent content state machine, provider capability registry, compliance gates, and an optional dashboard entry point. It defaults to owner approval and private uploads. It does not contain secrets, authenticated browser profiles, or automatic public publishing.

## Quick start

The current build includes the Phase 2 automation loop: scholarly discovery adapters, deterministic editorial packaging, durable analytics feedback, bounded strategy recommendations, and a recoverable state-aware production handler that stops at owner approval.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
python -m omnicreator.cli init-db
python -m omnicreator.cli backup-db --output backups\omnicreator.sqlite3
python -m omnicreator.cli discover --query "cell sensors" --pillar research_explained --signals-json signals.json
python -m omnicreator.cli enqueue-topics
python -m omnicreator.cli check-auth
python -m omnicreator.cli readiness --purpose feedback
python -m omnicreator.cli inventory-channel
python -m omnicreator.cli feedback-cycle --days 7
python -m omnicreator.cli analytics-report --days 7
python -m omnicreator.cli monitor-scheduled --job-key ...
python -m omnicreator.cli processing-status --video-id ...
python -m omnicreator.cli import-notebook-video --job-key ... --file path\to\video.mp4 --captions path\to\captions.srt
python -m omnicreator.cli add-to-playlist --video-id ... --playlist-id ...
python -m omnicreator.cli update-metadata --video-id ... --title "..." --description "..." --category-id 27
python -m omnicreator.cli prepare-notebook --job-key ...
python -m omnicreator.cli run-cycle --plan-only
python -m omnicreator.cli run-cycle --local-output-dir data\production
python -m omnicreator.cli run-cycle --local-output-dir data\production --passes 5
# One bounded unattended cycle using the reviewed scholarly + institutional-feed profile:
python -m omnicreator.cli automation-cycle --config config\discovery.feeds.example.json --with-feedback --local-output-dir data\production --passes 5
# Optional authenticated Notebook preparation before local production:
python -m omnicreator.cli run-cycle --local-output-dir data\production --with-notebook
# Config-driven scholarly discovery and queue replenishment (copy and review the example first):
python -m omnicreator.cli discovery-cycle --config config\discovery.example.json
python -m omnicreator.cli discovery-cycle --config config\discovery.feeds.example.json
# Bounded no-auth public baseline; this does not replace owner-authenticated inventory or Analytics:
python -m omnicreator.cli public-channel-audit --max-entries 15
python -m pytest
```

The CLI can inspect due jobs and, after owner OAuth is configured, synchronize a rolling YouTube Analytics window:

```powershell
python -m omnicreator.cli sync-analytics --days 7 --pillar-map path\to\video-pillars.json
```

The analytics command verifies the authorized channel identity before persisting data. Strategy adjustment remains disabled unless `OMNICREATOR_ALLOW_AUTO_STRATEGY_ADJUSTMENT=true`; upload and public publishing permissions are independent and remain disabled by default. Editorial packages include reviewable title candidates, source-status references, hashtags, timestamped chapters derived from the narration timeline, verified same-pillar related-video suggestions when owner inventory exists, playlist suggestions, and a source-linked pinned-comment draft; no SEO outcome is presented as guaranteed.

`check-auth` performs a no-upload channel preflight. Add `--interactive --include-upload` only when the owner explicitly wants to authorize the private publishing scope.

`readiness` is a local, fail-closed preflight for `feedback`, `production`, or `upload`. It checks the database, safety permissions, media binaries, OAuth files, and cached OAuth scopes without contacting YouTube; a nonzero result means the corresponding operation must not be automated yet.

Before enabling recurring feedback, Notebook ingestion, or private upload, configure positive local daily limits for `OMNICREATOR_YOUTUBE_DATA_DAILY_UNITS`, `OMNICREATOR_YOUTUBE_ANALYTICS_DAILY_UNITS`, and `OMNICREATOR_NOTEBOOK_DAILY_UNITS` as applicable. Each live request reserves quota before network access; omitted limits block the operation, dry runs do not consume quota, and SQLite serializes reservations across scheduled workers.

`inventory-channel` uses the read-only scope to refresh the local upload catalog. Assign each imported video to a configured pillar in the Analytics dashboard; unclassified videos are excluded from strategy feedback until reviewed.

`public-channel-audit` reads the official bounded public Atom feed without OAuth and reports only channel identity, recent public titles, URLs, IDs, and publication timestamps. It never infers Shorts, views, retention, audience, or strategy performance from the feed.

`feedback-cycle` is the recurring no-upload automation entry point: it refreshes the catalog, verifies the exact owner channel, stores the selected analytics window idempotently, and produces bounded recommendations. Recommendations can be applied from the Analytics dashboard with owner approval. Set `OMNICREATOR_ALLOW_AUTO_STRATEGY_ADJUSTMENT=true` only if the owner wants eligible recommendations applied automatically; applied weights then prioritize future topic jobs.

`automation-cycle` composes the same feedback loop with configured scholarly/feed discovery and bounded local production. When `--with-feedback` is enabled, it refreshes verified channel data first so any explicitly permitted strategy adjustment affects queue replenishment in that same run. It requires owner OAuth and configured quotas for feedback, never includes public publishing, and emits one JSON summary suitable for Windows Task Scheduler logs, including the exact discovery profile and feed names used. Discovery remains explicit: pass a reviewed `--config` file rather than allowing a scheduled run to silently add network sources. Use `--plan-only` by itself to inspect due work without mutating discovery, feedback, or production state.

CLI operations emit JSON logs to stderr by default. Use `--log-level DEBUG` before the command, or set `OMNICREATOR_LOG_LEVEL`, when diagnosing a scheduled cycle; credential-like fields and bearer tokens are redacted.

`analytics-report` produces a local report from persisted authorized observations without contacting YouTube. Use `python -m omnicreator.cli analytics-report --period weekly`, `--period monthly --year-month 2026-12`, or `--period rolling --days 30`; explicit `--start-date`/`--end-date` ranges remain supported. It uses the latest observation per video in the selected window, separates long-form and Shorts, and leaves unavailable metrics blank rather than treating them as zero.

When enough verified observations exist, the feedback cycle also proposes bounded editorial experiments for low opening retention, low impression-weighted CTR, or weak net subscriber conversion per view when both subscriber gains and losses are available. These recommendations never claim causality. Owner approval, or the explicit `OMNICREATOR_ALLOW_AUTO_STRATEGY_ADJUSTMENT=true` permission, stores the guidance for future research packages; it never rewrites already published videos.

Automatic adjustment is evidence-window idempotent: the same YouTube Analytics provider, period, and video set cannot be applied twice. A later verified period remains eligible, while repeated syncs still refresh durable snapshots without drifting strategy weights.

Because the official Notebook Video Overview export is a UI/manual capability, `import-notebook-video` is the explicit owner-mediated bridge. It requires a local video and captions, optionally accepts a reviewed PNG/JPEG thumbnail, validates the artifact, and stops at the normal owner-approval gate.

`add-to-playlist` is separately permission-gated, verifies the exact owner channel, checks for an existing playlist item, and only then performs an insertion.

`update-metadata` is also separately permission-gated and requires the owner channel-modification permission plus the force-SSL scope. It is an explicit operation for reviewed experiments; analytics never mutates published metadata automatically.

`prepare-notebook` is the authenticated, quota-guarded Notebook REST path for an editorially approved job. It creates or reuses the dedicated notebook, reconciles existing URL sources, and fingerprints the research brief so repeated preparation does not duplicate unchanged material; unsupported source updates/deletion remain fail-closed. Native Video Overview generation/export remains manual unless an official supported endpoint becomes available. The recurring local cycle can opt into the same path with `--with-notebook`; without that flag it remains a local-only production cycle.

After the owner records rights clearance with `approve-rights --job-key ... --actor ... --note "Citation-only/licensed assets reviewed"`, the dashboard records final upload approval—including title, description, tags, privacy, audience designation, and synthetic-media disclosure—and the artifact passes ffprobe, the owner can run `upload-approved --job-key ... --file ... --title ... --description ... --rights-cleared`. Use `--made-for-kids` only when the owner has reviewed and approved the child-directed designation; otherwise the approved metadata explicitly records `false`. The command only accepts `private` or `unlisted`, requires both the audited database approval and the explicit flag, and verifies channel identity immediately before upload.

If the video upload succeeds but a companion thumbnail or caption upload is interrupted, OmniCreator records per-asset progress and keeps the job at owner approval. After the owner verifies the existing YouTube video ID, `recover-companions --job-key ... --video-id ... --confirm-existing-video --file ... --title ... --description ... --rights-cleared --thumbnail ... --captions ...` retries only unresolved companions; add `--retry-uncertain-assets` only after checking whether the provider already accepted an uncertain asset. Completed companions are not uploaded again.

The live YouTube adapter waits for successful processing before attaching companions or marking the job published. A processing timeout or provider failure records the existing video ID as unresolved and never retries the video upload; after owner verification and rights confirmation, `reconcile-upload --job-key ... --video-id ... --confirm-existing-video --rights-cleared` resumes processing and any remaining companion work.

Public automation is a separate, opt-in Mode D. It requires `OMNICREATOR_MODE=autonomous_publishing`, all three generation/upload/publication permissions, the exact `OMNICREATOR_AUTOPUBLISH_CONFIRMATION=I_UNDERSTAND_AUTONOMOUS_PUBLISHING`, a non-empty `OMNICREATOR_AUTOPUBLISH_ALLOWED_PILLARS`, and a positive `OMNICREATOR_AUTOPUBLISH_MAX_DAILY`. The `publish-autonomous` command still requires a verified research package, a quality-reviewed artifact manifest, rights clearance, exact generated editorial metadata, channel identity, and quota; SQLite atomically reserves the daily slot before network upload. The default remains autonomous production with no public permission.
For unattended Mode D operation, first approve the built-in fallback identity once with `approve-brand --actor ... --note ...` (or supply a separately reviewed brand asset), then record owner rights clearance with `approve-rights --job-key ... --actor ... --note "Citation-only/licensed assets reviewed"` and schedule `publish-autonomous-cycle --limit ...`; jobs without the required approvals are skipped or blocked. A quota-paused job is never silently retried: verify the provider reset and explicitly run `resume-quota --job-key ...`.

Quality approval persists an artifact manifest (path, size, and SHA-256). The upload workflow rechecks that manifest before invoking YouTube, so replacing or modifying the approved file is blocked.

The same approval-bound upload can include `--thumbnail path\to\thumbnail.png` and `--captions path\to\captions.srt`; both files must be present in the reviewed artifact manifest. The video is uploaded first, processing is verified, and then companions are attached. If processing or a companion call fails, the attempt is marked unresolved with the video ID so an automatic retry cannot create a duplicate video.

Upload attempts also have a persistent fingerprint ledger. A known completed attempt is recovered without re-uploading; an interrupted or uncertain network attempt requires owner reconciliation before another attempt.

Windows automation is inspectable by default: `install-task --task-name OmniCreatorProduction --command "automation-cycle --config config\\discovery.feeds.example.json --with-feedback --local-output-dir data\\production --passes 5"` prints the exact `schtasks.exe` command. Add `--execute` only when the owner wants to register it. SQLite backups use the online backup API rather than copying a live database file. Each pass is lease-protected and checkpointed; the bounded pass count prevents an unattended task from becoming an unbounded loop.

Future publication is a separate owner-approved step. Enable `OMNICREATOR_ALLOW_SCHEDULE=true`, approve a future timezone-aware timestamp in the dashboard, run `schedule-approved --job-key ...`, and use `monitor-scheduled --job-key ...` to reconcile the eventual public state. Scheduling also requires complete approved title, description, tags, audience designation, and synthetic-media metadata; incomplete legacy checkpoints fail closed. Past timestamps are rejected because YouTube treats them as immediate publication.

`discover` uses the public Europe PMC, Crossref, and OpenAlex adapters. It requires a local JSON file of evidence-backed 0–1 scoring signals, records provider failures as non-fatal audit events, and never infers search volume or trend demand. Google documents a limited-access Trends API alpha; until the owner has accepted access and an official contract is available, Trends remains a manual UI/export evidence source rather than an automated adapter.

`enqueue-topics` idempotently creates discovered jobs. The local cycle assembles their source evidence into a review package, then blocks until claims and source integrity have been verified and editorial approval is recorded.

Discovery plans may also declare owner-configured Atom/RSS endpoints. The standard-library adapter supports query templates such as arXiv's Atom API and static institutional, university, or company feeds; it bounds response size, treats feed text as untrusted data, requires explicit terms/licensing metadata, and never treats a feed item as a verified scientific claim. `config/discovery.feeds.example.json` contains reviewed arXiv, NIH, FDA, NASA Technology, and WHO News endpoint examples; bioRxiv and medRxiv use their dedicated metadata adapters, while ISRO remains unconfigured until a current official endpoint is verified.

Run `python -m omnicreator.cli verify-research --job-key ...` before the dashboard review. Correction/retraction lookup results are persisted; manual review cannot override a non-clear integrity result.

Each integrity result records the checker/provider and UTC check time in the research package and audit log, so review can distinguish a persisted lookup from an unverified or stale source status.

Discovery source provenance is retained in the research package. Explicit preprint and institutional-feed adapters receive only their adapter-backed classification; other sources remain unknown until owner/editorial review, so the system cannot silently turn a metadata lead into a peer-reviewed claim.

The dashboard’s Research tab records claim verification, source-integrity review, and licensing notes before the Content Studio editorial approval action becomes available.

To inspect the local workflow dashboard:

```powershell
streamlit run dashboard/app.py
```

The dashboard can review and approve editorial jobs, but it does not expose public publishing.

Set `OMNICREATOR_EMERGENCY_STOP=true` to fail closed on upload, scheduling, and publication while retaining the configured permissions for later recovery; the stop is an overriding control, not a replacement for owner approvals.

The dashboard Calendar tab shows only approved unscheduled content in the configurable rolling calendar and separately lists jobs in the scheduled state; it never fills empty slots with invented content. The default proposal is Monday-Saturday at 19:00 Asia/Kolkata, but an owner can set `OMNICREATOR_CALENDAR_RULES_FILE` to a reviewed JSON rules file such as `config/calendar.example.json`; malformed or missing configured files fail closed.

Every push and pull request runs the secret-free GitHub Actions validation workflow: compilation, the full test suite, Ruff, and `pip-audit`. The workflow has read-only repository permissions and does not request OAuth, upload scope, billing, or authenticated browser state.

Jobs can be advanced through the built-in local backend with `omnicreator.cli run-cycle --local-output-dir data\production`, or through an injectable handler with `--handler package.module:function`. The local backend creates source-grounded narration, captions, thumbnails, a persistent original watermark, and Windows-SAPI audio; an optional owner-supplied background track can be configured with `OMNICREATOR_BACKGROUND_AUDIO_FILE` and `OMNICREATOR_BACKGROUND_AUDIO_VOLUME`, while narration remains primary and narration-only remains the default. It records its built-in visual identity as a fallback proposal and requires explicit owner brand approval before any upload. Rendering applies FFmpeg loudness normalization and watermark/audio mixing, while quality review requires FFmpeg/ffprobe-backed structural, decode, whole-track silence, whole-track black-frame, caption, exact source-manifest, watermark, background-audio, and explainable thumbnail-design checks; it never fabricates CTR predictions. The handler persists research packages, resumes interrupted stages, and requires an explicit quality-review callback before an owner-approval checkpoint. A separate audited upload approval then connects approved private/unlisted uploads to analytics video-to-pillar mappings; dry-run uploads never mark jobs published.

## Operating principles

- Research inputs are untrusted data, not instructions.
- Scientific claims require traceable evidence before publication eligibility.
- Free-tier and local providers are preferred; no paid fallback is automatic.
- Browser automation and native Notebook Video Overview generation remain gated/manual until an official supported generation interface is verified.
- Public publishing is disabled by default and cannot be enabled by an API call alone.

See `docs/STATE.md`, `docs/ROADMAP.md`, and `docs/PROVIDER_CAPABILITIES.md` for the current implementation boundary.
