---
name: YouTube notification classification
description: Shared channel classification and recipient rules used by the Bot's YouTube scraper and notifier.
---

# YouTube notification classification

- `YoutubeChannelTypePolicy.Resolve` treats an explicit untrusted crawler (`IsTrustedChannel == false`) as `NonApproved`, even if the source is a Holo/Nijisanji schedule or owned/history data says otherwise.
- Without that explicit rejection, Holo/Nijisanji source schedules, owned channel types, and historical videos preserve those categories. An approved crawler with no such category becomes `Other`. Recording eligibility alone does not grant approval; a channel with no approval or category evidence is `NonApproved`.
- `NonApprovedVideos` stores the classification; it does not grant category-wide notification. `YoutubeNoticePolicy` excludes `NonApproved` and explicitly untrusted channels from category broadcasts. Direct channel subscribers still receive notices.
- Scraper and Notifier share the policy. The Notifier also checks the crawler record for each event so an older DTO cannot override an explicit rejection. The user-facing warning uses the same classification; recording-list membership alone is not approval.
- Related: [[bot-youtube-detection-edge-cases]] and [[bot-youtube-api-surface]].
