---
screen: shell
rev: 0
status: draft (no frames, metrics or fixtures yet; becomes spec.md when they exist)
platforms: iphone, mac, web
uses: rail-tile, count-badge, tab-bar, glass-circle, glass-capsule, divider, history-buttons, popover-menu, focus-ring
---

# Shell

The frame every screen sits in: how the user moves between destinations, how pages stack, and how counts show on the way. On Mac and web this is the rail, the list column header's history buttons and the panel dividers. On iPhone it is the floating tab bar, per-tab page stacks and the system Back. Screens inside the frame (For you, Chats, the item detail) have their own specs.

Lengths are px on web and points on Apple. Rules below come from the design prototype's decision log; values without a token yet are listed under open points.

## Destinations

| destination | Mac and web rail | iPhone |
|---|---|---|
| Coordinator | avatar tile, top | tab 1 (root, no Back) |
| Pinned chats | avatar tiles under the Coordinator | Chats tab, "Pinned" section at the top |
| Projects | tile | More |
| For you | tile | tab 2 |
| Chats | tile (Rooms is a Chats tab, not a destination) | tab 3 |
| Channels | tile | More |
| Memories | tile | More |
| Boxes | tile | More |
| Search | tile | the detached search circle at the tab bar's end |
| Settings | tile, bottom | More, last |

## Rules

### SH-1 Rail shape
- rule: A fixed 82 wide column of destination tiles, the same width at every window width; it never resizes and has no divider. Content starts 52 below the window top. Each tile is 70 by 52, centred in the column; the active tile shows a 40 by 32 accent shape with radius 10, a white glyph and a medium-weight label in the primary text colour. Hover uses the same size and radius. Circles are used only for avatars (the Coordinator and pinned chats); every other destination is a rounded square. Labels sit 4 in from each side of the tile (62 of text) with letter-spacing -0.04em, so the longest fixed label, Coordinator, fits without an ellipsis in the fallback fonts too; pin labels longer than that end in an ellipsis.
- platforms: mac, web

### SH-2 Rail selection
- rule: Exactly one tile is active: the destination the user is in. A pinned chat opened from its rail tile is its own destination: its pin is the active tile, and the chat fills the width beside the rail with no Chats list (SH-15). When that pin is folded into "+N", the "+N" tile is active. Inside any other chat that is Chats; inside the Coordinator, only the Coordinator avatar. A pinned chat opened from the Chats list stays under Chats, with the list beside it; its avatar shows a secondary state, a 2 accent ring (on "+N" when folded), which goes while another destination (For you, Ops…) is on screen.
- platforms: mac, web

### SH-3 Pins
- rule: Up to 4 pinned chats show as avatar tiles under the Coordinator. With more than 4, the first 3 show and a "+N" tile opens a popover with the rest. The rail always fits the window: when it would overflow, pins fold into the "+N" tile one at a time, last first, until Search and Settings are on screen, and come back one at a time when there is room. The popover lists every folded pin. Height never removes the tile labels: they show at every window height, and only width takes them away (under 900 wide, SH-15). A taller window never shows fewer pins. The rail scrolls only when it still does not fit with every pin folded. On iPhone, the Chats tab opens with a "Pinned" section: the first 3 pins, then "More pinned (N)". The rail shows the same pins as the chat list's Pinned section, in their order: an archived pin and a pin to a chat this device does not know stay off the rail. A pin whose chat has been deleted stays in its place, greyed, and its menu offers Move pin and Unpin, so the user sees what went and decides. The "+N" popover is a menu: arrow keys, Home and End move through it, Esc closes it and returns focus to "+N", and it closes on a resize, a scroll of the rail, focus leaving it, or navigation.
- platforms: iphone, mac, web

### SH-4 Counts on destinations
- rule: One badge component for every count on an icon: 17 high, 11 semibold, a 2 ring in the surface colour behind it, its centre 2 right of and 1.5 above the glyph's top-right corner so it overlaps the corner and never covers the glyph. Amber means needs you; accent means unread or a total. An avatar carries up to two badges on its rim at 45 degrees: amber top-left, accent top-right. The same rule applies to the rail, the iPhone tab bar, the iPhone More rows (they carry the same counts as the matching rail tiles, Channels included) and header icons. With a count, a row's accessible name ends with it ("Channels, 3 unread").
- platforms: iphone, mac, web
- tokens: height.badge, badge.needs-you

### SH-5 iPhone tab bar
- rule: A floating glass capsule 62 tall, inset 20 each side and 18 above the screen bottom, radius 31, with 50 wide tab cells: Coordinator, For you, Chats, More. A detached 62 glass circle for Search sits at its trailing end. Content scrolls under it. It shows on tab roots and list sub-pages (mission, project, Settings, Integrations list) and hides on a chat, an item, a room, a channel, the file preview and viewer, and the Integrations detail. The keyboard hides it. The Coordinator tab keeps its message field above the bar. The native iPhone app uses the system floating tab bar (iOS 26) at the system's own sizes, with the system badge colours, so the sizes above and SH-4's amber and accent badges apply to the web app only; the tabs, the detached Search circle and the show and hide rule apply to both. Where the bar is hidden, a message bar sits 8 above the home indicator inset. The web app under 600 wide follows the same rule; there is no web-specific exception, so tabs inside a chat on web are a bug.
- platforms: iphone, web under 600 wide (SH-15)

### SH-6 iPhone page stacks and Back
- rule: Each tab keeps its own stack of pages. A pushed page keeps the tab it was opened from selected. Back is the system back: a bare 20 chevron in a 44 glass circle, 16 from the screen edge, no label, its accessible name naming the previous page ("Back to Mission"). It pops one page; swipe-back works the same. Long-press lists the stack, newest first, ending with the tab's first screen. There is no Forward and no back-to-root control. Re-tapping the selected tab pops its stack to the root, and at the root scrolls to the top. With reduced motion on, pushes, pops and the tab bar's show and hide happen without movement (a cut or a short fade), as every other animation does: it stops and shows its steady state. Web under 600 wide follows this rule (SH-15): the page header's back circle replaces the web's own Back button.
- platforms: iphone, web under 600 wide (SH-15)
- tokens: height.glass

### SH-7 iPhone bars and titles
- rule: Bars have no background and no divider; an 18 fade under the bar marks the scroll edge. Trailing actions: one action is a 44 glass circle; several share one glass capsule 44 tall with 36 icon cells and 18 icons; text never sits next to symbols. Tab roots use a large title. Pushed list screens use an inline-large title in the bar row, 12 after the back circle, 23 semibold, ending in an ellipsis before the trailing buttons.
- platforms: iphone
- tokens: height.glass

### SH-8 Mac and web history
- rule: One history stack for every navigation, link clicks included, capped at 50. Back and Forward sit at the top right of the list column header (on screens with no list column, in the page header), 28 hit areas with about 19 glyphs, disabled when there is nothing to go to. Switching a tab inside a screen is not a step; opening or closing a pane is. Each window, or browser tab, has its own stack; two windows never share one.

  On web the stack is the browser's own history: every step gets an address (SH-14), and the browser's Back and Forward walk it, so there is no separate cap. In a browser tab the list header has no Back and Forward; the browser's buttons and keys are the way back. The installed app window (display-mode standalone) has no browser buttons, so it shows the Mac's Back and Forward in the same place; they walk the same browser history, and the app keeps its own place in that history so each is disabled when there is nothing to go to. Exactly one pair shows at a time, in the header of what is on screen: the Chats list header on Chats; the Coordinator's own header in the Coordinator; the destination's own top bar on For you, Projects, Memories, Search and Ops; when the list and the page stack (SH-15), the open page's header, or the list header with no page open; and the top right of a not-found page. Under 600 wide, where the tab bar takes the destination switch, the top bar keeps only the pair.
- platforms: mac, web

### SH-9 Shortcuts
- rule: Shortcuts show in the rail tooltips and in a shortcut list, and every app ships the same set so they never drift apart:

  | keys | action |
  |---|---|
  | Cmd+1 | Coordinator |
  | Cmd+2 | Projects |
  | Cmd+3 | For you |
  | Cmd+4 | Chats |
  | Cmd+5 | Memories |
  | Cmd+6 | Boxes |
  | Cmd+K | Search |
  | Cmd+J | Go to a number |
  | Cmd+F | Find in this chat |
  | Shift+Cmd+F | Search all chats |
  | Cmd+N | New session |
  | Shift+Cmd+U | Jump to my last message |
  | Cmd+[ | Back |
  | Cmd+] | Forward |
  | Cmd+, | Settings |
  | Shift+Cmd+S | Show or hide the list column (the rail stays) |

  Ctrl replaces Cmd off a Mac. Boxes is the sixth destination, on Cmd+6; the menu item for Cmd+N reads "New session". The web app already ships Cmd/Ctrl+1 to 5, K, J, F, Shift+F, N and Shift+U with these meanings.

  Web in a browser tab keeps the browser's own keys. Alt+1 to 9 (Option on a Mac) jump between screens in place of Cmd/Ctrl+1 to 9, and web stops taking Cmd/Ctrl+1 to 5. Back and Forward are the browser's own (Cmd+[ and Cmd+] on a Mac), driving the SH-14 addresses. Cmd/Ctrl+, and Cmd/Ctrl+N stay the browser's (Chrome never passes Cmd/Ctrl+N to the page), so a tab has no Settings or New session shortcut; the New session button is the way in. The installed app window (display-mode standalone) takes the full table, Cmd/Ctrl+1 to 9, Cmd/Ctrl+, and Cmd/Ctrl+N included, as on the Mac. The rail tooltips and the shortcut list show the keys that work where they are shown.

  Alt and Option shortcuts match the physical key (KeyboardEvent.code, Digit1 to Digit9), not the character, because Option+digit types a symbol on a Mac (¡, ™, £). They do nothing while the focus is in a text field, so typing those symbols still works, and fire everywhere else. Known tradeoff: Chrome and Firefox on Linux switch browser tabs with Alt+1 to 8, and Matron takes those keys while it has focus. One rule on every platform wins over a Linux-only key set.
- platforms: mac, web

### SH-10 Panel dividers
- rule: Every boundary between a list and its detail is one draggable divider: the panel's 1 border is the line, with an 8 invisible hit area, a resize cursor, an accent line on hover and drag, double-click to reset and arrow keys when focused. The width is kept per screen and saved across reloads and new windows on every platform (SH-19). Lists stop at 280 (Projects navigation at 260); the neighbour never drops under 416. The rail and single-panel pages (Boxes, Files, Search) have no divider.
- platforms: mac, web

### SH-11 Glass
- rule: Every glass element (iPhone bar circles and capsules, the tab bar and search circle, message bars, toasts, menus and popovers, the segmented thumb, search fields) uses one material from the shared glass tokens. Edge refraction is an optional enhancement where the platform offers it.
- platforms: iphone, mac, web
- tokens: glass.tint-light, glass.tint-dark

### SH-12 Focus and landmarks
- rule: The rail is a navigation landmark named "Sections"; the active tile carries aria-current="page", and each tile's accessible name includes its counts. The rail takes one Tab stop and arrow keys move between tiles (roving focus); Home and End jump to the first and last tile. Switching destination moves focus to the new screen's heading and announces the screen. Back returns focus to the element that opened the page. A skip link, first in the tab order, jumps to the main content. Keyboard focus always shows a 2 accent ring (:focus-visible); a pointer click shows none. Sheets and popovers trap focus while open and return it on close.
- platforms: mac, web (iPhone: the system's VoiceOver order)
- tokens: accent.fill

### SH-13 Installed web app window
- rule: The installed app (home-screen app on a phone, app window on a desktop) adds the device safe-area insets to the tab bar's 18 bottom inset and to the top bar. The manifest gives a light and a dark theme colour, matching the window background, so the status bar follows the theme. Off a Mac, the rail drops the 52 top offset, which only clears the Mac window buttons, and starts at the normal top padding. Links to other sites open in the browser, never inside the app window. The manifest sets scope and start_url to the app's root, so links inside the app stay in it.
- platforms: web

### SH-14 Web addresses
- rule: Every destination has an address, and so does every open chat, item and mission; numbered things reuse /u/<user>/<number>. Switching a tab inside a screen replaces the address; opening or closing a pane pushes one (the same split as SH-8), so the browser's Back and Forward walk the SH-8 history. An address opened on load goes straight to its page, and one opened while signed out survives sign-in. An unknown number, or someone else's, shows a not-found page with a way back. The window title names the screen or item ("For you — Matron"), so browser history and tabs read well. A notification opens what it is about: an item notification opens the item, a chat notification the chat.
- platforms: web

### SH-15 Window widths
- rule: The Mac and web layout follows the window width alone, separate from the SH-3 height rule, in four steps:

  | width | navigation | list and item |
  |---|---|---|
  | 900 and up | full rail, labels at every height (SH-3) | side by side |
  | 778 to 899 | icons-only rail, same 82 width | side by side |
  | 600 to 777 | icons-only rail | stacked |
  | under 600 | the iPhone tab bar (SH-5) and page stacks (SH-6); no rail | stacked |

  The list column is the destination's own list: For you's list on For you, the projects on Projects, and so on. The chat list shows there only on Chats, so on any other destination the space beside the rail goes to that destination's list and page. The Coordinator and a pinned chat opened from its rail tile (SH-2) have no list column: they fill the width beside the rail, as in the Mac app.

  An icons-only rail keeps the names for screen readers and in the tooltips. Stacked means as on iPhone: the list fills the space, tapping a row slides the item in over it, and the page header's Back returns to the list with the row still in place. On web, opening the item pushes a browser history entry, so the browser's Back does the same as the header's; on Mac it is a step in the SH-8 stack. Resizing across a step keeps what is open: an open item fills the space when the window narrows, and the list comes back beside it when the window widens. Under 600 the tab bar is the only navigation chrome, so the web app's own phone header goes and a phone shows one header, not two. The installed web app follows the same steps, with the SH-13 insets. This moves today's web line, where the web app shows the list or the detail at 700 wide or less and the desktop layout from 701. The Mac steps apply only as far as the Mac window can be made narrow (see OP-10).

  Side panels on a chat (the task sidebar, SH-17, and the file preview, SH-16) sit beside the chat only where the chat keeps its 416 minimum, from 1100 wide up, and lie over the chat's right edge, with a shadow, below that. Nothing squeezes the chat under 416 to make room for a panel. The task sidebar lies over the chat only from 1000 to 1099; under 1000 it opens as a full-width tasks pane in the chat's place, with a ‹ back chevron to the chat, as the Mac does today, because at 1000 a 320 sidebar leaves 318 of chat (82 + 280 + 320 + 318), about a phone column, and less below that is a sliver (218 at 900). The file preview follows the same line: under 1000 a file tap opens the full viewer directly with Back to the chat (SH-16). One line for both panels.

  The stack line is the sum of the minimums: rail 82 + list 280 + detail 416 = 778. A change to any of them moves it.

  The Mac window's minimum width is 800. The Mac therefore shows only the top two steps: the full rail from 900, the icons-only rail from 800 to 899. It never stacks and never shows the tab bar; the lower two steps are web only.
- platforms: mac, web

### SH-16 File preview
- rule: Tapping a file chip, in a chat or on an item (the Coordinator, mission and project pages too), opens a preview of that file. The full viewer is one step further, behind Open. The preview shows the file's type badge, its name (ellipsis when long), its kind and size ("Markdown · 4 KB"; sizes use the platform's own size format everywhere in the app: on Apple the system file-size style, as in Finder; on web 1000-based KB, MB and GB), then Open and a close button (×), with the preview under them: the image itself, a PDF's first page, rendered Markdown or text, code, or the first rows of a table. Its form follows the SH-15 steps:
  - Wide enough to keep everything at its minimum (rail, the list at 280, the detail at 416 and the panel at 320): a panel on the right of the detail pane that takes its room from the list first, down to 280; then the panel narrows, never under 320. The detail keeps at least 416.
  - From 1000 to 1099: the same panel lies over the detail pane, on its right edge with a shadow, and the detail keeps its width. It sits beside the detail from 1100 wide up (the four minimums add up to 1098 with the 82 rail).
  - Under 1000 wide, and on iPhone: no preview step, the same line as the task sidebar's (SH-17), because a panel over the chat there leaves a sliver (218 at 900). The tap opens the full viewer directly, and the viewer's Back returns to the chat or item. A small screen has no room beside the chat for a preview to be useful.

  The panel is 380 wide to start and resizes from its left edge between 320 and 520, with the SH-10 divider behaviour; the width is kept as SH-19 says. Tapping another file swaps the contents in place. Esc closes the panel, except while the focus is in a text field, and focus returns to the chip. The panel is a complementary region named "File preview". A chip's accessible name says what a tap does: "Preview <name>" where a tap opens the preview, even for a file that could only be downloaded before; Download stays in the panel.

  With the task sidebar (SH-17) open, the preview opens on top of it, in the same slot: one panel at a time on the chat's right. The preview's header then starts with "‹ Tasks", which shows that the sidebar is underneath and goes back to it. Closing the preview (×, Esc or "‹ Tasks") brings the sidebar back as it was, with the same item open. Opening another chat, or switching destination, closes the preview; the sidebar stays open where it applies. This lets the user check a file a task points to and come back to the same place.
- platforms: iphone, mac, web

### SH-17 Task sidebar
- rule: A chat's tasks open in a sidebar on the chat's right. Tapping a task opens its detail inside the sidebar, in place of the list, with "‹ Tasks" at the top to go back to the list; the chat stays in view. The detail is the same as For you's item detail, so approvals, answers and replies all work from there, and acting on an item in the sidebar does not move For you's selection. The sidebar follows the SH-15 side panel rule: beside the chat from 1100 wide, lying over the chat's right edge from 1000 to 1099, and under 1000 a full-width tasks pane in the chat's place with a ‹ back chevron to the chat. In the Coordinator it behaves the same. Tapping the title of an item card in the chat's timeline opens that item in the same sidebar, so the user stays in the chat; the card's own buttons still act inline.

  On iPhone the tasks open only as a full-height sheet, from the tasks button; there is no swipe-left tasks page beside the chat. The sheet goes all the way up, leaving only the status bar inset at the top, with one grabber. A task opens inside the sheet in place of the list, with "‹ Tasks" to go back, and starts scrolled to its top.
- platforms: iphone, mac, web

### SH-18 Chat summary strip
- rule: A chat that has a summary shows it in a strip directly under the chat header (under the sub-agent strip when there is one). It starts collapsed to one line: a pin glyph, "Summary" and the first point. Tapping it opens the full list of points in place; tapping again collapses it. Chats with no summary show no strip. When find-in-chat is open, the find bar sits directly under the header and the strip moves below it.
- platforms: iphone, mac, web

### SH-19 Saved split widths
- rule: Every resizable split keeps the width the user gave it: the For you list and detail, the Chats list column, the file preview panel (320 to 520), the Tasks sidebar and the sub-chat pane. Each is saved per screen, survives reloads and new windows, and is shared by every window of the app. On open, the saved width is clamped to what the current width step allows (SH-15: the list at least 280, the neighbour at least 416, the panel's own bounds); the saved value itself is not changed by the clamp, so widening the window again brings the user's width back. Double-click on a divider resets that split to its default and forgets the saved width.
- platforms: mac, web

### SH-20 Screens the Apple apps draw themselves
- rule: Some screens exist only in the Apple apps and use the platform's own screen, so this spec and the prototype do not draw them: the app lock, the step-up approval sheet (Face ID or Touch ID), sign-in by QR code and by code, the share extension, voice mode (iPhone only), launch and the app icon, platform notifications, and file preview through QuickLook. The prototype marks each with a "Uses the Apple app's own screen" note in place of a drawing. The rules here still apply where they meet these screens: a file tap's steps (SH-16) decide when QuickLook opens, and the approval sheet's wording follows the item that asks for it.
- platforms: iphone, mac

## Open points

- OP-5 Android is out of this wave; the rules are written platform-neutral.
- OP-6 Values with no token yet: rail width 82, tile 70 by 52, active shape 40 by 32 and radius 10, rail top offset 52, tab bar height 62, insets 20 and 18, tab cell 50, capsule icon cell 36, inline-large title 23, bar fade 18, history hit area 28, rail label tracking -0.04em, divider hit area 8, list minimum 280, neighbour minimum 416, focus ring 2, file preview panel 380 (320 to 520). The neighbour minimum token must stay at or under 416: rail 82 + list 280 + neighbour fits at SH-15's 778 stack line only then, and a larger value moves that line.
- OP-9 What the app icon badge and the window title count. Today both count unread chats, while SH-4 makes needs-you the primary badge everywhere else. Options: needs-you, unread, or both. Leaning: needs-you on the icon badge and in the title, unread as a dot. A product call.
- OP-10 Closed: the Mac window's minimum width is 800 (SH-15).
- OP-12 "Mark as unread" does not sync. On web it is a local flag kept in the browser (not in the protocol), so another device or the Mac and iPhone apps never see it, and opening the chat clears it. Making it sync needs a server-side flag on the conversation (set and cleared like the read marker). Options: add the flag and have every client honour it, or keep it per device and say so in the menu. A question for the Apple side and the server.
- OP-13 Closed: under 1000 a file tap opens the full viewer directly, the same line as the task sidebar (SH-15, SH-16).

## Rev log

| rev | date | change |
|---|---|---|
| 0 | 2026-12-04 | Draft from the prototype's decision log; no frames yet. Same day: the rail fits the window and goes icon-only under 650 tall (was OP-7), iPhone More rows carry counts (was OP-8), web gaps from review added as SH-12 to SH-14 and in SH-6, SH-8, SH-9, SH-10 and OP-1, OP-3, OP-4, OP-9. Web shortcuts settled (was OP-3): Alt+digit in a browser tab, the full Cmd/Ctrl set in the installed window; no Cmd/Ctrl+N in a tab; the Linux Alt+digit clash accepted. Web widths settled (was OP-4) as SH-15: icons-only rail under 900, list and item stack under 760; neighbour minimum 420 to 416 so the three columns fit at 760. Reversed the short-window rule: the rail no longer drops its labels under 650 tall or to keep a pin on screen; it keeps them at every height, folds pins into "+N" and scrolls last. Labels go by width only (SH-15). SH-15 now covers Mac as well as web; the Mac window's minimum width is OP-10. Web at phone width settled (was OP-1): the iPhone tab bar under 600, so SH-15 has four width steps. File preview added as SH-16, from the prototype; where it squeezes is OP-11. File preview under 760 and on iPhone: the bottom sheet is dropped, a tap opens the full viewer directly. Web history settled (was OP-2): one history behind the browser's buttons, every screen and item with an address; no in-app Back and Forward in a browser tab, shown again in the installed window. From the web build: the list column is the destination's own list, the chat list only on Chats and the Coordinator (SH-15); one pair of Back and Forward per screen in the installed window (SH-8); rail pins match the chat list's Pinned section, with the "+N" menu's keys and the ring on "+N" (SH-2, SH-3). Rail labels get -0.04em letter-spacing so Coordinator fits (SH-1). File preview bands settled (was OP-11): from about 1100 wide, where all four minimums fit, the panel sits beside the detail and takes its room from the list first; below that, down to 760, it lies over the detail; the detail never goes under 416 (SH-16). File sizes are 1024-based, shown as KiB, MiB or GiB; a chip is named for what a tap does, "Preview <name>" (SH-16). Task sidebar added as SH-17 from the prototype: a task opens inside the sidebar with "‹ Tasks" back; on iPhone a full-height sheet. Side panels lie over the chat between 760 and about 1100 and never squeeze it under 416 (SH-15). The file preview opens on top of the task sidebar in the same slot, with "‹ Tasks" in its header; another chat closes the preview (SH-16). The Coordinator goes full width with no Chats list beside it, as on Mac; its Back and Forward sit in its own header (SH-15, SH-8). An item card's title in a chat opens the item in the Tasks sidebar (SH-17). Added OP-12: "Mark as unread" is per device on web and needs a server flag to sync. Chat summary strip added as SH-18: under the header, collapsed to one line by default, opening on tap; the find bar sits above it when open. Split widths saved per screen across reloads and new windows on every platform, clamped to the width step (SH-19; SH-10 and SH-16 point to it) Rail 82 wide at every width with 70 by 52 tiles; the stack line moves to 778 (82 + 280 + 416), side panels lie over the chat from 778 and sit beside it from about 1100. Platform answers: the Mac window's minimum is 800, so the Mac shows only the 900 and 800 to 899 steps (SH-15; closes OP-10). Tab bar rule confirmed for iPhone and web under 600, tabs hide in a chat, item, room and file, the message bar sits 8 above the home indicator (SH-5). A pinned chat opened from its tile is its own destination, full width with its pin active and no Chats list; a deleted chat's pin stays greyed with Move pin and Unpin (SH-2, SH-3, SH-15). The task sidebar lies over the chat only from 1000 to 1099 and is a full-width pane with a back chevron under 1000 (SH-15, SH-17); the file preview below 1000 is OP-13. OP-13 closed: under 1000 a file tap opens the full viewer, one line for both panels (SH-16). iPhone tasks only as a full-height sheet from the tasks button, no swipe page (SH-17). Sizes in the platform's own format, 1000-based KB and MB on web, replacing 1024-based KiB (SH-16). Cmd+6 Boxes as the sixth destination, Cmd+N "New session", Shift+Cmd+S hides the list only (SH-9). The native iPhone app uses the system iOS 26 tab bar with its own sizes and badge colours; the web keeps the 62 bar (SH-5). Apple-only screens listed as SH-20, not drawn: lock, step-up sheet, QR and code sign-in, share extension, voice mode on iPhone, launch and icon, platform notifications, QuickLook. |
