# Shell on Apple: mapping the design spec and tokens

For the maintainer of matron-apple. Sources: matron-design (`screens/shell/draft.md` rev 0, `tokens/tokens.json`, `generated/swift/MatronTokens.swift`) and the finished web version in matron-web (`src/journal/new/shell/`, and `SearchCapsule` in `src/journal/new/primitives/`). Rule ids (SH-n, OP-n) refer to the spec. Where the app already does something else, this doc does not decide: it lists a question at the end. Adding the token package and the light/dark adapter is covered in `screens/for-you/apple-mapping.md`, section 1.

## 1. Tokens for the shell

| spec value | token | Swift (`MatronMetrics`) |
|---|---|---|
| search field 32 on Mac and web | `height.control` | `heightControl = 32` |
| iPhone glass circle and capsule 44 (SH-6, SH-7) | `height.glass`, `radius.glass` | `heightGlass = 44`, `radiusGlass = 22` |
| search field radius | `radius.field` | `radiusField = 11` |
| count badge 17, ring 2, offset 2 by 1.5 (SH-4) | `height.badge`, `badge.ring`, `badge.offset-x/y` | `heightBadge`, `badgeRing`, `badgeOffsetX`, `badgeOffsetY` |
| glass material (SH-11) | `glass.blur`, `glass.tint-light/dark` | `glassBlur = 24`, `glassTintLightPercent`, `glassTintDarkPercent` |
| list column ideal | `width.list` | `widthList = 435` |

**Gaps (the OP-6 list).** No token yet for: rail width 82, tile 70 by 52, active shape 40 by 32 radius 10, rail top offset 52, tab bar height 62, its insets 20 and 18 and radius 31, tab cell 50, capsule icon cell 36, inline-large title 23, bar fade 18, history hit area 28, rail label tracking -0.04em, divider hit area 8, list minimum 280, neighbour minimum 416, focus ring 2, file preview 380 (320 to 520). Hard-code these behind named constants until the tokens land. Two near misses: `height.tab` is 56 and `height.tab-icon` 22, but SH-5 asks for a 62 bar with 50 cells, so check which one the bar should use before wiring it. The width steps (900, 778, 600) and the 1100 side-panel line are layout breakpoints, not tokens.

## 2. Widths: rail, steps, Mac window, iPad, iPhone

SH-15 picks the layout from the window width alone. The web reference is `shell-layout.ts` (`SHELL_RAIL_WIDTH = 82`, `SHELL_STACKED_MAX = 777`, `SHELL_PHONE_MAX = 599`).

| width | spec | Mac today | iPad today |
|---|---|---|---|
| 900 and up | rail with labels, list and item side by side | rail with labels (`MacNavColumn`, 72 wide) beside the list in one `NavigationSplitView` sidebar | split shell (`AppShellView+Split.swift`): `SplitNavColumn` 72, a fixed 400 or 472 list, the detail |
| 778 to 899 | icons-only rail, still 82, side by side; Mac: 800 to 899 | labels always show; window minimum 800 (settled) | split shell down to 700 |
| 600 to 777 | icons-only rail, list and item stacked (web only) | unreachable, by design | tab bar under 700 (`SplitShellRule.minWindowWidth`) |
| under 600 | iPhone tab bar (SH-5) and page stacks (SH-6) (web only on desktop) | unreachable, by design | tab bar |

**Mac window (OP-10, settled at 800).** The minimum is fixed, not content-sized: `MatronMacApp.swift` sets `.windowRootFrame(minSize: CGSize(width: 800, height: 600), idealSize: 1280 by 860)` with `.windowResizability(.contentMinSize)`. So today the Mac reaches the 900 step and the top of the icons-only step (800 to 899), never the stacked step or the tab bar. The column minimums are also off the spec: list 260 (`MacChatListView.sidebarWidths`, plus the 72 rail), detail 360 (`MacChatListView.detailMinWidth`) against the spec's 280 and 416. With the spec's numbers, rail 82 + list 280 + detail 416 = 778, so an 800 minimum still fits three columns. Settled: the minimum stays 800, so the Mac shows only the 900 and 800 to 899 steps.

**Rail shape (SH-1).** `MacNavColumn` draws 60 by 56 tiles, a 22 pt SF Symbol, a `.caption2` label, and a full-tile `accentColor` at 18% when selected. The spec wants an 82 column of 70 by 52 tiles, a 40 by 32 filled accent shape with radius 10 and a white glyph, the label in primary text at medium weight with -0.04em tracking, circles only for avatars. Labels hide below 900 window width only, never for height. The icons-only state keeps the label as `.help` and in the accessibility label. Content starts 52 below the window top; the unified toolbar already makes the title bar 52 (`MacCoordinatorToolbarPlaceholder` keeps it), so check the column's `.padding(.top, 8)` lands the first tile at 52.

**iPhone tab bar (SH-5).** `AppShellView.tabView` is the system `TabView` with `Tab` items Coordinator, For you, Conversations, More, and `Tab(role: .search)`. On iOS 26 the system already draws a floating glass bar with a detached search circle, which is SH-5's shape; its sizes (62 tall, 20 and 18 insets, 50 cells) are the system's, not ours. Settled: the native app keeps the system bar at its own sizes and badge colours; SH-5's sizes are for the web app. Visibility comes from `TabBarRule` (`Matron/App/TabBarRule.swift`): shown at a tab's root, hidden on anything pushed. SH-5 also shows it on list sub-pages (a mission, a project, Settings, the Integrations list), and hides it on a chat, an item, a room and a file, where a message bar sits 8 above the home indicator. See question 2.

## 3. Files that change

| matron-apple file | what changes |
|---|---|
| `MatronMac/Features/Nav/MacNavColumn.swift` | `MacNav` titles ("Conversations" becomes "Chats"), tile geometry and active shape (SH-1), one badge component (SH-4: amber needs-you, accent unread, 17 high, ring 2), icons-only mode below 900, pins capped with "+N" (SH-3), the ring on an open pin (SH-2), roving focus (SH-12). |
| `MatronMac/Features/Pins/MacPinViews.swift` | The "+N" popover as a menu (arrow keys, Home, End, Esc back to "+N"; closes on resize, rail scroll, focus loss, navigation). `MacPinMenu` stays as the tile's context menu. |
| `MatronMac/Features/ChatList/MacChatListView.swift` | `sidebarStack` and `showsNavColumnOnly`: which list sits beside the rail (SH-15). `sidebarWidths` and `detailMinWidth`: 280 and 416. `sidebarToolbar`: where Back and Forward sit (SH-8). |
| `MatronMac/Features/ChatList/MacWindowLiveViews.swift` | `MacNavColumnHost`: pass the window width so the rail knows its step. |
| `MatronMac/App/MatronMacApp.swift` | The window `minSize` (OP-10). |
| `MatronMac/Features/Nav/MacNavigationHistory.swift` | `MacHistoryToolbarItems`: placement and 28 hit areas. The stack itself (`capacity = 50`, per window) already matches SH-8. |
| `MatronMac/App/Commands.swift` | `ChatCommands.navShortcuts` and the Go menu (SH-9). |
| `MatronMac/Features/Chat/MacChatView.swift` | Side panels: `sideBySideMinWidth`, `chatColumnMinWidth = 380`, `sidePaneMinWidth = 340` move to SH-15's beside, over and cover bands. |
| `MatronMac/Features/Items/MacItemsPane.swift` | `MacItemsPaneChrome`: "‹ Tasks" instead of a bare chevron under the title "Tasks & decisions" (SH-17). |
| `MatronMac/Features/Media/MacMarkdownPreviewPanel.swift` | `MacMarkdownPreviewInspector` and `MacMarkdownPanelLayout` grow into the SH-16 file preview for every file type. |
| `MatronShared/Sources/DesignSystem/AttachmentFile.swift` | Chip accessible name "Preview <name>"; sizes stay in the system file-size style. |
| `MatronMac/Features/Search/MacSearchView.swift`, `ForYouSearchField` in `DecisionsListView.swift` | One shared field at `heightControl`, `radiusField`, sunken fill. |
| `Matron/App/AppShellView.swift`, `TabBarRule.swift` | Tab title "Chats", badge colours, bar visibility on list sub-pages. |
| `Matron/App/AppShellView+Split.swift`, `SplitShell.swift` | iPad, if SH-15 applies there (question 4). |
| `Matron/Features/Chat/ChatPager.swift`, `ChatView.swift` | iPhone tasks as a full-height sheet (SH-17). |
| `Matron/Features/Chat/FilePreviewSheet.swift`, `MarkdownPreviewSheet.swift` | iPhone: tap opens the full viewer as a page (SH-16). |

## 4. Behaviour to match

- **History arrows (SH-8, SH-13).** The Mac app is always a native window, so it always shows its own Back and Forward, like the installed web window and unlike a browser tab, which shows none and leaves the browser's buttons to do it. Web reference: `HistoryArrows.tsx` (`historySlot` picks the one header that carries the pair). *Mac today:* one stack per window (`MacNavigationHistory`, capped at 50), ⌘[ and ⌘] in the Go menu, mouse buttons 4 and 5 and trackpad swipes (`MacHistoryGestures.swift`). The arrows sit at the top left, right of the traffic lights (`MacHistoryToolbarItems`), and on full-width pages in the chat header (`MacCoordinatorPageHeaderCluster`). SH-8 puts them at the top right of the list column header, or the page header where there is no list. Opening or closing a pane is a step; switching a tab inside a screen is not. `MacChatPaneRoute` already treats panes as part of the place.
- **The list column (SH-15).** The column beside the rail is the destination's own list: For you's on For you, Projects' on Projects, and the Chats list only on Chats and the Coordinator. Web: `shellChatListShown`. *Mac today:* already destination lists for Conversations, For you, Memories and the Projects timeline; the Coordinator, pinned chats, Projects without the timeline and Boxes are full width with no list. *iPad today:* the opposite default, the Conversations list on every tab except For you, Search and the Projects timeline (`SplitShellRule.sidebarList`). See questions 4 and 5.
- **Pins (SH-2, SH-3).** Up to 4 pins as avatar tiles; with more, 3 show and a "+N" tile holds the rest. Pins fold into "+N" one at a time, last first, until Search and Settings fit; height never removes labels. Web: `pinsShownByCount` and `pinsShown` in `RailPins.tsx`. Inside any chat, pinned or not, the active tile is Chats; an open pinned chat gets a 2 accent ring on its avatar (or on "+N" when folded). *Mac today:* every pin is a tile (`MacNavColumn.entries`, the journal allows 5), no fold, selecting a pin makes the pin itself the active entry and opens it as a full-width page (`MacNav.desk`, `isChatPage`). Missing pins show greyed. Settled: SH-2 and SH-3 now follow the Mac here: a pin opened from its tile is the active entry, full width with no Chats list, and a deleted chat's pin stays greyed with Move pin and Unpin; what the Mac adds is the "+N" fold. *iPhone today:* `ChatListView.pinnedSection` lists every pin; SH-3 wants the first 3, then "More pinned (N)". See question 6.
- **Shortcuts (SH-9).** Same table on every app. *Mac today* (`Commands.swift`):

  | spec | Mac today |
  |---|---|
  | ⌘1 to ⌘5: Coordinator, Projects, For you, Chats, Memories | same, plus ⌘6 Boxes, now in the spec; web moves ⌘6 from Ops to Boxes |
  | ⌘K Search, ⌘J Go to a number | same (Go menu) |
  | ⌘F, ⇧⌘F, ⇧⌘U | same (⇧⌘U is local to `MacChatView`) |
  | ⌘N New session | ⌘N "New Chat" |
  | ⌘[ ⌘] Back, Forward | same |
  | ⌘, Settings | the system Settings window, not a rail destination |
  | ⇧⌘S show or hide the list column | "Toggle Sidebar" sets `.detailOnly`, which hides the whole sidebar column, and the rail lives in it |

  Extra on Mac, not in the spec: ⌃⌘1 to ⌃⌘9 for pins, ⇧⌘K slash command, ⌘R refresh, ⌥⇧⌘C copy as Markdown. The shortcut list in SH-9 is the menu bar on Mac; web has a sheet on "?" (`ShortcutSheet.tsx`). The rail tooltips should show the keys (today `.help` has the title only, except "Search (⌘K)"). See question 7.
- **Search capsule.** One component, two forms. Mac and web from 600 up: a flat field `heightControl` (32) tall, `radiusField`, sunken surface, a 2 accent ring on focus. iPhone: the 44 glass capsule (`heightGlass`, `radiusGlass`) with Cancel. Web: `SearchCapsule` (`variant: "field" | "glass"`) and `.mn_SearchCapsule_*` in `primitives.pcss`. *Mac today:* two hand-rolled copies, `MacSearchView` and `ForYouSearchField`, both padding 7 and 8, radius 6, `matronBubbleBot` fill and a separator stroke, so about 30 tall. Make one `MatronSearchField` in `MatronShared/Sources/DesignSystem/` and use it for both. *iPhone today:* system `.searchable` (`SearchTabView`, `DecisionsTabRoot`), which on iOS 26 is already the glass capsule; keep it.
- **File preview (SH-16).** A tap on a file chip opens a panel on the chat's or item's right: beside it from about 1100 window width (rail 82 + list 280 + detail 416 + panel 320 = 1098; the list gives way first, down to 280), over the detail's right edge with a shadow from 1000 to there, and no panel under 1000 or on iPhone, where the tap opens the full viewer with Back. Width 380 to start, 320 to 520, dragged from the left edge, kept for the session. Header: type badge, name, "Markdown · 4 KB", Open, ×. Esc closes it (not from a text field) and returns focus to the chip. The chip's name is "Preview <name>". *Mac today:* only `.md` files get a panel (`MacMarkdownPreviewInspector`: 480 ideal, 320 to 900, content minimum 360, beside when both fit, otherwise it covers the content without a shadow). Audio and video open `MacMediaPlayerSheet`; every other file goes to the default app (`MacAttachmentOpener`). *iPhone today:* `FilePreviewSheet` (QuickLook) and `MarkdownPreviewSheet` as sheets. *Sizes:* settled as the platform's own format: keep `ByteCountFormatter` with `.file` (1000-based, "4 KB", as Finder shows); web moves to 1000-based KB and MB. See question 8; the iPhone side is settled (question 9).
- **Task sidebar (SH-17).** A chat's tasks open on its right; a task opens inside in place of the list with "‹ Tasks" at the top; the detail is For you's item detail and does not move For you's selection. Bands: beside from 1100, over the chat from 1000 to 1099, and under 1000 a full-width tasks pane in the chat's place with a back chevron. *Mac today:* `MacItemsPane` in an `HSplitView` beside the chat when the detail is at least 740 (380 + 340 + 20), else it covers the chat with a back chevron; never an overlay. Moving the switch to 1000 window width and adding the 1000 to 1099 overlay is the change; the back-chevron pane is already the Mac's. Its push stack (`MacChatPaneRoute.items(path:)`) already matches "a task opens in place of the list".
- **Preview over the task sidebar (SH-16, option C).** With the task sidebar open, the file preview opens on top of it in the same slot, one panel at a time. Its header starts with "‹ Tasks"; ×, Esc or "‹ Tasks" bring the sidebar back with the same item open. Opening another chat or switching destination closes the preview and leaves the sidebar where it applies. *Mac today:* the markdown panel hangs off the whole detail column, outside the chat's pane slot, so with the tasks pane open it sits beside the pane rather than on it. Moving it into `MacChatPaneRoute` as a fourth case (with the tasks route kept underneath) fits the existing "one slot" model.
- **iPhone tasks sheet (SH-17).** A full-height sheet: up to the status bar inset only, one grabber, a task opening inside it with "‹ Tasks", scrolled to its top. In SwiftUI: `.presentationDetents([.large])`, `.presentationDragIndicator(.visible)`, and no second grabber or Done button drawn by the content. *iPhone today:* the tasks are a second page of `ChatPager` (swipe left from the chat). See question 10.

**Apple-only screens (SH-20).** Keep the app's own screens for the app lock, the step-up approval sheet, QR and code sign-in, the share extension, voice mode (iPhone only), launch and the app icon, platform notifications and QuickLook. The spec and the prototype do not draw them, so nothing in this mapping changes them; check only that each one's entry and exit points match the shell rules (for QuickLook, the SH-16 steps).

## 5. Suggested PR order

1. Tokens for the shell (section 1) and named constants for the OP-6 gaps.
2. Mac rail: tile shape, badges, Chats label, icons-only under 900.
3. Mac pins: fold into "+N", popover menu, ring.
4. Mac history placement and shortcut table, after questions 1 and 7.
5. Shared search field on Mac.
6. File preview for every type, then the side-panel bands for both panels, then option C.
7. iPhone: tab bar visibility and labels, Pinned section, tasks sheet, file viewer.

## Open questions for the Apple side

1. Answered: the Mac minimum stays 800; 800 to 899 is the icons-only rail, never stacked, never a tab bar (closes OP-10).
2. Answered: keep the system iOS 26 bar at its own sizes, with the system badge colours. SH-5's 62 bar, 50 cells and SH-4's amber and accent badges apply to the web app on iPhone only.
3. Answered: follow SH-5. The bar stays on list sub-pages (mission, project, Settings, Integrations) and hides on a chat, an item, a room and a file; the web under 600 follows the same rule.
4. iPad: the split shell starts at 700 with a fixed list width and the Conversations list on most tabs. Should iPad windows follow SH-15's steps and lists, or stay as they are (the spec says nothing about iPad)?
5. Decided: the Coordinator is full width with no list, as on Mac (SH-15 now says so); the Apple side may still ask for the list. Answered for pinned chats: full width with the pin active and no Chats list, as on Mac (SH-2, SH-15).
6. Answered: the Mac's way. A pin opens as its own active page; keep the "+N" fold; a deleted chat's pin stays greyed with Move pin and Unpin (SH-2, SH-3).
7. Answered: ⌘6 is Boxes, the sixth destination; ⌘N's menu item reads "New session"; ⇧⌘S hides the list column only, the rail stays (SH-9).
8. File preview on Mac: open every file type in the panel (QuickLook can render most), or keep the default app for some? Panel bounds 320 to 900 with ideal 480 today, 320 to 520 with 380 in the spec.
9. iPhone file tap: settled in SH-16, tried on a phone: a tap opens the full viewer directly as a page, with no sheet, and Back or Close returns to the chat or item. The only question is whether today's viewer can already be pushed as a page (QuickLook's `QLPreviewController` can be pushed onto a navigation stack) or `FilePreviewSheet` and `MarkdownPreviewSheet` need reworking.
10. Answered: the full-height sheet from the tasks button only; the swipe-left tasks page goes (SH-17).
11. Answered: the platform's own size format everywhere, so the Apple apps keep the system style (SH-16).
