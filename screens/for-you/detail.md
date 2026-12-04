---
screen: for-you-detail
rev: 0
status: draft
prototype_build: ce009f08c4769f42e4a51d54dd468e8d9cbf00ff9ae5738c0fe1a7ccb5fc84cb
platforms: iphone, mac, web
uses: kind-glyph, status-pill, row-button, box-chip, row-menu
---

# For you: item detail

One item opened from For you: its header, title, facts, the thread, the answer buttons and the reply field. On iPhone it is a pushed page with a back button. On Mac and web it fills the pane beside the list (FY-16). On web narrower than 700, the list hides, the detail takes its place, and it gets the same back button as iPhone.

This is a draft (rev 0). It is not yet a `spec.md`, so the spec-stamp check does not read it, and it has no frames or metrics of its own. Only the `detail-question` state has a fixture and frames today. The other states below name the fixture they need. Rule ids are FD-n. Lengths are px on web and points on Apple. Colours are role names from `tokens/tokens.json`.

Each rule follows the prototype. A rule marked **app only** covers something the journal supports and the prototype does not show: comment-level options, multi-select, signed answers, a failed send. Those rules come from the current apps and need a design pass before rev 1.

## States

| id | fixture | platforms | themes | shows |
|---|---|---|---|---|
| detail-question | state-detail-question.json | iphone, mac, web | light, dark | question 106: body with two attachments, a reply from the user, the agent's answer, the two options after it, "Choice below" on the first message |
| detail-answered | to add | iphone, mac, web | light, dark | question 106 after "Split it out": "You chose: Split it out" on the first message, the answer as the user's message, no button row |
| detail-approval | to add | iphone, mac, web | light, dark | approval 101 waiting on the user: the approval card with Approve and Decline |
| detail-notice | to add | iphone, mac, web | light, dark | notice 105 with Seen |
| detail-task | to add | iphone, mac, web | light, dark | task 104 with Mark done |
| detail-working | to add | iphone, mac, web | light, dark | an item with the agent: the Stop circle above Send |
| detail-menu | to add | mac, web | light, dark | the header's More menu open on an open question |

## Rules

### FD-1 Header
- rule: Mac and web: the Back and Forward pair, the kind glyph at 14, "#N · Kind" semibold in the primary colour, the status pill, the age as "N min ago", then the More button at the right edge. iPhone: a glass bar with the back button, then a centred group of the glyph, "#N" (no kind word), the pill and the age as "N min", then More. When the iPhone bar is short of room the age drops first, then the pill shows its glyph only. Kind words: Question, Task, Decision, Approval (a consent request), To read (a notice). The age is the row's age (FY-7).
- states: detail-question, detail-approval, detail-notice
- tokens: type.meta, weight.semibold, text.primary, text.tertiary, height.glass, space.4, space.6, space.7
- measures: yes

### FD-2 Status pill
- rule: 24 high, 12 text, radius 12 (radius.card), the state's glyph then its words. Words: "Needs you" (open, waiting on the user), "To read" (an open notice), "With the agent", "Open", "Closed · <resolution>". Every state is tinted: its status colour as text over the same colour at 11% in light and 18% in dark. Needs you uses status.needs-you on status.needs-you-fill. The other fills have no token yet (OD-5).
- states: detail-question, detail-answered
- tokens: height.pill, radius.card, type.meta, status.needs-you, status.needs-you-fill, status.working, status.done
- pairs: status.needs-you/status.needs-you-fill
- measures: yes

### FD-3 Title
- rule: The item title in full, wrapping, never cut, semibold. 20 on Mac and web (type.page). 19 with a 24 line on iPhone. 8 above, 10 below.
- states: detail-question
- tokens: type.page, type.item-title, line.item-title, weight.semibold, text.primary, space.4, space.5
- pairs: text.primary/surface.page
- measures: yes

### FD-4 Facts
- rule: Labelled rows under the title, in this order: Mission, Origin, Owner, Sessions, Labels. Labels are 11, weight 500, letter-spacing 0.05em, upper case by style, tertiary. The label column is as wide as the widest label, plus a 10 gap, so every value starts on one edge.
  - Mission: the mission glyph inline at the value edge, then the number and the name. A long name may take two lines. The number comes before the name on Mac and web, and after it in the secondary colour on iPhone.
  - Origin: the box chip, then the conversation title.
  - Owner: shown only when the owner differs from the origin conversation's author.
  - Sessions: up to two linked conversations.
  - Labels: the item's labels.
  - A row with nothing to show is left out.
  - Owner and Sessions need server fields (protocol/needs.md, "For you item detail").
- states: detail-question
- tokens: type.label, type.meta, weight.medium, text.tertiary, text.primary, text.secondary, space.5, size.dot
- pairs: text.tertiary/surface.page
- measures: yes

### FD-5 Thread
- rule: The opening message (the item body) comes first, then every comment, oldest first. Each message has an author line: a 22 round avatar with the agent's initial, the name ("You" for the user), " · ", and the age ("14 min ago").
  - Agent messages sit left in a raised bubble (surface.raised with an inset 1 line.default), indented 29 from the title edge (avatar 22 plus 7).
  - The user's messages sit right in the own-bubble colour, with no avatar.
  - Bubbles have radius 14 and padding 5 by 10. A message row is at most 96% of the column.
  - Messages are 13 apart.
- states: detail-question
- tokens: surface.raised, surface.own-bubble, line.default, border.hair, type.body, type.meta, text.primary, text.tertiary
- pairs: text.primary/surface.raised, text.primary/surface.own-bubble
- measures: yes

### FD-6 Attachments
- rule: Files sit under their message, indented 29, as cards 176 wide. A card has a 104 high preview, then a type badge (10, weight 600: PNG, CSV, PDF …) and the size, then the name on one line with an ellipsis. A tap opens the file viewer, for every type.
- states: detail-question
- tokens: radius.card, surface.card, line.default, type.label, type.meta, weight.semibold
- measures: yes

### FD-7 Answer buttons follow the newest message
- rule: The item's buttons are ONE row after the last message of the thread, above the reply field, never under the opening message and never inside a bubble. Read first, then act.
  - The row's left edge is the bubble column (29 from the title edge), also when the last message is the user's own right-aligned reply. It has 10 above and below.
  - It scrolls with the thread and is never pinned.
  - When the thread has more than one message and a choice is pending, the first message (the one that posed it) carries a quiet "Choice below" marker. Once the user has answered, the marker reads "You chose: <answer>".
  - The list row shows the same buttons (FY-10).
- states: detail-question, detail-answered
- tokens: height.pill, radius.button, type.meta, type.label, weight.medium, text.tertiary, space.5, space.6
- measures: yes

### FD-8 What the row holds
- rule: The row's contents depend on the kind:
  - Question or decision: its options. The recommended one is filled (accent.fill with accent.on text) and the others are outlines (surface.card, accent text, 1 accent border). A null recommendation makes them all outlines, as FY-11.
  - Task: one filled "Mark done".
  - Notice: one filled "Seen". Tapping it closes the notice.
  - Approval: no row. The approval card is the message itself and keeps its own Approve (filled) and Decline (outline) footer, at the same 29 indent. A pending approval shows no thread.
  - Closed item: no row.
- states: detail-question, detail-task, detail-notice, detail-approval
- tokens: accent.fill, accent.on, surface.card, border.hair, radius.button
- pairs: accent.on/accent.fill, accent.fill/surface.card
- measures: yes

### FD-9 After a tap
- rule: The answer shows at once as the user's own message, and the row goes away. The first message's marker turns to "You chose: <answer>".
  - The tap does not close the item. It stays open, its pill reading "With the agent", until the agent closes it after acting on the answer; FD-13 then applies.
  - On iPhone, acting from the detail stays on the detail and shows a toast with Undo.
  - On Mac and web the view moves on to the next item.
  - Approval cards show their result in the footer: Approved, Declined, With the agent, Approved by the Coordinator, or Already answered or expired.
- states: detail-answered
- tokens: surface.own-bubble, shadow.float
- measures: no

### FD-10 Working
- rule: While the item is with the agent and the agent is working, a Stop circle with a running ring sits above the Send button. No text line is shown.
- states: detail-working
- tokens: status.working, height.send
- measures: yes

### FD-11 Reply field
- rule: A floating glass capsule, radius 28, at most 960 wide (the card width), with 8 margins. It holds attach, the text field, the microphone and a round Send button (accent fill).
  - The placeholder reads "Reply to <author>…", where the author is the item's author. On an approval it reads "Ask a question first…".
  - A 72 fade above the capsule lets the thread scroll under it.
  - A jump-to-latest arrow shows when the user has scrolled up.
  - The reply field stays on closed items.
- states: detail-question, detail-approval
- tokens: radius.glass, height.glass, height.send, glass.blur, shadow.glass, accent.fill, accent.on, space.4
- pairs: accent.on/accent.fill
- measures: yes

### FD-12 More menu
- rule: The menu items depend on the kind:
  - Question: Mark answered (once the user has replied), Dismiss.
  - Task: Mark done, Dismiss.
  - Decision: Reverse, Mark decided, Dismiss.
  - Approval: no Dismiss and no close while it is pending; the user answers it with its buttons. A notice has its Seen button.
  - Every open item then gets Move to mission…, Hand over…, and Copy link.
  - Dismiss is in status.failed.
  - A closed item offers Reopen.
  - The Mac and web menu is a solid surface with radius 9 (radius.chip). On iPhone the menu is glass.
- states: detail-menu
- tokens: radius.chip, radius.sheet, glass.blur, shadow.popover, status.failed, surface.card
- pairs: status.failed/surface.card
- measures: yes

### FD-13 Closed items
- rule: The pill reads "Closed · <resolution>" in its tint. There is no button row. The first message keeps "You chose: <answer>" when the item was answered by a tap. The reply field stays.
- states: detail-answered
- tokens: status.done
- measures: no

### FD-14 Order of blocks
- rule: Top to bottom: header, title, facts, the thread (or the approval card), the button row, then the reply field floating at the foot. No block ever sits above the title.
- states: detail-question, detail-approval
- tokens: space.5
- measures: no

### FD-15 More than one set of options
- rule: The journal lets a comment carry options of its own; the prototype has one set per item. Only the newest unanswered set is live, shown after the newest message as in FD-7. Each earlier set stays under the comment that posed it as a record: its chosen answer is filled and every other button is a disabled outline. A set that was never answered shows all its buttons as disabled outlines.
- states: none yet
- tokens: accent.fill, accent.on, surface.card, opacity.disabled
- measures: no

### FD-16 App only: answers that need more than a tap
- rule: These cases are not in the prototype:
  - Multi-select: the options show as tick boxes with "Select all" and a Send button. Send is off until the ticks differ from the last answer sent.
  - Signed answers: an answer that must be signed with the user's device key is signed in place on iPhone and Mac. Web cannot sign it, so the yes button stays visible but disabled, with this note under the row: "This needs your approval key. Answer it on your iPhone or Mac." On an approval only the yes answer is locked, and the note adds "or decline here".
  - A failed send: the chosen answer stays marked and can be retried, and a retry never answers twice.
- states: none yet
- tokens: type.meta, text.tertiary, accent.fill
- measures: no

## Open points

- OD-1 Decided: a tap posts the answer and the item waits for the agent to close it (FD-9), as the live journal does. The prototype closes it at once as "Answered: <answer>"; the prototype changes to match.
- OD-2 Decided: one live set (FD-15), following the approved prototype. Known gap: the current web detail keeps every comment's set tappable while the item is open; a web change brings it in line.
- OD-3 Owner and Sessions. The prototype shows Owner and Sessions, but the server carries neither field yet (protocol/needs.md).
- OD-4 Header age. Should the header show the filing age, as the frame does, or the latest activity? This is the same question as OP-6.
- OD-5 Values with no token yet:
  - pill fills for the states other than Needs you;
  - avatar 22 and bubble indent 29;
  - bubble radius 14 and padding 5 by 10;
  - message gap 13;
  - attachment card 176 by a 104 preview;
  - badge text 10;
  - reply field radius 28 (radius.glass is 22), its 960 maximum width (width.read is 760) and the 72 fade.

  The More menu's radius 9 is radius.chip, and the 10 gap is space.5.
- OD-6 Decided: no Dismiss on a pending approval (FD-12), matching FY-15 and the current web. The prototype's More menu offers it; the prototype changes to match.
- OD-7 Fixtures and frames. Every state except detail-question needs a fixture and frames before this becomes `screens/for-you-detail/spec.md` at rev 1.

## Rev log

| rev | date | change |
|---|---|---|
| 0 | 2026-12-04 | Draft from the prototype's item detail source and frames, with the app-only cases from the current web detail. OD-6 decided: no Dismiss on a pending approval. OD-1 decided: a tap waits for the agent to close the item |
