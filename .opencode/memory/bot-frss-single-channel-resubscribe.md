---
name: Bot FRSS single-channel resubscribe
description: FRSS all/trigger/channel behavior and WebSub resubscribe caveats
---

# Bot FRSS resubscribe

- As of 2026-12-09, `frss <channel>` resets only that spider's `LastSubscribeTime`, saves first, then calls the shared WebSub service for the database row's exact `ChannelId`. Before this fix it sent the global force control message, which made Scraper re-register every crawler and clear every channel's denied state. Saving first prevents a fast Backend challenge from having its timestamp overwritten.
- `ForceResubscribeAsync` in `DiscordStreamNotifyBot.Notifier/SharedService/Youtube/YoutubeStreamService.cs` calls the shared WebSub service with `subscribe: true`, `force: true`, and `renewDue: true`. The per-channel semaphore and Redis lock coordinate same-channel requests with Scraper; Backend handles the challenge from shared pending state. The Redis control payload contract stays unchanged. `Accepted` means the Hub accepted the request and a challenge is still pending.
- Keep the other modes distinct: `frss all` confirms, marks all spiders due, then publishes the legacy empty payload for a forced Scraper batch. `frss trigger` leaves timestamps unchanged and publishes `due` to run the normal due-only batch.
- A transient failure can happen before pending is refreshed. If the channel was previously denied, periodic renewal can remain suppressed; the owner may need to run `frss` again.
- As of 2026-12-09, both cancellation paths use the database row's exact `ChannelId`: the owner command and the admin settings service. This avoids case-insensitive database lookup accepting a differently cased user-supplied ID and sending unsubscribe for the wrong topic.
- Scraper's batch still breaks on any `TransientFailure`, delaying later channels until another run (up to 30 minutes). The per-channel Redis in-flight lock is shared across Scraper and Notifier, so contention can occur across processes even though Scraper itself is a single leader and its own batch is non-reentrant. Lock contention is not distinguished from Hub failures yet.
- Related contract: [[bot-youtube-websub]]. The Release solution build passed with 0 warnings and 0 errors on 2026-12-09; live Hub/Discord challenge behavior was not tested.
