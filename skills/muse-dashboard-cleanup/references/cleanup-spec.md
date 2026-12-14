# 空间清理 spec

## Purpose
Risk-graded review of deletable workspace files so the user never has to
confirm files one by one in chat.

## Categories (no-risk first, then caution)
- 无风险： 空间历史版本、空间审计截图、pip 下载缓存、模型文件缓存、
  Bun 运行时缓存、回收站遗留. Categories verified absent show 0 / 未发现，
  never invented numbers.
- 谨慎： 媒体库视频素材、媒体库图片素材、AI 生成视频、AI 生成图片、
  近期上传图片. Extra invented categories (npm cache, thumbnails…) go last
  and are marked 额外.

## Safety (hard rules)
- Current versions of spaces — including a static space's only version —
  are excluded from deletable lists and whitelist-blocked again before
  cleanup runs. Listing a live space as safe-to-delete is the worst bug
  this tool can have.
- Caution items require per-item preview before they can be checked;
  viewed state persists.
- Deletion is trash-only with second confirmation; restore entries exist;
  cleanup record + cumulative freed size shown; scan scope stated.

## UI
- Search, sort, >10MB filter, collapsed categories, per-item preview
  (video = cover if playback unavailable, say so), rescan button.
- Verify end to end with a harmless test file: rescan → trash → restore,
  before claiming it works.
