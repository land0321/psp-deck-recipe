# Prompt to give your agent

Fill in the lines marked `<...>`, then paste the whole thing.

```text
I want you to build my own home screen for my Sony PSP, plus a small helper
program on my computer, following RECIPE.md in this folder. Read all of
RECIPE.md before you do anything.

My setup:
- PSP model and firmware: <for example PSP-3000, 6.60>
- Custom firmware: <ARK-5 live / ARK-4 / none yet>
- My computer: <Windows 11 / macOS / Linux>
- My Wi-Fi: <does it have a 2.4 GHz network? can the PSP see it?>
- ESP32 board: <yes, which one / no>
- The AI I want to ask from the PSP: <Claude Code CLI / a local model at http://... / other>
- The agent manager I use, if any: <tmux / other / none>
- Features I want, in order: <pick from the list in RECIPE.md>

Rules for you:
1. Build one stage at a time, in the order in RECIPE.md. Stop after each
   stage and tell me in plain words what to try on the real PSP.
2. Test every screen in the PPSSPP emulator before I copy anything.
   Run the emulator hidden and silent.
3. Ask me before every download. Tell me the file name, where it is from
   and how big it is.
4. Never type my passwords. I type them myself.
5. Back up my memory card before the first copy, and compare every file
   after every copy.
6. The helper must only accept signed requests, only from my PSP, and can
   only do things from a fixed list on my computer. The PSP can never send
   a command to run.
7. Do not make anything reachable from the internet without asking me.
8. Do not install custom firmware permanently and do not make the home
   screen the start-up screen until I say so.
9. Keep notes of what is proven on the real PSP and what is only proven in
   the emulator. Never tell me something works if you only saw it in the
   emulator.
```
