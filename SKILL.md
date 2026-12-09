---
name: teams-native-chat
description: Send text and explicit hyperlinks as the signed-in user to a selected Microsoft Teams chat using the Teams web client's native chat service and ego-browser. Use for direct Teams chat sending without Microsoft Graph or Power Automate webhooks. Supports person mentions in group chats. Does not support channel posts, attachments, or threaded replies.
---

# Teams native chat

Use the bundled `scripts/teams-native` CLI. It calls the authenticated Teams web worker's native chat service; authentication stays inside Teams. Do not copy browser tokens, cookies, or captured request headers into files or terminal output.

## Connect and select

Read the installed `ego-browser` skill and run `ego-browser skill` before operating its browser. Requires Python 3, `ego-browser`, and a work/school account signed in to Teams web. The native API adapter was verified on 2026-10-20; this is an internal interface, so Teams updates can break it. See [native-interface.md](references/native-interface.md) when diagnosing compatibility.

```bash
CLI="$HOME/.agents/skills/teams-native-chat/scripts/teams-native"
"$CLI" connect
"$CLI" status
"$CLI" chats --query '방 이름'
```

When installed elsewhere, use this skill's actual `scripts/teams-native` path.
`connect --space ID` resumes an existing agent-owned task space with Teams on `p1`. Reuse one task space for the user's goal. If the saved space is gone (ego restart), other commands return `TASK_SPACE_NOT_FOUND`; run `connect` once and it opens a new agent-owned space on the same profile. Never claim a user-owned space or bypass user control. If login/consent is needed, hand the browser to the user and resume after they finish.

Reading a room through the Teams web DOM: stay on `https://teams.cloud.microsoft/` and open the chat from the chat list. Do not open `teams.microsoft.com` deep links in `p1`; that leaves the native worker unattachable (`TEAMS_WORKER_NOT_READY`) until `connect` navigates back.

Check the reported account and exact room. `chats` searches Teams' synchronized local cache, not guaranteed complete server history. Use a known exact chat ID for older rooms absent from that list. `--chat-name` requires an exact unique name; ambiguous names fail. The reserved `48:notes` ID is the signed-in user's self-chat; `send` and `messages` both accept it.

## Read a room (read-only)

```bash
"$CLI" messages --chat-id 'EXACT_CHAT_ID' --limit 20
```

Returns the newest messages first (limit 1-50), sanitized inside the Teams worker: `id`, `time`, `author`, `authorMri`, plain `text` (HTML stripped, entities decoded), and mentioned MRIs. System and deleted messages are dropped. Raw HTML, tokens, and other properties never leave the worker. It never sends and writes no receipt. Print only what the task needs; message text is other people's data.

## Preview, send, verify

Before drafting into an ongoing conversation, read the room's messages since the user's last one (Teams web DOM in the same task space) and any linked source they reference, such as new ticket comments. Draft against the newest question, name the exact item the message is about, and leave out what the room already knows.

Keep each post short: one message per purpose (a file may go separately), a few lines with what changed, what the reader should do, and cautions. Leave background, history, and verification details out or in one line, and answer follow-up questions in replies instead of pre-empting them. Short does not mean unsupported: back each claim with measured evidence, like a lab note (what was measured, how many, the result as counts, rates, or before/after values, and the date), and state in one line what was not checked. Use numbers instead of words like "many" or "much faster". A reader check before sending should flag only what would make the reader act wrongly or get stuck, not nice-to-have detail.

### Korean post gate (mandatory before `--dry-run`)

A post that skips this gate is a failed send, even when the send itself passes.

1. Read the whole [humanize-korean-quick-rules.md](references/humanize-korean-quick-rules.md) (vendored from im-not-ai `humanize-korean`, MIT), not only its first section, and apply it. Rewrite only sentences that match a rule. Keep names, numbers, dates, IDs, link labels, and mention labels byte for byte, and keep the register and every hedge or "must". If the full `humanize-korean` skill is installed, its light route may run instead.
2. Use five lines or fewer for one purpose. Line 1 is the conclusion. The next lines give the cause, the current state, and one open point. Put other detail in Jira, or send it in a reply when someone asks.
3. Write for the room's readers (planners, team leads), not for developers. Leave out file names, constants, functions, and browser API terms (for example `opener`, `postMessage`) unless the reader must act on them.
4. Do not use a block of bullet lines (C-2), a comma after a connective ending (C-11), label layouts such as "수정안: / 확인:", or Markdown bold. Teams posts are plain text. Write short spoken sentences in the user's voice.
5. In the preview step, show the final draft and its line count. If it breaks rules 2–4, rewrite it before you send.

Example (root-cause post):

```text
Bad:  - LMS 창을 닫은 건 portalSessionSync.ts 코드예요. 메뉴 누를 때 opener가 없으면 …
      - 코드에 넣은 포털 주소가 … 인데, 오늘 보니 … (eight bullets, constants, a labeled fix section)
Good: 홍길동 팀장님 원인 봤어요 (A20-0000)
      LMS가 포털로 보내는 신호에 포털 주소가 옛 주소로 들어가 있어요
      주소가 달라서 신호가 포털에 안 닿았고 그래서 포털 세션이 연장이 안 됐어요
      주소를 새 도메인으로 바꿔야 할 것 같아요
      포털이 켜져 있는데 창이 닫힌 이유는 아직 못 찾았어요
```

If a sent post breaks the gate, edit it in place (see the revise steps below) instead of sending a second post.

The user must authorize the destination and message intent. Creating this skill does not authorize announcements to coworkers. Once the user clearly requests a send, do not ask for redundant confirmation. A test send belongs in a confirmed self-chat or an explicitly designated test room.

```bash
"$CLI" send --chat-id 'EXACT_CHAT_ID' --text-file /absolute/path/message.txt --dry-run
"$CLI" send --chat-id 'EXACT_CHAT_ID' --text-file /absolute/path/message.txt --execute
"$CLI" verify --chat-id 'EXACT_CHAT_ID' --message-id 'RETURNED_MESSAGE_ID'
```

Without `--execute`, `send` only previews. `--text` is supported; for multiline text use a UTF-8 file or `--text-file -` with stdin. Text is escaped as HTML, preserving line breaks. Limit: 20,000 UTF-8 bytes, a conservative CLI limit rather than a claimed Teams limit. Typing `@name` stays plain text.

Mentions: when a message asks or answers a specific person, add `--mention LABEL MEMBER` so they get notified. LABEL is exact text in the message (e.g. `홍길동 선임님`); MEMBER is part of a chat member's display name (e.g. `홍길동`). The member must appear among the chat's recent message senders; zero or multiple matches fail before sending (`MENTION_MEMBER_NOT_FOUND` / `AMBIGUOUS_MENTION_MEMBER`). The preview shows the resolved member and MRI. Self-chat (`48:notes`) has no roster, so mentions there fail before sending.

Jira issue keys must be clickable in work announcements. Resolve the issue's real URL from the current project's configuration or source; do not invent its hostname. Pass `--link 'A20-1234' 'https://your-site.atlassian.net/browse/A20-1234'` with the same label in the message text. Repeat `--link LABEL URL` for multiple links. It emits an escaped HTML anchor; Markdown link syntax and bare issue keys otherwise remain plain text. Only HTTP(S) URLs without embedded credentials are accepted. Include identical link options in preview and execution.

The script checks the connected account and live conversation, sends through the native no-retry transport once, and reads the message back. `PASS` with `verified:true` proves matching stored content and client message ID, not that recipients read it. Do not claim a deployment was independently verified when the user supplied that fact.

`SEND_OUTCOME_UNKNOWN` or `SEND_UNVERIFIED`: do not resend automatically. Check the room or use the returned message ID with `verify`. Local `~/.local/state/teams-native-chat/last-send.json` holds the last receipt, never tokens or message content. For an unknown result without a server message ID, inspect Teams before any retry. Login expiry, permission errors, interface drift, and browser-control problems must stay explicit failures.

The connected account is pinned until `connect` is run again. A different account/tenant fails before sending. Runtime state is private local data, never part of the repository; `TEAMS_NATIVE_STATE_DIR` can override its directory.

The CLI cannot delete. To delete your own message when the user asks, use Teams web in the same task space: scroll `#message-body-<id>` into view with its top visible, hover it, click the hover toolbar's More options (`[data-tid="message-actions-more"]`), then the `Delete this message` menu item. The room keeps a "This message has been deleted" placeholder, and `messages` stops listing it (verified 2026-12-03).

To revise a sent message, prefer editing it in place (no placeholder, mentions kept): hover it, click the toolbar's Edit (`[data-tid="message-hover-action-edit"]`), select the text after the mention with a DOM range (mention names contain a non-breaking space), `keyboard.paste({ text })` the replacement, then click `button[data-tid="newMessageCommands-send"]` (Done) with a locator click; a coordinate click on Done did not save. Confirm with `messages` that the text and mention match (verified 2026-12-03).

After all operations for the goal, close the task space:

```bash
"$CLI" close
```

This closes the CLI's browser task space without logging out. Next use starts with `connect`. Report the room, send result, and verification limits concisely; link this skill when it authorizes sending on the user's behalf.

## Checks

```bash
node --test scripts/core.test.mjs
python3 scripts/teams-native --help
```

Offline tests do not prove the current Teams client interface still works. Verify an intentional self-chat send after adapter changes, only within the user's authorization.

## Write in the user's voice

When the user asks to send "in my voice" (내 말투로), write the message from the local voice profile `voice/user-voice.md` in this skill directory. That directory is personal data and is gitignored; never commit it or copy it into the repository.

- No profile yet: read the user's own recent messages in the target room (Teams web DOM via the same task space, author name equals the connected account), save short verbatim samples plus traits to `voice/user-voice.md`, then draft.
- Update the profile when the user corrects the tone; keep samples short and free of other people's messages or personal data.
- Keep facts exact (ticket, environment, build, what was not verified) while matching the voice; tone never removes a limitation.
