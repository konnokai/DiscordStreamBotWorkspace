---
name: Workspace Git submodules
description: Meta-repo decision, safe submodule setup, and pull-script verification limits.
---

# Workspace Git submodules

- Decision (2026-11-21): Keep the five repositories independent and use the private `konnokai/DiscordStreamBotWorkspace` meta repo to pin their commits. This preserves repository history and deployment units while recording a compatible set for shared contracts; see [[database-schema-ownership]].
- When wrapping existing clones, commit only the meta-repo shell files before running `git submodule add`. Staging child folders first records embedded repositories and makes `submodule add` fail with `already exists in the index`.
- Fresh checkout uses `git clone --recurse-submodules`. This was verified against the local meta repo on 2026-11-21; all five pinned repositories checked out.
- `git-pull-all.bat` reads submodule paths from `.gitmodules`, pulls the workspace, then runs `git pull --ff-only` in each child. On 2026-11-21, `cmd /c "echo.|git-pull-all.bat"` passed with five submodules successful and zero failures while all were already up to date.
- A new child commit does not update the parent gitlink. After advancing child repositories, update and commit the meta repo's gitlinks. Pulling children while the pins stay old makes the parent show a submodule commit mismatch.
- Verification limit (2026-11-21): the batch script was not tested with new remote commits or divergent child branches.
- When converting an existing workspace with independent clones, `git submodule init` plus `git submodule absorbgitdirs <paths...>` can move existing `.git` directories under the meta repo; initialize any missing child with `git submodule update --init <path>`. Verify each child's origin and status after conversion before syncing gitlinks.
- Workspace screenshots from OpenChamber are ignored at `.openchamber/screenshots/`. The frontend directory is `discord-stream-bot-frontend`; if a workspace child directory is renamed, also update consumers that keep a hard-coded repository-name list, including [[youtube-issue-monitor-workspace-roots]].
- On 2026-12-12, the local workspace was aligned with the meta repo and all five submodules were initialized. A one-commit-ahead `StreamRecordTools` checkout was preserved and later synced by updating the parent gitlink; no child commit was discarded.
- The frontend repo uses `.gitattributes` rule `graphify-out/graph.json merge=graphify`, matching Bot, Backend, and StreamRecordTools. Its `.gitignore` already excludes `/graphify-out/`; add the merge rule in the child repo, then sync the parent gitlink after the child commit.
- 2026-12-28 ship：Bot `master` merge commit `6d162d3` 與工作區 pin `12e52fd` 均已 push、臨時分支已刪、兩邊工作區乾淨。push 不等於部署，正式環境狀態需另行驗證。`git commit -F -` 可從 stdin 讀訊息，但 `git merge --no-ff -F -` 會報 `could not read file '-'`（exit 129），merge 訊息改用 `-m`。
