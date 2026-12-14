# Muse 仪表盘 spec

## Layout
- Single vertically scrolling page; capsule tabs are a sticky quick-nav bar
  that smooth-scrolls to sections and highlights the current one (scrollspy,
  strong-contrast fill + bold + outline; dark mode equally clear). Sticky
  bar z-index above all cards with opaque background; generous bottom
  padding so cards never cover the tabs.
- Header: real user avatar + name, re-inventory button + last inventory
  time, four overview cards （未读邮件、进行中项目、定时任务、技能总数） that
  scroll to their sections.
- Sections in order: 邮件、项目、空间、任务、服务、技能、记忆、文件.

## Sections
- 邮件： unread count, latest unread list, search, expand full text in place.
- 项目： status pill, description, linked task count; actions 详情 / 暂停 /
  恢复 / 结束 / 重开 / 复制：推进 in one row with short labels; delete hidden
  behind swipe-left / long-press / detail, second-confirm, writes back
  immediately and survives re-inventory (tombstone deleted items).
- 空间： type, description, size/update time where available; only currently
  existing spaces (never residual records of deleted ones). No jump to other
  spaces exists — copy-instruction only, with the shortest path stated.
- 任务： user's own scheduled tasks expanded （详情 / 暂停 / 恢复 / 结束 /
  删除）; system-default tasks (hourly Feed jobs, heartbeat) folded into one
  group with count. Actions update in place; ending disables + marks ended
  (recoverable), deleting truly removes the job after second confirm.
- 服务： connected services with status, unfolded.
- 技能： custom skills expanded, system skills folded with count; search box
  always visible and auto-expands folded skills on input.
- 记忆： memory items, view content in place with loading + cancel.
- 文件： size / update time / purpose, view in place.

## Interaction rules
- Viewing never refreshes the page; preserve scroll, expansion, fold state
  (persist fold state). Loading shows spinner + elapsed seconds + cancel;
  cancelling restores the prior state (background read may finish into
  cache, never auto-expands).
- Mutations show 处理中 on the card, update in place, failure note stays on
  the card with state unchanged. Never auto-trigger full re-inventory after
  an action.
- Swipe-left delete: direction lock first — horizontal ≥24px within 30° of
  horizontal locks the swipe; vertical-first releases to page scroll and
  that touch never triggers delete. Damped follow, release before half
  snaps back, tap elsewhere / scroll closes, one card open at a time.
- Daily auto re-inventory 09:30 local + manual refresh; overview counts
  computed from the actual lists so they always match.
