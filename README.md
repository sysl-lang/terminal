# terminal

A terminal in a window: tabs, a shell in each, and links that open in the browser. Written in
[sysl](https://github.com/sysl-lang/sysl), with no C of its own, on
[`vterm`](https://github.com/sysl-lang/vterm) (the terminal),
[`syslui-terminal`](https://github.com/sysl-lang/syslui-terminal) (the view that draws it) and
[`syslui-sdl`](https://github.com/sysl-lang/syslui-sdl) (the window).

## Build

It needs sysl 0.23.0 and SDL 3 (`brew install sdl3`).

```
sysl build .
./terminal
```

| | |
|---|---|
| `terminal` | a login shell in the home directory |
| `terminal <directory>` | the same, started there |
| `terminal -e <program> [<argument>...]` | that program instead of a shell; its arguments go to it as they are, and no shell reads them |

The shell is `$SHELL`, or `/bin/sh` where that is not a program's full path.

## Keys

| | on a Mac | elsewhere |
|---|---|---|
| new tab, close tab | ⌘T, ⌘W | Ctrl-Shift-T, Ctrl-Shift-W |
| next tab, previous tab | ⇧⌘], ⇧⌘[ or Ctrl-Tab, Ctrl-Shift-Tab | Ctrl-Shift-], Ctrl-Shift-[ or Ctrl-Tab, Ctrl-Shift-Tab |
| tab 1 to 8, the last tab | ⌘1 to ⌘8, ⌘9 | Ctrl-Shift-1 to 8, Ctrl-Shift-9 |
| copy, paste | ⌘C, ⌘V | Ctrl-Shift-C, Ctrl-Shift-V |
| select everything, the scrollback too | ⌘A | Ctrl-Shift-A |
| find; older, newer | ⌘F; ⌘G, ⇧⌘G | Ctrl-Shift-F; Ctrl-Shift-G, and the Newer button |
| clear the scrollback | ⌘K | Ctrl-Shift-K |
| larger, smaller, usual text | ⌘+, ⌘-, ⌘0 | Ctrl-Shift-=, Ctrl-Shift--, Ctrl-Shift-0 |
| quit | ⌘Q | Ctrl-Shift-Q |
| scroll back a page, forward | Shift-PageUp, Shift-PageDown | the same |

Every other key is the program's. Drag to select, double-click for a word, triple-click for a line,
Shift and a click to extend; where a program has taken the mouse, hold Shift to take it back.

## Find

Every match is lit, in the scrollback and on the screen, and the one you are on is lit more strongly.
The search starts at the newest line and goes back; Return or Older goes further back, Newer forward,
and either goes round from the end. `2 of 7` counts from the newest, and the 7 grows while a long
scrollback is still being searched. Capitals count only when there is one in what you look for, and text
the window wrapped is found across the break.

What the program writes meanwhile is found too. Escape, or going to another tab, puts the bar away.
Opened again, it has what you last looked for, selected, so typing replaces it.

While you type there, select all, copy, cut, paste, undo and redo are the field's and not the
terminal's: ⌘ with A, C, X, V and Z on a Mac, Ctrl elsewhere.

## Links

Point at an address and it is underlined, and **where it really goes** is shown at the bottom of the
window: a program can give a link any text it likes. A click opens it in the browser. Where the program
has taken the mouse, ⌘-click does (Ctrl elsewhere).

Only `http`, `https` and `mailto` addresses are opened. The system's opener (`open`, or `xdg-open`) is
started with the address as its one argument; no shell sees it.

## What asks first

- Closing a tab, or quitting, while a program is running in it.
- Pasting text with a line end in it, into a program that did not ask to be told of pastes. It would run
  each line as it came. Escape sequences and other control characters are taken out of every paste.

A tab closes when its shell ends. If the shell failed the tab stays, saying how, until Return or Close.
A shell passes on the result of its last command, so leaving one just after a command that failed
counts.

**What a program writes cannot open a link, read or write the clipboard, or type at the shell.**

## Settings

`~/Library/Application Support/sysl-terminal/settings` on a Mac, `~/.config/sysl-terminal/settings` on
Linux; `terminal --help` prints the place. It is read when the terminal starts, and need not exist.

```
# name = value, a line each
font = Menlo
size = 13
scrollback = 10000
option_as_meta = no
wheel_arrows = yes
theme = system
```

| | default | |
|---|---|---|
| `font` | the first of Menlo, SF Mono and the usual Linux ones that is there | a monospaced font's file name without its ending, or a font file's full path |
| `size` | `13` | points, 6 to 72 |
| `scrollback` | `10000` | lines kept in each tab, 0 to 1000000 |
| `option_as_meta` | `no` | Option (Alt) is a Meta key; otherwise it types accents |
| `wheel_arrows` | `yes` | the wheel sends arrow keys to a full-screen program that did not ask for the mouse, such as `less` |
| `theme` | `system` | `system`, `light` or `dark` |

A line that is wrong is reported when the terminal starts, and only its own setting stays at the
default.

What the font lacks, Chinese, Japanese and Korean, symbols and emoji, is drawn from the system's fonts.

## At rest

The window sleeps until a program writes, in any tab, or somebody does something. A tab behind is read
as it is written to, so a program there never waits to be looked at.

## Not yet

- **A program that writes short lines without end, such as `yes`, makes the window slow to answer**:
  Ctrl-C stops it, but may take a second or so.
- **The cursor does not blink**, whatever a program asks for.
- **Arabic and the Indic scripts are not shaped**: their letters stand apart.
- **A shell counts as running a program when it has any child**: a job in the background asks before
  closing, and so does a prompt that keeps a helper running.
- The shell is read from `$SHELL` and not from the account.

## Tests

`sysl test .` — everything but the window itself, with no screen: tabs, titles, settings, links, pastes
and what is asked, driven with real shells.

## Licence

ISC — see `LICENSE`.
