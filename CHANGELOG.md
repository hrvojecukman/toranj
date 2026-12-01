# Changelog

All notable changes to Toranj. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- Chat (desktop and phone): a message sent while Claude is busy shows right away, marked Queued, and stays once Claude reads it mid-turn.
- Chat (desktop and phone): Claude's status line turns green once it finishes ("Brewed for 23m 58s"); before, it could stay orange.
- Recently closed: Claude conversations whose terminal closed (or whose Claude exited) are listed in the sidebar with their project icon and title, and in ⌘K. Click one to continue it with `claude --resume`; if it is still open somewhere, Toranj switches to it or offers to move it in instead.
- ⌘1–9 opens the groups and projects in sidebar order (each header shows its number); terminals moved to ⌃1–9.
- The back/forward keys are configurable (Settings → Keyboard): ⌘[ ⌘], ⌘← ⌘→, ⌥⌘← ⌥⌘→ or ⌃⌘← ⌃⌘→.
- Back and forward: ⌘[ returns to the terminal (or overview) you came from, after a dock card, ⌘U, the sidebar or a click on another pane; ⌘] goes forward again. On a Croatian keyboard these are ⌘Š and ⌘Đ. The mouse's back/forward buttons work too.
- Quick open: when a card comes up in the dock, a bar counts down (10 s by default) and one press of Space opens that terminal. While it counts, 1–9 answers a waiting question right from the card, and the card is bigger; afterwards it shrinks back and stays, and ⌥1–9 still answers. The time (or off) and the key are in Settings. The newest card (waiting or finished) comes to the front for its countdown, which always runs its full time; a key pressed within a second of other typing goes to the terminal as usual.
- Use Toranj from your phone (Settings → Phone). A web app you add to your Home Screen shows every terminal's status, answers Claude's questions with a tap, shows a terminal and types into it, opens new terminals (including continuing a conversation), and sends push notifications when an agent finishes, waits for you or stops with an error (optionally only when nobody is at the Mac). It is reached through Tailscale: only devices signed in with the Mac owner's Tailscale account get through, never from the internet, and each phone pairs once with a single-use code. Notifications are encrypted for the phone and sent straight from the Mac.
- Chat view shows what Claude runs: each tool call is one line (e.g. "Bash · Deploy functions to staging"); click it for the command and its output, each with Copy. While Claude works, the line above the message box names the running call and how long it has run; click it to open that call. The phone's Chat shows the same.
- Chat view keeps what Claude Code shows around its input box, live from the terminal: the status line ("Catapulting… 4m 30s · 639 tokens", "Waiting for 1 background agent") above the message box, and below it the mode, background tasks, agents and monitors, in their colors.
- Chat view shows questions it can't read as a plain prompt (multiple choice, free text) as they appear in the terminal, live and in color, with a button per numbered option and ↑ ↓ Enter Esc.
- Collapsible sidebar (⌘B, or the button next to ⚙): only the project icons stay, larger, with a dot for the most urgent state (waiting, error, done, running) and a ring around the current project. Groups stay visible as tinted boxes with a short label ("Group 1" → G1).
- Settings → Appearance: a separate text size for the chat's message box.
- Chat view for Claude terminals (⌘J, or Chat in the terminal's footer): the whole pane shows the conversation as messages, each with Copy; quotes and code blocks get their own Copy, and hovering a paragraph offers one too, so a reply Claude drafted for someone is one click away. The message box is Claude's own input, live: every key goes to Claude and the box shows what its input holds, so slash commands and @ files (their list shows above the box), Tab, suggestions, history, ⌃V images, ⇧Enter, ⌃C and Esc all work as in the terminal; ↓ manages background agents, and opening one shows the terminal (where its conversation is) until ⌘J. A click anywhere in the chat puts the cursor in the box. Answer Claude's questions with a click, and ⌘J goes back to the terminal. Settings → Appearance sets which view Claude terminals start in; ⌘J on a terminal overrides that for it and is remembered.
- Phone: a Chat view for Claude terminals shows the conversation as messages, each with a Copy button (and one per code block); touch and hold selects part of one. The Terminal view stays a tap away, keeps a selection while it updates, has a "Select terminal text" sheet with Copy all, and an adjustable text size.
- Phone: the Chat view shows what Claude Code shows around its input, read from the terminal: its status line, the mode, background tasks and agents under the message box, its suggested prompt (tap to use it), and dialogs that aren't plain prompts (multiple choice, /usage) as on screen, with buttons for their options and the keys they name.
- Phone: what's copied on the Mac (an agent's `pbcopy` or `/copy`, or anything you copy there) shows up as a bar with one-tap Copy, so it lands on the phone's clipboard too. The clipboard button on the home screen shows it in full.
- Phone: attach photos and files to a message (the paperclip). Photos are scaled down on the phone, saved on the Mac for three days, and handed to Claude the way a dropped file is, so images arrive as images.
- New terminal can continue a Claude conversation: with `claude` chosen, it lists the folder's recent conversations (title and when), and picking one runs `claude --resume <id>`. Conversations open in a running Claude are left out.

### Fixed
- Chat: Copy on a message no longer says "Couldn’t copy" now and then (the web view refused the write when the click came from a pane without focus); it goes through the Mac's clipboard.
- Only one Toranj runs at a time: opening it again (another copy, a notification click) brings the open window to the front instead of starting a second copy that showed no groups and every terminal as outside.
- Clicking into a terminal could copy a word or a stray character and replace your clipboard ("Copied"). Only a real mouse selection copies now; copies a program makes on its own (e.g. Claude's /copy) still work.
- Dark project icons on transparency (a black logo) were invisible in the dark sidebar; they now get a light backdrop. Icons that aren't square are no longer cropped.
- A question answered from the dock or the phone no longer leaves the terminal "waiting" (and its card up) while Claude works on the approved step; it shows as running until a new question comes.
- Answering from the dock failed with "the question changed" on Claude prompts that count down ("…automatically block this request in 1:48").
- ⌘-click on a link in a terminal opens it in your browser again (plain URLs and the links Claude prints).
- Text couldn't be selected in a shell after Claude (or another program) exited without turning mouse reporting off. Toranj now turns it off once the pane is back at a shell prompt.
- Selecting text shows a short "Copied" in the pane, since a mouse selection goes straight to the clipboard.

### Changed
- Side by side, each terminal's header shows its project's icon and name; the window header no longer names the focused project, which read as if it were the top-left terminal.
- Phone: a redesigned terminal screen: a compact header, a round Send button, Enter adds a new line (Send sends), a menu for less-used actions, and larger touch targets throughout.
- New terminal lists workspaces (VS Code workspaces and whole folders) and projects in two labelled sections, with each workspace's folders on one line.

## [0.1.1] - 2026-11-17

### Fixed
- New terminals didn't start their command (e.g. `claude`) and showed "no such session" (regression in 0.1.0).

### Changed
- On launch, Toranj opens the terminal you last had on screen, or the Overview, instead of the first project by name.

### Added
- New terminal lists your VS Code workspaces (`*.code-workspace` next to your projects): it opens in the workspace's first folder and starts `claude` with `--add-dir` for the others, so the agent sees exactly the workspace's folders. The folder entry is now labelled "whole folder".
- Resize panes: drag the line between two terminals (double-click it to even them out). Each row sizes its own panes, and rows their heights. An even split snaps into place, with a tap on a Force Touch trackpad. Sizes are kept per project or group.
- Groups stand out: in the sidebar a group is one tinted box, and on the Overview a group's project cards sit together under its name (click anywhere in the box to see all its terminals). Clicking a project in the sidebar opens it (inside a group, in the group's grid).
- Close a project's terminals (or a whole group's) from its right-click menu.
- New terminal can open a whole workspace: a folder holding several projects (e.g. an app, its backend and website) is offered as "<folder> · whole folder · N projects", so the agent gets all of them as context. In the sidebar it joins the folder's group as "All projects".

## [0.1.0] - 2026-11-17

First public release: one window for all your coding agents, with statuses, notifications, the waiting dock, workspaces and grids, drag to group and reorder, project icons, a Claude Code status line, and signed, notarized builds.

[Unreleased]: https://github.com/hrvojecukman/toranj/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/hrvojecukman/toranj/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/hrvojecukman/toranj/releases/tag/v0.1.0
