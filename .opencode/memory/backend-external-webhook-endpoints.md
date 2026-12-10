---
name: Backend external webhook endpoints
description: Backend vendor webhook and event callback paths to consider in ingress and WAF rules
---

# Backend external webhook endpoints

- Backend source inventory inspected 2026-12-10:
  - `GET` and `POST /NotificationCallback` — YouTube WebSub handshake and delivery.
  - `POST /TwitchWebHooks` — Twitch EventSub; the Twitch extension is configured with this callback path.
  - `POST /TwitCastingWebHook` — TwitCasting; the controller checks `TwitCasting:WebHookSignature`.
  - `POST /BililiveRecorderCallback` — Bililive Recorder.
- OAuth provider callbacks are separate from webhook paths: `GET /oauth/google/callback` and `GET /oauth/twitch/callback`. Keep them reachable under their own WAF policy; the existing Cloudflare handling is documented in [[bot-youtube-websub-waf-incident]].
- Related setup and verification: [[bot-twitcasting-webhook-setup]], [[bot-youtube-websub-health-check]].
