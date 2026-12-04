# RaidForge: Unbreakable Raid Automation

**Problem statement:** PS-WEB-02, Web & Applications (Clash of Clans visual raid automation engine)
**Team:** [Team name] · [Member 1] · [Member 2] · [Member 3]

RaidForge is a visual workflow engine for raid routines. You draw a routine from blocks, fixate it, and queue it. The engine writes a durable journal after every step, so a dropped connection, a "Connection Lost" popup or a restarted server never repeats finished work and never spends gems twice.

> **Important:** this is a prototype. The game, its bases, loot and popups are **simulated**. The reliability logic (journal, ledger keys, screen check, resume) is real. See [Limitations](#limitations).

---

## Quick start

There is nothing to install.

1. Download `RaidForge___Unbreakable_Raid_Automation.html`.
2. Double-click it to open it in a modern browser (Chrome, Edge, Firefox or Safari).
3. Press **Fixate & queue**.

No server, build step or dependencies. Fonts load from Google Fonts when you are online; offline, the page falls back to system fonts.

---

## What you see on screen

| Area | What it does |
|---|---|
| **Workflow canvas** | Your routine as a row of blocks. Blocks show *done* or *running* badges as the engine works. |
| **Raid progress** | One circle per raid. Green means complete, outlined means current. |
| **Break it on purpose** | Buttons that inject failures (see below). |
| **Activity log** | A plain-language timeline of everything the engine does and recovers from. |
| **Durable journal** | The live saved state: current raid, next step, ledger keys, gems spent, recoveries. |
| **Live game screen** | A simulated phone showing the village, search, scouted base, battle and results. |
| **Proof panel** | Three checks that prove nothing was repeated. |
| **Engine / Network pills** | Header status: Idle, Running, Recovering, Server offline, Booting from journal, Finished. |

---

## The blocks

The default routine matches the problem statement:

| # | Block | What it does | Settings |
|---|---|---|---|
| 1 | 🛡️ Verify Army & Spells Ready | Waits until the army is at 100%. | none |
| 2 | 🔍 Search for Match | Finds a new base. | none |
| 3 | 🔀 Condition | If loot is above the limit and the base is dead, run the saved deployment (battle). Otherwise click **Next** and search again. | loot above (default 800k), dead base on or off |
| 4 | 🏠 Return Home & Retrain Army | Goes home and retrains. Optional gem boost. | boost with gems, once per raid |
| 5 | 🧱 Dump Excess Loot into Walls | Moves gold above a floor into walls. | keep gold (default 600k) |
| 6 | 🔁 Loop for N Raids | Repeats the routine. | raids (default 10) |

**Editing:** use **Add block** to append a block, **←** and **→** to reorder, and **Remove** to delete. Settings are inline on each block.

**Fixate:** pressing **Fixate & queue** locks the workflow. A queued routine cannot change mid-run. Press **Reset** to unlock and edit again.

---

## Break it on purpose

| Control | Effect |
|---|---|
| **Drop network** | The engine detects the "Connection Lost" popup and waits. |
| **Restore network** | The engine taps Reload and carries on. |
| **Crash server** | Kills the engine and wipes its in-memory state. It reboots after about 2.5 seconds. |
| **Speed 1× / 3×** | Speeds up the simulation for demos. |
| **Auto-fail during raid 4** | Ticked by default. In raid 4, at 40% battle progress, the network drops, the server is killed one second later, and the network returns about 5.5 seconds in. |

You can also **reload the page mid-run**. The engine boots, finds its journal, and resumes.

---

## Suggested demo (about 2 minutes)

1. Leave **Auto-fail during raid 4** ticked. Optionally switch to **Speed 3×**.
2. Press **Fixate & queue**. Watch blocks turn *running* then *done*, and the raid circles fill.
3. At raid 4, watch the log: popup detected, server killed, server boot, journal found, screen re-inspected, same step resumed.
4. Open the **Durable journal** panel and point at the ledger keys (`gem:1`, `walls:1`, and so on).
5. When the routine finishes, read the **Proof panel**.
6. Optional: press **Crash server** or **Drop network** yourself, or reload the page mid-run.

---

## How it works

### 1. Durable journal
After every step, the engine saves its state: the current raid, the next step, completed raids, the ledger, gems spent, recoveries and battles per raid. After a crash it boots, reads the journal and continues from the saved step.

### 2. Ledger keys (idempotency)
Actions that must happen only once use a key made of the action and the raid number, for example `gem:4` or `walls:4`.

- Before spending gems, the engine checks the ledger. If `gem:4` exists, it does **not** spend again.
- Before dumping loot into walls, it checks `walls:4`. If it exists, the step is not repeated.
- Battles are counted per raid, so the proof panel can show that no finished raid was fought twice.

### 3. Screen check before resuming
Every tick, the engine inspects the screen. If the network is down or a popup is showing, it records a recovery, waits for the network, taps **Reload**, re-reads the screen, and resumes the **same step**. A search that was interrupted is discarded and redone, because the scouted base was lost.

### 4. State lives on the "emulator"
The game state is kept apart from the engine. The engine only needs its journal to know where it was.

---

## The proof panel

| Check | Passes when |
|---|---|
| ✔ No finished raid was fought twice | Every raid has exactly one battle. |
| ✔ Gems spent exactly once per key | Total gems spent equals 20 for each ledger key. |
| ↻ Recoveries performed | A count of popup and reconnect recoveries. |

---

## Where data is stored

The whole state (workflow, game, journal, log) is saved in the browser's `localStorage` under the key `raidforge.v1`. To clear everything, press **Reset**, or clear the site data in your browser.

---

## Limitations

Please read these before judging or extending the project.

- **The game is simulated.** There is no real emulator, screen capture or tapping. Bases, loot and popups are generated in the page, and the base values use random numbers, so every run differs.
- **The server is simulated too.** "Crash server" stops the in-browser engine and discards its in-memory state. The journal survives because it is stored in `localStorage`, not in a database.
- **One routine at a time.** **Fixate & queue** runs a single routine. There is no multi-routine queue yet.
- **Block layout is a row.** You reorder with arrow buttons. There is no drag-and-drop wiring or free-form branching yet.
- **The deployment pattern is implicit.** The Yes branch of the Condition block runs a simulated battle. There is no separate pattern recorder.
- **Single page, no tests.** Everything lives in one HTML file with no automated tests.

---

## Roadmap

- Connect to a real emulator (screen capture and taps).
- Move the journal to a server-side database.
- Drag-and-drop wiring, free branches and several queued routines.
- Record and replay saved deployment patterns.

---

## Tech

Plain HTML, CSS and JavaScript in one file. No libraries or frameworks. Fonts: Lilita One and Nunito (Google Fonts).

## Credits

[the idempotents] · Clash of Commits · 
