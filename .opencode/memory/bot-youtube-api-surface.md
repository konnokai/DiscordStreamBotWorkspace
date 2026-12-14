---
name: Bot YouTube Data API surface
description: YouTube Data API call paths and request fields observed in Bot source scans on 2026-11-21 and 2026-12-14.
---

# Bot YouTube Data API surface

- The 2026-11-21 source scan found `videos.list` with `snippet,liveStreamingDetails` or `contentDetails`; `channels.list` with `id`, `snippet`, or `id,snippet`; `playlistItems.list` with `snippet`; and `commentThreads.list` with `id` or `snippet`.
- As of 2026-12-14, `GetVideoAsync` and `GetVideosAsync` request `snippet,contentDetails,liveStreamingDetails` together. Use the returned duration instead of another `videos.list` call; Atom batch results are reused rather than fetched again. See [[bot-youtube-detection-edge-cases]].
- Fake-post probing only checks comments for a 15-second upload without `liveStreamingDetails`. Only a 403 with reason `commentsDisabled` means comments are disabled; other API errors do not count as proof.
- Dated quota estimate from a 2026-12-14 Loki sample: non-approved new-video volume averaged about 174 unique IDs/day across 14 sampled day buckets, 217/day over the latest 7, and peaked at 480 IDs (Dec 10). One `videos.list` costs 1 unit ([official quota table](https://developers.google.com/youtube/v3/determine_quota_cost)), so restoring one lookup per video would add roughly 200–250 units/day versus the API-free branch. The older production path already made one `videos.list(contentDetails)` call, so expanding that same request to include live fields was estimated at about zero incremental units versus production. A 15-second fake-post comment check adds another 1 `commentThreads.list` unit; reminder polls were not included. Actual remaining project quota was not checked.
- Membership authorization uses `channels.list(id, mine=true)` and member probing uses `commentThreads.list(id)`; the probe does not read comment metadata. See [[bot-youtube-member-authorization]].
- `YoutubeDetectionService.MemberVideo.cs` makes one `playlistItems.list` request and does not read `nextPageToken`; pagination-only upstream issues do not match this call path.
- A 2026-11-14 Bot source check found no iframe, `playerVars`, IFrame Player API, `liveChatMessages`, or `liveBroadcasts` use. `EmbedBuilderFactory.CreateVideoEmbed` links to the YouTube watch page and uses a thumbnail; recheck source before relying on these absences.
- The same scan found no YouTube Analytics API or Google `localizations` property use in Bot C# code. Recheck current source before relying on these absences.
