---
name: Grafana coordinator dashboard
description: Coordinator Prometheus dashboard panels and validation notes
---

# Grafana coordinator dashboard

- File: `DiscordStreamNotifyBot/deploy/grafana/dashboards/coordinator-prometheus.json`.
- All 15 counter panels formerly using `unit: ops` now use `increase(...[$__rate_interval])`, `unit: short`, `decimals: 0`, with titles changed from "率" to "事件數".
- 4 histogram p95 panels still use `rate()` because p95 requires it.
- Verified against live Grafana on 2026-11-07: no `ops/s` panels remained and representative panels rendered integer per-interval counts. That update's uncommitted status was superseded when the dashboard changes were merged and pushed on 2026-12-09.
- Panel 35 `各平台發送成功率` must calculate over the full dashboard range with `increase(...[$__range])`, not recent-point `rate(...[$__rate_interval])`. Do not use zero fallback or `clamp_min`; a zero attempt denominator stays NaN so the Stat panel's `noValue: 無資料` shows. Source dashboard JSON and live panel both updated 2026-11-07.
- Endpoint health panels (Coordinator/Scraper/Backend/Notifier) use `min(up{...})` rather than `max(...)`, so a single down instance marks the service offline.
- Dashboard now includes a Twitch subscription verification row (row 108): verification result rate, role/token/provider failure rates, cycle success rate, p95 duration, and token-rotation/drain status panels. Description updated to mention Twitch subscription verification.
- As of 2026-12-09, the JSON also has YouTube WebSub health row 110 between CHZZK detection and process-resource panels. Panels 55–58 show unhealthy channels by code, time since last run, run completion, and parse/fetch failures. The age panel uses `time() - (max(last_run_timestamp_seconds) > 0)`, turns red after 26 hours, and shows `尚未執行` when the timestamp is 0; completion is `完整`/`未完成` and also shows `尚未執行` before the first run.
- The WebSub dashboard edit passed JSON parsing, unique-panel-ID, and no-overlap checks; Prometheus accepted the panel queries, but the JSON was not imported to verify its rendered appearance. Existing Grafana dashboards need the updated JSON re-imported to show the new panels. Related: [[bot-youtube-websub-health-check]].
- The 2026-12-14 dashboard update added a YouTube delivery/Discord rate-limit row (row panel ID 111) and panels 112–115: queue-wait p95 by shard/type, actual Discord HTTP 429 count by instance/scope/category, valid Retry-After p95 by instance/scope, and successful bucket-exhaustion responses by instance/category. These use `notification_bus_queue_wait_seconds`, `discord_http_429_responses_total`, `discord_rate_limit_retry_after_seconds`, and `discord_bucket_exhausted_responses_total`.
- Interpret the bucket-exhaustion panel only as a local-wait pressure precursor; Discord.Net 3.20.1 does not expose actual local pre-wait counts. The 429 counter is based on HTTP status, not Retry-After. Finite rate-limit label series are initialized to zero so `increase()` can detect the first rare event. Queue-wait p95 starts at the Redis Stream entry timestamp and can be affected by Redis/Notifier clock skew. Related: [[bot-notifier-notification-concurrency]].
