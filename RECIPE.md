# The recipe

Written for a coding agent. A person can follow it too.

Everything here comes from one real build: a PSP-3000 on firmware 6.60 with a live ARK-5 install, a Windows PC, and an ESP32-S3 board. Where something was only tried in the emulator, it says so.

## 1. The shape of it

```
 PSP  ── Wi-Fi (2.4 GHz) ──  [ESP32 bridge, optional]  ── home network ──  PC helper  ──  your AI, agents, models
 home screen in C                                                          Python, one port
```

Three pieces:

1. **The home screen** on the PSP. One C program (an `EBOOT.PBP`). It draws everything, plays media from the card, starts games, and asks the helper for anything that needs a real computer.
2. **The helper** on your computer. One Python program using only the standard library. It answers the PSP over plain HTTP. Each feature is a "part" in its own file, switched on by name in a config file.
3. **The bridge** (optional). An ESP32-S3 that makes a small Wi-Fi network the PSP can join, and passes traffic to your home network.

Design rules that kept it safe and fast:

- **The PSP sends ids, never commands.** A button press sends "button 7". The helper looks up what 7 means in a list on the PC. Nothing the PSP sends is ever run as text.
- **Every request is signed.** The PSP's Wi-Fi link is not encrypted well enough to trust, so the shared key never travels. Each request carries a one-time number and a signature (HMAC-SHA256 of the request with the key). A copied request is worthless.
- **The helper answers the PSP's address and its own machine only**, and hangs up on everyone else.
- **Send the PSP small, simple things.** Short plain-ASCII text, small JPEGs at 480x272. The PSP's font and memory know nothing else.
- **Keep one connection open.** See the Wi-Fi notes below.

## 2. Tools

- **pspdev toolchain** for compiling. On Windows it runs well inside WSL.
- **PPSSPP** for testing. Run it headless, or on a hidden desktop with sound off.
- **ARK's user library** (`libpspsystemctrl_user.a`), needed to start games through ARK. It comes with the ARK release.
- **Python 3** on the PC.
- **arduino-cli** if you use the ESP32 bridge.

Build a `go.sh` early that does compile, package and an emulator smoke test in one command. You will run it hundreds of times.

## 3. Stages, in order

Do them in this order. Each one ends with something to try on the real PSP.

### Stage 0. Get in safely

1. Find the model and firmware (Settings > System Settings > System Information).
2. Back up the whole memory card to the PC.
3. Install custom firmware as a live install. Nothing permanent.
4. Copy files only through Sony's own Settings > USB Connection screen until your own USB mode is proven.
5. After every copy, compare every file with the original.

### Stage 1. A home screen that opens

Start from Capsule (see Credits in the README) or from an empty pspdev project.

- Build it, run it in the emulator, copy it to `PSP/GAME/<name>/` on the card.
- Tabs for games, music, videos, photos, files, settings.
- Scan `PSP/GAME`, `ISO`, and your emulator's rom folders, and show each as a tile.
- Aim for 60 frames a second on every menu screen. Add a hidden frame-time readout.

**Try on the PSP:** it opens, it scrolls smoothly, a game starts from it and you land back in it afterwards.

### Stage 2. The look

- Bake every picture at the exact size it is drawn on screen. Scaling on the PSP looks soft.
- Bake text from a real font on the PC into a sprite sheet. Keep words and numbers drawn by the program, not by generated art: art goes blurry at that size.
- Load backgrounds one ahead so tab changes do not stutter.
- A day and a night theme that switch by the clock is cheap and looks modern.

### Stage 3. The link

- Helper on the PC: one port, signed requests, parts loaded by name.
- PSP side: connect Wi-Fi from inside your program, then ask the helper for a tiny status page.
- Put the helper's address and the shared key in a text file on the card. Never print it, never commit it.
- Switch Wi-Fi off before starting a game, before USB mode and before sleep.

**Try on the PSP:** a settings page shows "PC reached" with a response time.

### Stage 4. See and drive the PSP from the PC

Add a mode where the PSP sends small screenshots to the helper and takes button presses back, shown on a local web page. This is what lets your agent test on the real PSP without you holding it. It is worth building early.

Also add **update over Wi-Fi**: the helper offers the newly built program, the PSP downloads it, checks its SHA-256, keeps the old one as a spare, and restarts.

### Stage 5. The agent features

Each is one screen on the PSP and one part in the helper.

| Feature | PSP side | Helper side |
|---|---|---|
| **Ask your AI** | Text box, or hold a shoulder button to record. Shows the answer, scrollable. | Runs your AI with no file or command tools, only web search. For voice, turns the recording into text with a local speech model first. |
| **Agent console** | List of agents, tap one to read its recent output, hold to talk a reply. Shows the words before sending. | Lists agents, reads a terminal, sends a line, through your agent manager's own command-line tool. Reading is always on; sending is a switch in the config. |
| **Voice control of the PC** | Hold to talk. Ends on a card: done or not, how long, how many steps, was it checked. | Passes the words to a desktop-control agent on the PC through its local API. The helper adds the summary line for the card. |
| **Model launcher** | Three columns: machine, model, coding tool. Four steps tick off live. | A fixed list of machines, models and start recipes on the PC. The PSP sends three ids. The helper checks the machine, makes room, runs the model's existing start recipe, then opens the coding tool pointed at it. It must watch the recipe itself, not only wait for the model to answer, or a recipe that died leaves it waiting. |
| **Control room** | A card per computer: on or off, heat, load, memory, model loaded. | Reads your monitoring dashboard with GET only. No code path that can stop or change anything. |
| **Button board** | Pages of buttons for apps and routines. | Opens or focuses an app, media keys, volume. Fixed list in a JSON file. |
| **PC screen** | Shows the desktop, follows the mouse, zoom levels, reading mode. | Sends quick small pictures while the screen moves and one sharp one when it stands still. Reading mode runs the PC's built-in text recognition and sends words, which the PSP draws in its own font. |
| **Files from the PC** | Receive a file over Wi-Fi, back up game saves to the PC. | A drop folder. |
| **Notes** | Voice notes turned into text. | Stores them on the PC. |

### Stage 6. Games

- **GBA and Game Boy:** install an emulator homebrew (GBAdhoc was used here). Your home screen scans its rom folder and shows your games as tiles, with covers from a `boxart` folder named after each rom. Use your own game files.
- **PSP games:** ISOs in `ISO/`, started through ARK.
- Group the shelves (all, by system, apps) and sort by kind then A to Z.

### Stage 7. Make it the start-up screen (only when it has been solid for a while)

ARK can start a custom launcher instead of Sony's menu: a setting line in ARK's settings file plus a copy of your program as ARK's `VBOOT.PBP`. Back up ARK's folder first and keep its own menu as a spare file. Every later update must refresh that copy too. With a live install, Sony's menu still shows first after a full power-off.

### Stage 8. Videos on the card (optional)

The PSP's own video player is picky. What worked: convert on the PC to one-second chunks of JPEG frames plus sound at 480x272 and 24 frames a second, in your own simple container with an offset table, and play that. About 37 MB a minute at the sharp setting.

## 4. Wi-Fi: read this before you lose a day

- The PSP's Wi-Fi is 2.4 GHz and old. On this build, Sony's scan did not even list a modern router's 2.4 GHz network, though other devices saw it. An ESP32-S3 acting as a small access point and passing traffic through fixed it at once.
- Let the board remember several networks and give it a small web page for adding one, so a phone hotspot works when away from home. An iPhone hotspot needed "Maximize Compatibility" switched on.
- Measured speed through the bridge: about 2.4 Mbit a second, a small request in about 116 ms. Plan every feature around that.
- **The first packet of a new connection was often lost**, costing a second or more each time. Keeping one connection open between requests, and retrying an open after about 2.6 seconds, took the PC view from about 1 picture a second to 3 or 4.
- For use away from home, a tiny relay on a server you own works: the helper dials out to it, the PSP learns its address while at home and switches when home goes quiet. Keep the signing. Ask the owner before putting anything on the internet.

## 5. Things that went wrong, and the fix

| What happened | Cause | Fix |
|---|---|---|
| Every app said "ARK not found" | ARK-5 moved its config call out of `SystemCtrlForUser` into its own library | Import it from ARK-5's library, same function id |
| "Data is corrupted" after a copy | Files were copied while the program's own USB mode was on, and the program then wrote a log with stale folder data | Write nothing during USB mode; restart the program after it |
| Sony's menu says "Corrupted Data" for the app | Custom firmware not loaded after a full power-off | Start the firmware loader first. Nothing is damaged |
| Start-up took 4.4 seconds | Counting free space on the card took 3.7 of them | Do it in a late background thread: 0.75 seconds |
| Out of memory with Wi-Fi and art together | Heap took everything | `PSP_HEAP_THRESHOLD_SIZE_KB(4608)`: leave about 4.5 MB for threads, Wi-Fi, MP3 and USB |
| Remote button presses dropped | The PSP only reports quickly while it is being watched | Look for a few seconds before the first press; use short taps, not holds |
| Sony's on-screen keyboard cannot be driven remotely | It takes over the screen | Offer "type it on your PC" as well |
| Changing the processor speed with Wi-Fi on | Did not take, and is risky | Leave the clock alone while Wi-Fi is on |
| Battery percent jumped around | The battery's own gauge is unreliable | Show a figure from smoothed voltage on a lithium curve; keep the gauge figure on an About page |
| Art did not arrive with a Wi-Fi update | The update sends the program only | Copy art by cable, or extend the update |
| The ESP32 sketch would not compile from a new folder | Build tool stalled without its old build cache | Build from the folder that already has one |
| A parallel builder overwrote a file with a similar name | `launch.c` (starts games) against `launcher.c` (model launcher) | Give new files names that cannot be confused, and back up before each batch |

## 6. Battery

- Draw half the frames after 3 seconds idle and a quarter after 30.
- On battery, switch Wi-Fi off after a minute idle on a plain screen, and sleep after 5 minutes with a warning. Never while music plays, a timer runs, a PC job is waiting, or the PSP is being watched.
- Measured with the saver on, Wi-Fi on and the screen lit: about 2 hours from full.

## 7. Building fast with several agents

Eight features were built at once by eight agents, in about 10 to 18 minutes each:

1. First add empty stubs for every new screen to the shared files (the screen list, the main loop, the build file).
2. Give each agent its own copy of the project and one feature.
3. Each agent touches only its own new files and reports the exact lines it needs changed elsewhere.
4. Join by hand, then run them all together in the emulator.

## 8. What was not proven

- Only one PSP model and one firmware were used.
- Some features were tried only in the emulator or against stand-in programs, not on the real PSP. Have your agent keep its own list.
- The model launcher was run for real on one machine only.
- The away-from-home relay was proven from a PC, not from the PSP on a phone hotspot.

## 9. Safety rules worth keeping

- Passwords are typed by the owner, never by the agent.
- Ask before every download.
- The helper does not start with the computer and is not reachable from the internet unless the owner says so.
- No permanent firmware install without a clear yes.
- The key file, the card's link file and any tokens never go into notes, logs or a repo.
