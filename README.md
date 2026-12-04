RaidForge
RaidForge is a browser-based raid simulation that demonstrates
crash-resilient gameplay, player-style learning, and a
configurable workflow automation engine.

You can play a raid manually, let the engine learn your deployment
habits, and simulate losing connection or closing the page. When the app
is opened again, it restores the saved browser state and can take over
an unfinished attack.
Important: RaidForge is a self-contained simulation. It does not
connect to or control Clash of Clans or any live game server. Its
state is stored in the browser using localStorage; it is a prototype
demonstration, not a production server-side recovery system.

Features
- Manual raids: Find a base, choose troops, and deploy them from
  the red edge of the battlefield.
- Player-style learning: The engine records deployment positions,
  troop order, timing, and spread across completed manual attacks.
- Autopilot takeover: Simulate an abrupt interruption, going
  offline, or inactivity. The autopilot takes over an unfinished
  manual raid and continues the simulation.
- Saved deployment pattern: Save a completed manual attack and let
  the autopilot replay its deployment sequence in later raids.
- Workflow editor: Build a routine by adding, moving, and
  connecting workflow nodes.
- Raid automation: Configure conditions, repeat raids, retrain
  troops, apply the simulated gem boost, and move excess gold into
  walls.
- Activity log and status display: Follow engine events,
  connection state, resources, raid progress, and takeover details.
- Browser persistence: Game state and workflow progress are saved
  in browser storage and restored after a page reload.
Requirements
- A modern desktop or mobile browser with JavaScript and
  localStorage enabled.
- An internet connection is recommended for loading the Google Fonts
  used by the interface. The game logic itself runs in the browser.
- No Node.js server or database is required to run the supplied HTML
  file directly.
Run locally
Option 1: Open the HTML file
1. Save raidforge-play.html on your computer.
2. Open the file in a modern browser (Chrome, Edge, or Firefox).
3. The RaidForge interface should load.
Option 2: Run it through a local server
If you already have Node.js installed, open a terminal in the folder
containing the HTML file and run:
npx http-server . -p 3000
Then open:
http://localhost:3000/raidforge-play.html
If http-server is not installed, npx can fetch it when you have an
internet connection. You can also use another static file server.
How to play
1. Click Find match to generate a simulated base.
2. Select Barbarian, Archer, or Giant.
3. Click Attack.
4. Deploy troops by clicking inside the red border around the
   battlefield.
5. Watch the battle progress and the activity log.
6. When the battle ends, the engine records the attack and updates the
   player-style analysis.
The troop counts are limited by the army capacity shown in the
interface. Troops must be deployed from the red deployment zone.
Test crash recovery and autopilot
While a manual attack is in progress, try one of these controls:
- I can't continue (abrupt): Simulates an abrupt interruption and
  immediately transfers control to the autopilot.
- Go offline: Simulates the player going offline and triggers the
  takeover.
- Drop network: Simulates a lost network connection. The battle
  pauses while the connection is down; use the same button again to
  restore it.
- Restart engine: Reloads the page after saving. If an attack was
  unfinished, the startup recovery logic detects it and hands it to
  the autopilot.
The app also has an inactivity watchdog: if there is no player input for
10 seconds during a manual attack, the autopilot takes over.

When you return online, the workflow can continue running until its
routine is complete.
Workflow editor
The left panel contains a visual workflow editor.
- Use the Add node buttons to add steps.
- Drag a node by its header to reposition it.
- Drag an output port to another node to create a connection.
- Click a connection line to remove it.
- Use the small × button on a node to delete it.
- Edit node settings directly inside the node.
- Click Run workflow to start the routine.
- Click Stop to stop execution while keeping the saved journal.
Available workflow nodes
  Node                                Purpose
  Manual Trigger                      Starts the workflow.

  Verify Army & Spells                Waits for an active battle to
finish and checks/retrains the
army.

  Search for Match                    Generates a new simulated base.

  Condition                           Checks the base's available loot
and optional dead-base requirement.

  Click Next                          Skips the current base and searches
another.

  Execute Saved Deployment            Starts an autopilot attack, or
resumes an attack already in
progress.

  Return Home & Retrain               Returns from the raid and prepares
the army for another one.

  Dump Loot into Walls                Moves gold above the configured
reserve into the simulated wall
total.

  Loop N Raids                        Repeats the connected raid routine
up to the configured number of
raids.
End                                 Ends the workflow.
The default workflow is preconfigured with a 10-raid loop. You can
change node settings and connections to experiment with different
routines.
Persistence and recovery design
RaidForge stores its application state in the browser's localStorage
under the key:
raidforge.v2
The saved state includes resources, army counts, the current base and
battle, troop deployment events, learned player preferences, saved
deployment pattern, workflow graph, workflow journal, and activity log.

During startup, the app checks for an unfinished battle. If it finds a
manual battle that was interrupted, it transfers that battle to the
autopilot. If a workflow was already running, the workflow engine uses
its saved current-node and raid information to resume.
Prototype limitation
This demonstrates client-side persistence and recovery from a page
reload or simulated interruption. It does not demonstrate recovery
from a real backend/server crash: there is no backend server, shared
database, server-side event log, or multi-device synchronization in this
HTML prototype. Browser storage can also be cleared by the user or
browser, and it is not a substitute for durable server storage.

For a production crash-resilient multiplayer game, the authoritative
battle state and event journal would need to be persisted on a backend,
with atomic checkpoints, idempotent event processing, and recovery logic
on the server.
Project structure
The supplied prototype is a single HTML file:
raidforge/
└── raidforge-play.html
The HTML file contains the page layout, styling, battlefield canvas
rendering, game simulation, player-style learning, autopilot, workflow
engine, browser persistence, and startup recovery logic.
Reset the demo
Click Reset everything in the workflow panel to clear the saved
RaidForge state from the current browser and reload the app.

This removes the saved demo progress for this browser origin.
Suggested demo sequence
1. Open RaidForge and find a match.
2. Start a manual attack and deploy several troops.
3. Finish the attack so the engine can learn your style.
4. Save the deployment as a pattern.
5. Start another manual attack and trigger I can't continue
   (abrupt).
6. Observe the autopilot takeover and the activity log.
7. Reload the page during an unfinished attack to demonstrate startup
   recovery.
8. Run the workflow to demonstrate the automated raid routine.
Credits
Built as a hackathon prototype.

Update the footer in raidforge-play.html with your hackathon name and
team/author details before presenting it.


