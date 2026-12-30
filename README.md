# PSP Deck recipe

A recipe for turning a 2008 Sony PSP into a handheld remote for your AI agents, with your own home screen on it. It is written so you can hand it to a coding agent (Claude Code, Codex, OpenCode or similar) and have it build your own version.

This repo holds the recipe only. There is no ready-made download here: your agent builds it for your PSP, your PC and your agents.

## What you end up with

- **Your own home screen**, written in C, that replaces Sony's menu. Games, music, videos, photos, files, settings.
- **Ask your AI from the PSP.** Type a question or hold a button and talk. The answer shows on the PSP.
- **An agent console.** See your running coding agents, read their terminals, reply by voice.
- **Voice control of your PC.** Say what you want, the PC does it, the PSP shows a "Done" card with what happened.
- **A local model launcher.** Pick the machine, the model and the coding tool. One press starts it.
- **Your PC screen on the PSP**, at the PSP's own 480x272, with a reading mode for small text.
- **GBA and Game Boy games on the same shelves** as PSP games, with cover art, through an emulator you install.
- **Updates over Wi-Fi**, so you rarely need the cable.

The important idea: the PSP does almost no thinking. It is a screen, buttons and a microphone for much bigger machines. That is why 64 MB of memory is enough.

## What you need

| Thing | Notes |
|---|---|
| A PSP | Built and proven on a PSP-3000, firmware 6.60. A 2000 should behave the same. A 1000 has half the memory and no microphone port. |
| Custom firmware | ARK-5 or ARK-4. A temporary ("live") install is enough. |
| A memory card | Back it up before you start. |
| A PC or Mac on your network | Runs a small helper program. Python only. |
| An ESP32-S3 board (optional) | Only if your PSP cannot join your Wi-Fi. See the recipe. |
| A coding agent | Anything that can read files, run commands and edit code. |
| A mini-USB cable | For the first copy. |

## How to use this

1. Read [RECIPE.md](RECIPE.md) yourself once, so you know what your agent is about to do.
2. Open your coding agent in an empty folder and give it [PROMPT.md](PROMPT.md), with the blanks filled in.
3. Let it build one stage at a time. Try each stage on the real PSP before moving on.

## Honest limits

- The AI does not run on the PSP. It runs on your computers.
- Modding a PSP is at your own risk. Back up the card first.
- GBA games run through an emulator and need your own game files.
- This is a recipe from one build on one PSP. Expect your agent to hit problems this page does not cover. The "Things that went wrong" list in the recipe is the most valuable part.

## Credits

The home screen started from **Capsule** by Sam Jordan, in [SammyJ3000/psp-claude-code](https://github.com/SammyJ3000/psp-claude-code) (GPL-3.0). If you build on it, your home screen is GPL-3.0 too. Custom firmware is [ARK-4 / ARK-5](https://github.com/PSP-Archive/ARK-4). The compiler is the [pspdev](https://github.com/pspdev/pspdev) toolchain. The test emulator is [PPSSPP](https://github.com/hrydgard/ppsspp). GBA runs through [GBAdhoc](https://github.com/ShoshinFauteux/GBAdhoc).
