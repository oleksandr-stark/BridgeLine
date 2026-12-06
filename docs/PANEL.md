# The panel

"The agent" below is whatever AI coding agent you use with the bridge (Claude Code, Codex, Gemini CLI...).

**Window → BridgeLine.jsx.** Top to bottom:

```
┌─────────────────────────────────────┐
│ BridgeLine v1.0.8                   │  version
│ Listening  |  read-only             │  status line
│ BridgeLine v1.0.6 is available: ... │  update notice (only when there is one)
│ [x] Listen   [ ] Allow changes      │
│ [Send selection]  [Undo last]       │
│ ┌─────────────────────────────────┐ │
│ │ note text                       │ │  note field
│ └─────────────────────────────────┘ │
│ [Send note]  [Open folder]          │
│ ┌─────────────────────────────────┐ │
│ │ log                             │ │  log
│ └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

## Status line

Shows whether the panel is listening and whether changes are allowed:
- `Listening | read-only`: the agent can read the project and render frames, but cannot change anything.
- `Listening | CHANGES ALLOWED`: the agent can also change the project.
- `Paused | ...`: **Listen** is off, commands are not picked up.
- `Running: <command>`: a command is being executed right now.

## Update notice

An orange line under the status line, only when there is something to update:
- `BridgeLine vX is available: ask your agent to update`: a newer release is on GitHub.
- `Files are at vX: reinstall the panel`: the files in the BridgeLine folder were updated, but the installed panel is older.
  Run `install.sh` / `install.ps1` and reopen the panel.

The panel does not go online. Your agent's client checks GitHub after a `ping` (at most once a day) and leaves a note in
the exchange folder that the panel reads. After you update and reopen the panel, the notice disappears with the next ping.

## Listen

Turns the connection on and off. While it is on, the panel checks for a new command from the agent: every 1.5 s while idle, every 300 ms for 30 s after each command (fewer script runs keep After Effects' hidden "modal dialog" bug away).
The setting is remembered between launches.

Turn it off when you want to be sure the agent does nothing in After Effects, for example while you work on another project.
The agent then gets a "not picked up" error and tells you.

If the panel stops answering although Listen is on, After Effects is usually stuck in a hidden "dialog is open" state
(an After Effects bug, seen on Windows after File > Project Settings): it runs no script at all, other scripts too.
The agent then wakes After Effects up by itself: AE shows "Cannot run a script while a modal dialog is waiting for
response" - click **OK** and ask the agent to try again (the second try brings the panel back). If no message appears,
reopen the panel (Window > BridgeLine.jsx).
The panel also restarts its checking by itself when you click it or move the mouse over it, and writes
"Polling restarted" in its log.

## Allow changes

Off by default, and **off again after every launch** of the panel. While it is off, only read commands work
(inspecting comps, layers, expressions, rendering frames to PNG).

Tick it when you have agreed with the agent on a change. Untick it again when you are done if you like.
Every change the agent makes is a separate undo step named `BridgeLine: <command>`, so **Edit → Undo** works as usual.

## Send selection

Saves what is selected in After Effects right now: the active comp, the time indicator position, selected layers,
properties and keyframes, and selected items in the Project panel. The agent reads it with `getNotes`.

When to use it: to point the agent at something without describing it. Select the layers or keys, press **Send selection**,
then write to the agent "look at what I sent".

The agent can also read the **current** selection at any moment (`activeState`), so for a quick question you can just
select something and ask "what is this?". The button is useful when you want to fix a selection and then keep working
in AE: the saved copy does not change when you click elsewhere.

## Note field + Send note

A text field for a comment about the current place in the project. **Send note** saves:
- the text;
- the active comp and the time indicator position;
- the selected layers.

Then the field is cleared. Notes pile up in a list until The agent reads them and clears them (`getNotes {"clear":true}`).

The agent does **not** see notes automatically. After sending, tell the agent "read my notes".

When to use it: collect edits while you watch the animation. Go to a moment, select a layer,
write "this should come in later" → **Send**, go to the next moment → another note... then ask the agent to go through all of them.
Every note knows its comp, time and layers, so you do not have to type timecodes.

## Undo last

The same as **Edit → Undo**: it undoes the last undo step, whether it was the agent's change or yours.
Handy when the panel is docked away from the menu.

## Open folder

Opens the exchange folder `~/Documents/bridgeline/` in Finder (on Windows: `Documents\bridgeline` in Explorer). There you find:
- rendered frames (`renders/`), previews (`previews/`), snapshots (`snapshots/`), dumps (`dumps/`);
- `log.txt`, the full log;
- `notes.json` and `selection.json` from the buttons above.

You can delete old render folders from there at any time.

## Log

The last lines of the log:
- `> command {...}`: a command arrived;
- `ok (120 ms)`: it worked;
- `! error text`: it failed (the agent gets the same message);
- `~ command: addressed to another project...`: the command was meant for another After Effects instance and was left for it.

The full log is `log.txt` in the exchange folder. When it grows over ~1 MB it is moved to `log.1.txt` (one old file is kept).
Each start writes a line with the BridgeLine, After Effects and system versions, and a failed command logs its full arguments:
that is what `aeb.py report` puts into a bug report.

## A typical session

1. Open and save your project, open the panel, **Listen** on.
2. Ask the agent something: "what is in the Main comp?", "why does this expression error?", "render frames at 2, 4 and 6 seconds".
3. For changes, the agent first reads the project and proposes a plan.
4. You agree → tick **Allow changes** → the agent makes the changes and checks them by reading back and rendering frames.
5. Not happy → **Undo last** or Edit → Undo, one step per command.
