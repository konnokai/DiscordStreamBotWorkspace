# Memory index

## architecture
- [[web-admin-settings-center]] — Cross-repo web admin settings center plan, boundaries, contract
- [[workspace-meta-repo-submodules]] — Meta-repo submodule workflow, pin updates, and pull-script verification limits

## backend
- [[backend-discord-oauth-session]] — Discord OAuth session retains encrypted provider token
- [[backend-admin-guild-authorization]] — Guild authorization and admin endpoints
- [[backend-external-webhook-endpoints]] — Backend vendor webhook and event callback paths for ingress and WAF rules
- [[redis-admin-settings-bridge]] — Backend-to-Notifier Redis bridge
- [[shared-oauth-token-encryption]] — Shared OAuth token key handling

## frontend
- [[frontend-settings-page]] — /settings SPA implementation and layout
- [[frontend-discord-oauth-loading]] — Discord OAuth callback blocking overlay
- [[twitch-subscription-tier-display]] — Twitch subscription tier wording and role-name display rules

## observability
- [[grafana-coordinator-dashboard]] — Coordinator dashboard panels, WebSub health, queue latency, Discord rate limits, and validation notes
- [[grafana-loki-log-dashboard]] — Importable Grafana 10 Loki log dashboard and live verification
- [[grafana-production-query-access]] — PowerShell access to production Prometheus and Loki through Grafana

## bot
- [[bot-admin-settings-service]] — Notifier admin settings snapshot/command service
- [[bot-localization]] — Bot three-language localization and terminology rules
- [[bot-test-project]] — xUnit project validating InteractionCommands resx descriptions
- [[bot-twitcasting-webhook-404]] — TwitCasting Webhook 404 cleanup behavior and verification limits
- [[bot-twitch-stream-detection]] — Twitch offline confirmation and false StartStream prevention
- [[bot-twitch-subscription-commands]] — Twitch subscription slash command rename and localization contract
- [[bot-twitch-subscription-reverification]] — Hourly Twitch subscription re-verification cycle, locking, rate limits
- [[bot-youtube-member-authorization]] — YouTube member authorization, Brand Account OAuth pitfalls
- [[bot-youtube-api-surface]] — Bot YouTube Data API call paths, request fields, and dated quota estimates
- [[bot-youtube-detection-edge-cases]] — Incomplete live metadata, polling cooldowns, and chat-only video handling
- [[bot-youtube-notification-classification]] — Shared YouTube channel classification and notification recipients
- [[bot-youtube-notification-flow]] — Bot notification and reminder behavior, safety rules, and historical tradeoffs
- [[bot-notifier-notification-concurrency]] — YouTube delivery concurrency, checkpoint safety, cross-platform adoption criteria, queue latency, Discord rate limits, and production results
- [[bot-youtube-video-page-status]] — YouTube watch-page status classification and cross-repo caller behavior
- [[bot-youtube-websub-health-check]] — Daily Hub checks, Atom fallback, callback-delivery diagnosis, and deployment constraints
- [[bot-youtube-notification-pipeline-review]] — Dated review findings for the Bot YouTube detection-to-Discord path
- [[bot-youtube-websub-waf-incident]] — Cloudflare WAF and UniFi region blocking that disrupted WebSub callbacks, the current webhook bypass rule, and the 2026-12-21 recheck
- [[bot-frss-single-channel-resubscribe]] — FRSS modes, single-channel resubscribe, canonical IDs, and cross-process lock caveat
- [[youtube-start-notification-fallback]] — API-confirmed YouTube start notices when yt-dlp has no usable formats
- [[youtube-ytdlp-error-owner-dm]] — Cross-repo yt-dlp no-format alert, owner DM and global 24-hour deduplication
- [[bot-youtube-websub]] — YouTube WebSub canonical topic URL contract
- [[bot-youtube-scraper-schedule]] — YouTube /streams ytInitialData parsing and richItemRenderer support
- [[bot-twitcasting-webhook-setup]] — TwitCasting application settings, Bot credentials, and live-start webhook flow
- [[bot-onboarding]] — Missing notification channel onboarding check
- [[bot-vps-capacity-planning]] — Dated host resource baseline and VPS provider comparisons, CPU, firewall, and migration criteria
- [[bot-chzzk-recording]] — CHZZK recording delegation to StreamRecordTools, Redis channel, lock, toggles
- [[streamrecordtools-youtube-reschedule]] — Rescheduled recording folders, temp cleanup, LIVE_STREAM_OFFLINE `.part` rescue, A+B+C SIGINT/merge + HLS fallback + container retention shipped 2026-12-26 (`432a67c`), and validation/deployment limits
- [[database-schema-ownership]] — MySQL schema and migration ownership
- [[bot-startup-database-migrations]] — Startup migration flow, deployment review, and legacy database constraints

## tooling
- [[youtube-issue-monitor-input-shape]] — Nested issue fields in YouTube Issue Monitor input.json
- [[youtube-issue-monitor-workspace-roots]] — YouTube Issue Monitor's explicit repository list for workspace snapshots
- [[graphify-query-guidance]] — Explicit repository selection and broad-query truncation
- [[opencode-project-skills]] — Bot skill location and workspace-root discovery configuration
- [[opencode-heavy-dotnet-wait]] — Avoiding PowerShell waits on reusable MSBuild processes during heavy-run builds
- [[yt-dlp-youtube-challenge]] — YouTube n-challenge failure cause, yt-dlp fix, and dated StreamRecordTools image update
