---
name: YouTube Issue Monitor workspace roots
description: The repository-name allowlist used when capturing workspace snapshots.
---

# YouTube Issue Monitor workspace roots

- `WorkspaceFiles.RepositoryNames` is an explicit list of workspace child directories to hash. If a child directory is renamed, update this list too; missing listed directories are skipped, so an old name can silently exclude a repository from the snapshot fingerprint.
- On 2026-12-12, the frontend directory was renamed to `discord-stream-bot-frontend`; the allowlist was updated from `auto-discord-ytmember-checker`. `dotnet test YouTubeIssueMonitor.slnx -c Release` passed (85 passed, 9 skipped, 0 failed) after the change.
