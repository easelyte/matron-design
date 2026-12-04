---
screen: shell
rev: 0
status: draft (no frames, metrics or fixtures yet; becomes spec.md when they exist)
platforms: iphone, mac, web
uses: rail-tile, count-badge, tab-bar, glass-circle, glass-capsule, divider, history-buttons, popover-menu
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
- rule: A fixed 64 wide column of destination tiles; it never resizes and has no divider. Content starts 52 below the window top. Each tile is 64 by 52; the active tile shows a 40 by 32 accent shape with radius 10, a white glyph and a medium-weight label in the primary text colour. Hover uses the same size and radius. Circles are used only for avatars (the Coordinator and pinned chats); every other destination is a rounded square.
- platforms: mac, web

### SH-2 Rail selection
- rule: Exactly one tile is active: the destination the user is in. Inside any chat, pinned or not, that is Chats; inside the Coordinator, only the Coordinator avatar. A chat that is open and also pinned shows a secondary state on its avatar, a 2 accent ring, with no tile.
- platforms: mac, web

### SH-3 Pins
- rule: Up to 4 pinned chats show as avatar tiles under the Coordinator. With more than 4, the first 3 show and a "+N" tile opens a popover with the rest. The rail always fits the window: when it would overflow, pins fold into the "+N" tile one at a time, last first, until Search and Settings are on screen, and come back one at a time when there is room. The popover lists every folded pin. On iPhone, the Chats tab opens with a "Pinned" section: the first 3 pins, then "More pinned (N)".
- platforms: iphone, mac, web

### SH-4 Counts on destinations
- rule: One badge component for every count on an icon: 17 high, 11 semibold, a 2 ring in the surface colour behind it, its centre 2 right of and 1.5 above the glyph's top-right corner so it overlaps the corner and never covers the glyph. Amber means needs you; accent means unread or a total. An avatar carries up to two badges on its rim at 45 degrees: amber top-left, accent top-right. The same rule applies to the rail, the iPhone tab bar and header icons.
- platforms: iphone, mac, web
- tokens: height.badge, badge.needs-you

### SH-5 iPhone tab bar
- rule: A floating glass capsule 62 tall, inset 20 each side and 18 above the screen bottom, radius 31, with 50 wide tab cells: Coordinator, For you, Chats, More. A detached 62 glass circle for Search sits at its trailing end. Content scrolls under it. It shows on tab roots and list sub-pages (mission, project, Settings, Integrations list) and hides on a chat, an item, a room, a channel, the file preview and viewer, and the Integrations detail. The keyboard hides it. The Coordinator tab keeps its message field above the bar.
- platforms: iphone

### SH-6 iPhone page stacks and Back
- rule: Each tab keeps its own stack of pages. A pushed page keeps the tab it was opened from selected. Back is the system back: a bare 20 chevron in a 44 glass circle, 16 from the screen edge, no label, its accessible name naming the previous page ("Back to Mission"). It pops one page; swipe-back works the same. Long-press lists the stack, newest first, ending with the tab's first screen. There is no Forward and no back-to-root control. Re-tapping the selected tab pops its stack to the root, and at the root scrolls to the top.
- platforms: iphone
- tokens: height.glass

### SH-7 iPhone bars and titles
- rule: Bars have no background and no divider; an 18 fade under the bar marks the scroll edge. Trailing actions: one action is a 44 glass circle; several share one glass capsule 44 tall with 36 icon cells and 18 icons; text never sits next to symbols. Tab roots use a large title. Pushed list screens use an inline-large title in the bar row, 12 after the back circle, 23 semibold, ending in an ellipsis before the trailing buttons.
- platforms: iphone
- tokens: height.glass

### SH-8 Mac and web history
- rule: One history stack for every navigation, link clicks included, capped at 50. Back and Forward sit at the top right of the list column header (on screens with no list column, in the page header), 28 hit areas with about 19 glyphs, disabled when there is nothing to go to. Switching a tab inside a screen is not a step; opening or closing a pane is.
- platforms: mac, web (web: see OP-2)

### SH-9 Shortcuts
- rule: Shortcuts show in the rail tooltips and work: Cmd+3 For you, Cmd+[ Back, Cmd+, Settings, Cmd+Shift+S shows or hides the list column.
- platforms: mac (web: see OP-3)

### SH-10 Panel dividers
- rule: Every boundary between a list and its detail is one draggable divider: the panel's 1 border is the line, with an 8 invisible hit area, a resize cursor, an accent line on hover and drag, double-click to reset and arrow keys when focused. The width is kept per screen for the session only. Lists stop at 280 (Projects navigation at 260); the neighbour never drops under 420. The rail and single-panel pages (Boxes, Files, Search) have no divider.
- platforms: mac, web

### SH-11 Glass
- rule: Every glass element (iPhone bar circles and capsules, the tab bar and search circle, message bars, toasts, menus and popovers, the segmented thumb, search fields) uses one material from the shared glass tokens. Edge refraction is an optional enhancement where the platform offers it.
- platforms: iphone, mac, web
- tokens: glass.tint-light, glass.tint-dark

## Open points

- OP-1 Web at phone width, including the installed app: the iPhone tab bar (SH-5, SH-6), or a narrow rail. Proposed: the tab bar below 600 wide.
- OP-2 Web history: whether the browser's Back and Forward drive the SH-8 stack (each screen gets an address), and whether web keeps its own arrows as well. Proposed: one stack behind the browser buttons; the in-app arrows on Mac only.
- OP-3 Web shortcuts: in Chrome, Cmd+1 to Cmd+9 switch browser tabs and Cmd+[ is the browser's Back. Proposed: Alt+1 to Alt+9 on web, and the browser's Back.
- OP-4 Web between 600 and 900 wide: an icon-only rail, or the list and detail stacking like iPhone. Proposed: icon-only rail; under 760 the list and detail stack.
- OP-5 Android is out of this wave; the rules are written platform-neutral.
- OP-6 Values with no token yet: rail width 64, tile 64 by 52, active shape 40 by 32 and radius 10, rail top offset 52, tab bar height 62, insets 20 and 18, tab cell 50, capsule icon cell 36, inline-large title 23, bar fade 18, history hit area 28, divider hit area 8, list minimum 280, neighbour minimum 420.
- OP-7 Short windows: under about 650 tall the rail overflows even with every pin folded (65 at 600 tall). Options: hide tile labels, shorter tiles, or let the rail scroll with Settings pinned at the bottom.
- OP-8 Counts in iPhone More: the Channels row shows no unread count while the Mac rail tile shows one. Proposed: More rows carry the same badges as the rail tiles (SH-4), and the More tab shows their total.

## Rev log

| rev | date | change |
|---|---|---|
| 0 | 2026-12-04 | Draft from the prototype's decision log; no frames yet |
