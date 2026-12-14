---
name: muse-dashboard-cleanup
description: >
  Build two Muse Spaces: a Muse 仪表盘 (control-center dashboard) and a
  空间清理 (risk-graded cleanup tool). Trigger when the user asks for a Muse
  dashboard/control center, a space-cleanup or disk-cleanup tool, wants to see
  mail/memory/tasks/projects/services/spaces/files/skills in one page, or wants
  to review deletable files by risk instead of one by one in chat. Builds both
  spaces to the proven spec in references/ — single scrolling page, in-place
  viewing, swipe-to-delete, no page refreshes on actions.
license: Complete terms in LICENSE.txt
---

# Muse 仪表盘 + 空间清理

Build two fullstack Muse Spaces that work as a pair. Read
`references/dashboard-spec.md` and `references/cleanup-spec.md` before
building; they carry the full function checklist and the pitfalls already
paid for. Do not claim the result matches any reference video unless you
extracted its per-screen function list first.

## What to build

1. **Muse 仪表盘** — one vertically scrolling page, eight sections in this
   order: 邮件、项目、空间、任务、服务、技能、记忆、文件. Capsule tabs are
   sticky quick navigation only (strong-contrast highlight, scrollspy follows
   scrolling), never tab-by-tab page switching.
2. **空间清理** — risk-graded （无风险 / 谨慎） scan of the workspace with
   category accordions, per-item preview, trash-only deletion with second
   confirmation, and restore entries.

## Non-negotiable behavior

- Pure viewing （邮件全文、记忆/文件内容、技能说明、详情） expands **in place**:
  no page refresh, scroll position and fold state preserved, loading spinner
  with elapsed seconds and a cancel button.
- Copy-an-instruction buttons only for write/edit/delete/connect actions.
  Spaces cannot jump to each other — say so in the UI and give the shortest
  path via the space list instead of a dead button.
- Project/task actions （完成、暂停、恢复、删除） update the card in place,
  survive re-inventory, and never trigger a full-page re-scan. Delete is
  hidden behind swipe-left (direction-locked so vertical scrolling never
  triggers it), long-press, or the detail view; always second-confirm.
- System-default tasks and skills fold by default; only the user's own tasks
  and custom skills show expanded. Search auto-expands folded skills.
- Inventories count only currently existing spaces — residual history-version
  records of deleted spaces must never reappear.
- Cleanup safety: current versions of spaces are excluded from deletable
  lists and whitelist-blocked before any cleanup runs. Deletion goes to
  trash only, never permanent.
- Daily auto re-inventory (09:30 local) plus manual refresh; counts must
  match the unfolded lists.

## Verify before delivering

Click-test every checklist item in the references on a phone viewport:
scrollspy highlight, in-place view + cancel, swipe-delete vs scroll,
complete/pause/delete write-back, fold/search, cleanup preview → trash →
restore with a harmless test file. Report remaining differences honestly.
